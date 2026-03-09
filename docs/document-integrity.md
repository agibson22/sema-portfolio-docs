# Document Integrity

Document integrity detection analyzes inbound documents for signs of tampering, fabrication, or manipulation. It runs as a single enrichment step (`document_integrity`) that combines multiple forensic techniques and produces a unified risk verdict.

## How It Works

1. An item arrives (email or API upload)
2. Text extraction (`text_extract`) runs via Docling, producing text and table data
3. Document integrity (`document_integrity`) runs multiple forensic checks on the original file and the extracted content
4. Results are stored in `job.result` and included in the webhook payload under `enrichment.steps.document_integrity`

The step analyzes the **original document bytes** (not just the extracted text) because forensic signals live in compression artifacts, metadata, and pixel-level patterns that text extraction discards.

## Forensic Techniques

### Error Level Analysis (ELA)

Renders each page of a PDF (or the image itself) and re-saves it at a known JPEG quality level, then compares the original and re-saved versions pixel by pixel. Regions that were edited after the original was created have different compression characteristics and show up as anomalies.

- **What it catches:** Altered numbers, pasted-in text blocks, swapped images, modified signatures
- **Output:** Per-page anomaly score + bounding boxes for suspicious regions
- **Libraries:** Pillow (render + re-compress), NumPy (pixel-level diff)
- **Limitations:** Only works on raster content (rendered PDF pages, images). False positives on legitimately composited documents. Not effective on plain text or HTML.

### Metadata Forensics

Inspects document metadata for internal inconsistencies that suggest post-creation modification.

- **What it catches:**
  - Creation date after modification date
  - Creator software vs last-modified software mismatch (e.g. created by "Microsoft Word" but last modified by "LibreOffice" or an unknown tool)
  - Incremental saves that indicate post-signing edits in PDFs
  - Embedded font mismatches across pages (different font versions on different pages suggest spliced content)
- **Output:** List of metadata signals with descriptions
- **Libraries:** pikepdf or PyMuPDF (PDF metadata + structure), python-docx (Office metadata)
- **Limitations:** Metadata can be stripped or spoofed. Absence of metadata is itself a signal but not conclusive.

### Digital Signature Validation

For signed PDFs, verifies that the document content hasn't been modified after signing.

- **What it catches:** Post-signature modifications, broken certificate chains, expired signing certificates
- **Output:** Signature status (`valid`, `broken`, `expired`, `none`)
- **Libraries:** pyhanko (PDF signature verification)
- **Limitations:** Only applies to digitally signed PDFs. Most documents aren't signed.

### Benford's Law Analysis

Analyzes the distribution of leading digits in numeric data extracted from document tables. Naturally occurring financial data follows Benford's Law (first digit is "1" ~30% of the time, "9" ~4.6% of the time). Fabricated numbers deviate from this distribution because humans are bad at generating naturally-distributed random data.

- **What it catches:** Fabricated financial figures, invented invoice line items, made-up statistical data
- **Output:** Observed vs expected digit distribution, chi-squared statistic, p-value
- **Libraries:** scipy (chi-squared test), uses table data already extracted by Docling
- **Limitations:** Requires sufficient numeric data (at least ~50 values) to be statistically meaningful. Some legitimate datasets don't follow Benford's Law (e.g. assigned numbers like zip codes, phone numbers).

### Visual Anomaly Detection (AI)

Runs a small vision-language model on rendered document pages to detect visual inconsistencies that rule-based analysis can't express.

- **What it catches:**
  - Font rendering inconsistencies between sections
  - Layout/alignment anomalies
  - Semantic conflicts (letterhead from one organization, account numbers from another)
  - Sophisticated forgeries that defeat ELA (documents recreated from scratch)
- **Output:** Per-page anomaly flags with natural language descriptions
- **Model:** Florence-2 or Moondream (0.5B parameters, runs on CPU, no API key, no GPU required)
- **Limitations:** Slower than rule-based techniques (2-3 seconds per page). Confidence is lower than deterministic methods. Best used as a supplementary signal, not a primary detector.

## Webhook Payload

Results appear in `deliverable.enrichment.steps.document_integrity`:

```json
{
  "deliverable": {
    "enrichment": {
      "status": "completed",
      "steps": {
        "text_extract": { "status": "completed", "...": "..." },
        "document_integrity": {
          "status": "completed",
          "analyzed_at": "2026-03-15T10:30:00+00:00",
          "verdict": "suspicious",
          "risk_score": 0.87,
          "signals": [
            {
              "technique": "ela",
              "severity": "high",
              "page": 2,
              "region": {"x": 340, "y": 580, "w": 120, "h": 30},
              "description": "Compression artifacts inconsistent with surrounding content near dollar amount"
            },
            {
              "technique": "metadata",
              "severity": "medium",
              "description": "Created with Adobe Acrobat Pro DC, last modified by an unidentified tool"
            },
            {
              "technique": "benfords_law",
              "severity": "high",
              "description": "Leading digit distribution in table on page 3 deviates significantly from expected (p=0.003, n=84)"
            },
            {
              "technique": "visual_model",
              "severity": "low",
              "page": 2,
              "description": "Font rendering near modified region appears inconsistent with page baseline"
            }
          ],
          "techniques_run": ["ela", "metadata", "signature", "benfords_law", "visual_model"],
          "pages_analyzed": 5,
          "signature_status": "none"
        }
      }
    }
  }
}
```

