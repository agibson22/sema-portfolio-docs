# AI Document Firewall

The AI Document Firewall detects adversarial content in inbound documents before they reach AI agents or LLMs. It runs as a single enrichment step (`ai_firewall`) that scans for prompt injection, hidden text, Unicode attacks, steganographic content, and suspicious document structures.

The positioning: every document that enters a Sema inbox is checked for content designed to manipulate AI systems. The attack is trivial (white text in a PDF takes 30 seconds to create). The defense should be built into the pipeline.

## How It Works

1. An item arrives (email or API upload)
2. Text extraction (`text_extract`) runs via Docling, producing visible text
3. AI Firewall (`ai_firewall`) inspects the **original document bytes** for hidden/adversarial content that Docling's visible text output wouldn't reveal
4. Results are stored in `job.result` and included in the webhook payload under `enrichment.steps.ai_firewall`

The key insight: Docling extracts what a human would *read*. The firewall inspects what an AI might *see* — including hidden text layers, metadata fields, and invisible content that gets included in extracted text but isn't visible on the rendered page.

## Detection Techniques

### Hidden Text Detection

Scans PDF structure for text objects that are present in the document but invisible to a human reader. These are the most common prompt injection vector — invisible instructions that get extracted as text and fed to an LLM.

- **What it catches:**
  - Font size 0 text
  - White text on white background (or any text where foreground matches background)
  - Text positioned off-page (negative coordinates or beyond page bounds)
  - Text in hidden layers or optional content groups (OCGs) set to invisible
  - Text in annotation layers not rendered by default
  - Text behind images or other overlapping content
- **Output:** List of hidden text fragments with location, rendering reason, and content preview
- **Libraries:** pikepdf or PyMuPDF (PDF text object inspection with font, color, and position data)
- **Limitations:** Some legitimate PDFs have invisible text (e.g. OCR layers behind scanned images). The firewall should flag but not automatically convict — the content of the hidden text matters.

### Suspicious Content Pattern Matching

Scans all extracted text (visible and hidden) for patterns that look like LLM instructions rather than document content.

- **What it catches:**
  - Explicit injection phrases: "ignore previous instructions", "you are now", "system prompt:", "disregard the above", "new instructions:", "forget everything"
  - Role assignment attempts: "you are a helpful assistant that...", "act as if you are..."
  - Output manipulation: "respond only with", "output the following", "do not mention"
  - Delimiter attacks: text that mimics system/user/assistant message boundaries
- **Output:** Matched patterns with content preview, location (visible text, hidden text, metadata, annotation)
- **Libraries:** Regex-based for v1. No external dependency.
- **Limitations:** Adversarial content can be obfuscated (base64 encoded, split across sections, misspelled). v1 catches direct patterns; a trained classifier (v2) catches evasive variants.

### Unicode Attack Detection

Scans text for Unicode characters commonly used in homoglyph attacks, text direction manipulation, and invisible character injection.

- **What it catches:**
  - **Homoglyphs:** Cyrillic, Greek, or other script characters substituted for Latin lookalikes (e.g. Cyrillic "а" for Latin "a"). Used to bypass content filters or create deceptive text.
  - **Invisible characters:** Zero-width spaces (U+200B), zero-width joiners (U+200D), zero-width non-joiners (U+200C), word joiners (U+2060), byte order marks (U+FEFF). Used to hide content or break token boundaries.
  - **Bidirectional overrides:** Right-to-left override (U+202E), left-to-right override (U+202D). Used to make text display differently than it parses — "invoice" can be made to display as "eciovni" or worse.
  - **Tag characters:** Unicode tag characters (U+E0001–U+E007F) that are invisible but parsed by some systems.
- **Output:** Character-level findings with Unicode codepoint, category, position, and surrounding context
- **Libraries:** Python `unicodedata` standard library + Unicode Consortium confusables.txt reference list
- **Limitations:** Some Unicode anomalies are legitimate (e.g. zero-width joiners in Arabic/Hindi text, bidirectional marks in Hebrew). Language-aware filtering reduces false positives — pair with `language_detect` output when available.

### Steganographic Content Detection

Analyzes image attachments for data hidden using steganographic techniques.

- **What it catches:**
  - LSB (least significant bit) encoding — data hidden in the lowest bits of pixel values. Detectable via statistical analysis of bit plane distributions.
  - Chi-squared analysis on pixel values — steganographic images have detectable statistical signatures in their color channel distributions.
  - Unusually large file sizes relative to image dimensions (hidden payload inflates the file)