### Verdict Values

| Verdict | Meaning |
|---------|---------|
| `clean` | No signals detected. Document appears unmodified. |
| `informational` | Minor signals detected (e.g. metadata inconsistencies that could be legitimate). Low risk. |
| `suspicious` | Multiple signals or high-severity signals detected. Manual review recommended. |
| `tampered` | Strong forensic evidence of modification (e.g. broken digital signature + ELA anomalies). |

The `risk_score` (0.0–1.0) is a weighted composite of all signals. Individual signals have their own `severity` (`low`, `medium`, `high`) so developers can apply their own thresholds.

### Thin Mode

In thin payload mode, the `signals` list is stripped. Summary fields (`verdict`, `risk_score`, `techniques_run`, `pages_analyzed`, `signature_status`) are always included.

## Configuration

### Global (Environment Variables)

| Variable | Default | Description |
|----------|---------|-------------|
| `SEMA_ENRICHMENT__INTEGRITY_ENABLED` | `false` | Load forensic analysis engine in the job worker |
| `SEMA_ENRICHMENT__INTEGRITY_ENABLE_VISUAL_MODEL` | `false` | Enable the AI visual anomaly detector (adds ~2-3s per page) |

### Per-Inbox (Enrichment Pipeline)

```json
{
  "enabled": true,
  "steps": [
    { "slug": "text_extract", "enabled": true },
    { "slug": "document_integrity", "enabled": true }
  ]
}
```

The UI exposes this as a **"Document integrity check"** checkbox in inbox create/edit dialogs, with helper text: "Analyze documents for signs of tampering or fabrication. Results include a risk score and detailed signals."

## Architecture

| Component | Location | Role |
|-----------|----------|------|
| `IntegrityAnalyzer` port | `sema_core/ports/integrity_analyzer.py` | Abstract interface |
| `ForensicIntegrityAnalyzer` | `adapters/enrichment/integrity.py` | Orchestrates all forensic techniques |
| `NoopIntegrityAnalyzer` | `adapters/enrichment/noop_integrity.py` | No-op when disabled |
| `DocumentIntegrityHandler` | `services/job_worker/handlers/document_integrity.py` | Job handler, aggregates signals into verdict |
| `DOCUMENT_INTEGRITY` job type | `sema_core/domain/entities/job.py` | `JobType` enum value |
| Factory | `adapters/enrichment/__init__.py` | `create_integrity_analyzer()` |

### Internal Modules (within the adapter)

| Module | Technique |
|--------|-----------|
| `_ela.py` | Error Level Analysis — render, re-compress, diff |
| `_metadata.py` | PDF/Office metadata inspection and consistency checks |
| `_signature.py` | Digital signature validation (pyhanko) |
| `_benfords.py` | Benford's Law analysis on extracted numeric data |
| `_visual.py` | Vision model inference (optional, gated by config) |

The handler reads the original document bytes from `RawStore` (not the extracted text) for ELA, metadata, and signature analysis. It reads table data from the completed `text_extract` job result for Benford's analysis.

## Dependencies

| Package | Purpose | Size | Required |
|---------|---------|------|----------|
| Pillow | Image rendering and ELA | ~5MB | Yes |
| NumPy | Pixel-level comparison | Already installed | Yes |
| pikepdf or PyMuPDF | PDF metadata and structure | ~15MB | Yes |
| pyhanko | PDF signature verification | ~10MB | Yes |
| scipy | Chi-squared test for Benford's | Already installed | Yes |
| transformers + Florence-2/Moondream | Visual anomaly detection | ~1GB | Optional (gated by `INTEGRITY_ENABLE_VISUAL_MODEL`) |

The visual model is the only heavy dependency and is optional. The core forensic techniques (ELA, metadata, Benford's, signatures) run with lightweight libraries.

## Pipeline Ordering

Document integrity should run after `text_extract` (needs table data for Benford's analysis) and after `language_detect` (future: language-aware visual model prompts). It can run in parallel with `pii_detect` and `sentiment` since they don't depend on each other.

```
Phase 0: text_extract
Phase 1: language_detect
Phase 2: pii_detect + sentiment + document_integrity  (parallel)
```

## Deployment

Runs in-process in the existing job worker. No new infrastructure required. The optional visual model adds ~1GB to the container image and may need a memory bump on the Fargate task definition.

## Current Scope (v1)

**Included:**
- ELA on rendered PDF pages and uploaded images
- PDF metadata forensics (creator, modifier, dates, fonts, incremental saves)
- Digital signature validation
- Benford's Law analysis on extracted table data
- Composite verdict and risk score
- Per-inbox enable/disable via enrichment pipeline config
- UI toggle in create/edit inbox dialogs
- Thin payload stripping (summary only, no signal list)

**Not included (future):**
- Visual model (v1 ships without it; add in v2 when the core techniques are proven)
- ELA heatmap image generation (store as attachment for visual inspection in admin UI)
- Historical comparison ("this version vs the last version we received from this sender")
- Configurable signal weights or per-technique enable/disable
- Copy-paste / clone detection within documents
- Aggregate integrity reporting across items/inboxes

## Related Docs

- [Enrichment Pipeline](enrichment.md) — enrichment layer architecture and phases
- [PII Detection](pii-detection.md) — PII detection (similar pattern: in-process, single toggle, structured output)
- [Architecture](architecture.md) — overall system architecture