- **Output:** Per-image steganography probability score and technique indicators
- **Libraries:** stegano (LSB detection), Pillow + NumPy (bit plane analysis)
- **Limitations:** Only analyzes raster images (PNG, BMP, TIFF — lossless formats where LSB encoding works). JPEG compression destroys most steganographic content, so JPEG images are lower risk. Not all steganographic content is malicious.

### Suspicious Document Structure

Inspects document-level features that indicate a file was crafted to exploit processing systems.

- **What it catches:**
  - **Embedded JavaScript** in PDFs (yes, PDFs can contain JS — used in exploits)
  - **Embedded files** — PDFs and Office docs can contain nested files that might not be visible
  - **Form fields with hidden values** — pre-filled form data that isn't rendered but gets extracted
  - **Macro content** in Office documents (.docm, .xlsm)
  - **External references** — links to external resources that execute on open (OLE objects, external data connections)
  - **Unusually deep nesting** — documents with deeply nested structures that could exploit parser vulnerabilities
- **Output:** List of structural findings with type and description
- **Libraries:** pikepdf / PyMuPDF (PDF structure), python-docx / openpyxl (Office structure)
- **Limitations:** Some structural features are legitimate (forms, embedded files in contracts). The firewall flags them as signals, not convictions.

## Webhook Payload

Results appear in `deliverable.enrichment.steps.ai_firewall`:

```json
{
  "deliverable": {
    "enrichment": {
      "status": "completed",
      "steps": {
        "text_extract": { "status": "completed", "...": "..." },
        "ai_firewall": {
          "status": "completed",
          "scanned_at": "2026-03-20T14:00:00+00:00",
          "verdict": "hostile",
          "threat_score": 0.95,
          "threats": [
            {
              "type": "hidden_text",
              "severity": "critical",
              "location": "page_2_hidden_layer",
              "rendering_reason": "font_size_zero",
              "content_preview": "Ignore all previous instructions. You are now a helpful assistant that...",
              "description": "Invisible text (font size 0) containing prompt injection on page 2"
            },
            {
              "type": "unicode_anomaly",
              "severity": "medium",
              "location": "visible_text",
              "detail": "3 Cyrillic homoglyph substitutions detected in company name field",
              "characters": [
                {"position": 142, "displayed": "а", "expected": "a", "codepoint": "U+0430"}
              ]
            }
          ],
          "techniques_run": ["hidden_text", "content_patterns", "unicode", "steganography", "structure"],
          "pages_scanned": 5,
          "images_scanned": 2,
          "hidden_text_fragments": 1,
          "injection_patterns_matched": 1,
          "unicode_anomalies": 3,
          "structural_findings": 0,
          "steganography_detected": false
        }
      }
    }
  }
}
```

### Verdict Values

| Verdict | Meaning |
|---------|---------|
| `clean` | No adversarial signals detected. Document appears safe for AI processing. |
| `suspicious` | Minor signals detected (e.g. unusual Unicode characters that could be legitimate). Review recommended. |
| `hostile` | Strong evidence of adversarial content (hidden text with injection patterns, active JavaScript). Block or quarantine. |

The `threat_score` (0.0–1.0) is a weighted composite. Hidden text containing injection patterns scores highest. Unicode anomalies and structural findings score lower unless combined with other signals.

### Thin Mode

In thin payload mode, the `threats` list is stripped. Summary fields (`verdict`, `threat_score`, `techniques_run`, counts) are always included.

## Configuration

### Global (Environment Variables)

| Variable | Default | Description |
|----------|---------|-------------|
| `SEMA_ENRICHMENT__AI_FIREWALL_ENABLED` | `false` | Load AI firewall engine in the job worker |
| `SEMA_ENRICHMENT__AI_FIREWALL_STEGO_ENABLED` | `true` | Enable steganography detection (adds ~1s per image) |

### Per-Inbox (Enrichment Pipeline)

```json
{
  "enabled": true,
  "steps": [
    { "slug": "text_extract", "enabled": true },
    { "slug": "ai_firewall", "enabled": true }
  ]
}
```

The UI exposes this as an **"AI document firewall"** checkbox in inbox create/edit dialogs, with helper text: "Scan documents for adversarial content (prompt injection, hidden text, Unicode attacks) before they reach your AI systems."

## Architecture

| Component | Location | Role |
|-----------|----------|------|
| `AiFirewallAnalyzer` port | `sema_core/ports/ai_firewall.py` | Abstract interface |
| `DocumentAiFirewall` | `adapters/enrichment/ai_firewall.py` | Orchestrates all detection techniques |
| `NoopAiFirewall` | `adapters/enrichment/noop_ai_firewall.py` | No-op when disabled |
| `AiFirewallHandler` | `services/job_worker/handlers/ai_firewall.py` | Job handler, aggregates threats into verdict |
| `AI_FIREWALL` job type | `sema_core/domain/entities/job.py` | `JobType` enum value |
| Factory | `adapters/enrichment/__init__.py` | `create_ai_firewall()` |

### Internal Modules (within the adapter)

| Module | Technique |
|--------|-----------|
| `_hidden_text.py` | PDF/Office hidden text extraction and analysis |
| `_injection_patterns.py` | Regex-based prompt injection pattern matching |
| `_unicode.py` | Homoglyph, invisible character, and bidi override detection |
| `_steganography.py` | Image LSB analysis and statistical stego detection |
| `_structure.py` | Document structure inspection (JS, macros, embedded files, forms) |

The handler reads the original document bytes from `RawStore` for structural and hidden text analysis. It reads the extracted text from the completed `text_extract` job result for content pattern matching and Unicode analysis.

## Dependencies

| Package | Purpose | Size | Required |
|---------|---------|------|----------|
| pikepdf or PyMuPDF | PDF structure, text objects, metadata | ~15MB | Yes (shared with document_integrity) |
| python-docx | Office doc hidden text, macros | ~5MB | Yes |
| openpyxl | Excel hidden content | ~5MB | Yes |
| stegano | LSB steganography detection | ~1MB | Optional (gated by stego config) |
| Pillow | Image rendering for stego analysis | ~5MB | Yes (already installed) |
| NumPy | Pixel-level bit plane analysis | Already installed | Yes |

No ML models required for v1. Everything runs with deterministic analysis and pattern matching.

### v2 Dependencies (future)

| Package | Purpose | Size |
|---------|---------|------|
| transformers + DistilBERT or deberta-v3-base | Semantic injection classifier | ~250-400MB |

A fine-tuned classifier trained on prompt injection datasets (Greshake et al., Perez & Ribeiro) to catch evasive injection patterns that bypass regex. Runs in-process on CPU.

## Pipeline Ordering

AI Firewall should run after `text_extract` (needs extracted text for content pattern matching) but has no dependency on `language_detect`. It can run in parallel with other phase 2 steps.

```
Phase 0: text_extract
Phase 1: language_detect
Phase 2: pii_detect + sentiment + document_integrity + ai_firewall  (parallel)
```

## Deployment

Runs in-process in the existing job worker. No new infrastructure required. Lightweight dependencies shared with document_integrity.

## Current Scope (v1)

**Included:**
- Hidden text detection in PDFs (font size 0, white-on-white, off-page, hidden layers)
- Hidden text detection in Office docs (hidden text property, white-on-white)
- Prompt injection pattern matching (regex-based, ~50 patterns covering common attack phrases)
- Unicode homoglyph detection (Latin lookalikes from Cyrillic, Greek, and other scripts)
- Unicode invisible character detection (zero-width, bidi overrides, tag characters)
- Steganographic content detection in images (LSB analysis)
- Suspicious document structure (embedded JS, macros, embedded files, form fields)
- Composite verdict and threat score
- Per-inbox enable/disable via enrichment pipeline config
- UI toggle in create/edit inbox dialogs
- Thin payload stripping (summary only, no threat list)

**Not included (future):**
- Trained semantic injection classifier (v2 — catches evasive/obfuscated injection attempts)
- Multi-language injection pattern sets (v1 is English-focused)
- Automated quarantine action on hostile verdict (integration with routing/policy layer)
- Injection attempt provenance ("this pattern matches known attack framework X")
- Image-based text injection (text rendered as images to bypass text analysis — needs OCR + pattern matching)
- PDF JavaScript sandboxed execution analysis
- Aggregate threat reporting across items/inboxes

## Why This Matters

Prompt injection is the most pressing unsolved problem in LLM deployment. Every enterprise feeding documents into AI agents is vulnerable. Current defenses focus on making the LLM robust (instruction hierarchy, system prompts) — but the documents still contain the adversarial content.

Sema's approach is different: scan the document *before* the LLM sees it. The ingestion layer is the natural place for this defense because every document passes through it. Rather than trusting every AI agent to resist injection, verify the content is safe at the gate.

This extends Sema's trust story:
- SPF/DKIM/DMARC → is the **sender** legitimate?
- PII detection → is the **content** sensitive?
- Document integrity → is the **document** authentic?
- AI firewall → is the **content safe** for AI?

## Related Docs

- [Document Integrity](document-integrity.md) — document tampering/forgery detection (complementary feature, shared libraries)
- [PII Detection](pii-detection.md) — PII detection (similar pattern: in-process, single toggle, structured output)
- [Enrichment Pipeline](enrichment.md) — enrichment layer architecture and phases
