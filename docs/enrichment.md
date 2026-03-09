# Enrichment Options & Phases

This document outlines the layers of Enrichment within Sema, tracks what's been built, and describes upcoming work.

---

## Current State

### Implemented

| Step | Job Type | Description | Docs |
|------|----------|-------------|------|
| Text Extraction | `text_extract` | Docling-based extraction from PDFs, Office docs, images, HTML, Markdown; plain text/CSV read directly | Roadmap Phase 4.1 |
| PII Detection | `pii_detect` | Microsoft Presidio — NLP + pattern-based entity detection with risk levels | [PII Detection](pii-detection.md) |

### Infrastructure

- Job system: `Job`, `PipelineRun` entities, `HandlerRegistry`, transactional outbox
- Per-inbox enrichment pipeline config (`enrichment_pipeline.steps[]`)
- Per-tenant enrichment toggle, quota tracking, usage enforcement
- Webhook payload includes `deliverable.enrichment` with per-step results
- Admin UI: enrichment toggle in inbox create/edit (gated by tenant plan), `EnrichmentCard` on item detail
- Docling deployed as separate ECS Fargate service; PII runs in-process in the job worker

### Known Limitation

Pipeline steps currently fire in parallel. Steps that depend on earlier results (e.g. PII reads from text_extract output) use a retry-until-ready pattern. This works for two steps but doesn't scale cleanly. See "Next: Pipeline Sequential Execution" below.

---

## Next Up

### 1. Pipeline Sequential Execution

**Goal:** Replace the retry-until-ready pattern with explicit step ordering.

**Why:** Current parallel execution wastes compute on retries, has no error propagation (if text_extract fails, downstream steps retry until max attempts), and produces unpredictable latency. With 4+ enrichment steps, this becomes a real problem.

**Design:**
- Steps execute by `step_index` order (already exists on `Job` entity)
- Pipeline worker creates all jobs but only publishes `JobRequested` for step_index 0
- On job completion, job worker checks if all jobs at the current step_index are done; if yes, publishes `JobRequested` for the next step_index
- Multiple jobs at the same step_index run in parallel (e.g. `pii_detect` and `sentiment` both at index 2)
- Cascading cancellation: if a step fails permanently, cancel all downstream jobs and mark the PipelineRun as failed
- Graceful degradation: non-critical step failure doesn't block the pipeline (configurable per step)

**Target execution order:**
```
Phase 0: text_extract
Phase 1: language_detect
Phase 2: pii_detect + sentiment  (parallel)
```

**Changes:**
- Pipeline worker: only publish `JobRequested` for step_index 0
- Job worker: advance step_index on completion, cascade cancellation on failure
- PipelineRun: use `current_step_index` for tracking, add failure detail fields
- Tests: ordering, cascade, parallel steps, partial failure
- Internal docs: update `PIPELINE_FLOW_EXAMPLES.md`

### 2. Language Detection

**Goal:** Detect the language of item content. Feeds into PII detection (replaces hardcoded `"en"`) and sentiment analysis (model selection).

**Design:**
- Port: `sema_core/ports/language_detector.py`
- Adapter: `adapters/enrichment/lingua.py` (or `langdetect`) + noop fallback
- Handler: `services/job_worker/handlers/language_detect.py`
- Job type: `LANGUAGE_DETECT`
- Runs in-process, no external service
- Reads extracted text from `text_extract` job result (or email body for email-only items)
- Returns: `{"language": "en", "confidence": 0.97, "source": "extracted_text"}`

**Config:**
- `SEMA_ENRICHMENT__LANGUAGE_DETECT_ENABLED` env var
- Per-inbox: `{"slug": "language_detect", "enabled": true}` in enrichment pipeline steps

**Surface area:**
- Factory: `create_language_detector()` in `adapters/enrichment/__init__.py`
- Register handler in job worker startup
- Update PII handler to read detected language instead of hardcoded `"en"`
- Tests: handler unit tests, adapter tests, integration with PII
- Internal docs: `docs/LANGUAGE_DETECTION.md`
- Public docs: update `concepts/enrichment.md`
- UI: "Detect language" checkbox in inbox create/edit dialogs

### 3. Sentiment Analysis

**Goal:** Detect tone/sentiment of item content. Useful for support, feedback, and customer-facing inboxes.

**Design:**
- Port: `sema_core/ports/sentiment_analyzer.py`
- Adapter: `adapters/enrichment/sentiment.py` (VADER for English; multilingual model using detected language) + noop fallback
- Handler: `services/job_worker/handlers/sentiment.py`
- Job type: `SENTIMENT`
- Runs in-process, no external service
- Reads extracted text from `text_extract` job result and language from `language_detect` job result
- Returns: `{"sentiment": "negative", "score": -0.72, "language": "en"}`

**Config:**
- `SEMA_ENRICHMENT__SENTIMENT_ENABLED` env var
- Per-inbox: `{"slug": "sentiment", "enabled": true}` in enrichment pipeline steps

**Surface area:**
- Factory: `create_sentiment_analyzer()` in `adapters/enrichment/__init__.py`
- Register handler in job worker startup
- Tests: handler unit tests, adapter tests
- Internal docs: `docs/SENTIMENT_ANALYSIS.md`
- Public docs: update `concepts/enrichment.md`
- UI: "Analyze sentiment" checkbox in inbox create/edit dialogs

---

## Future Enhancements

1. **Classification** — Document/item type detection (invoice, contract, support request, etc.). Default taxonomy with optional per-inbox overrides. Enables routing (Phase 3.2 in ROADMAP). Blocked on taxonomy design decisions.
2. **Embeddings Service** — ONNX-based embedding generation + pgvector for similarity search
3. **Chunking** — Split long documents before embedding
4. **Transformation Jobs** — Create new items from existing (pdf → text item, split pages)
5. **Custom Schemas** — Per-inbox extraction schemas with LLM-powered structured extraction (Phase 3.1 / 4.2 in ROADMAP). Not yet scoped.
6. **GPU Support** — CUDA-enabled containers for production workloads

---

## Enrichment Layer Architecture

### Overall Layout

1. Document Ingestion & Structural Parsing
2. Table & Form Extraction
3. Classification, Validation & Policy Filters
4. Identity, Provenance & Deduplication
5. HITL Resolver
6. Schema Enforcement & Validation

### 1. Document Ingestion & Structural Parsing ✅

**Status:** Implemented (Docling)

**Goal:** Turn bytes into structure, not meaning.

**What this layer guarantees**
- File normalization
- Layout-aware parsing
- Zero interpretations, zero inference

**Core use cases**
- Email + attachment intake
- User-uploaded onboarding docs
- Contract, invoice, research PDF ingestion
- "Bring your own document" agent workflows

---

### 2. Table & Form Extraction (partial)

**Status:** Partially covered by Docling (extracts tables as Markdown). Dedicated table extraction (Camelot/Tabula) not yet implemented.

**What this layer guarantees**
- Tables become rows/columns, not text blobs
- Headers resolved deterministically
- Multi-page tables stitched

**Core use cases**
- Invoices & receipts
- Pricing sheets
- Financial statements
- Research datasets

---

### 3. Classification, Validation & Policy Filters (partial)

**Status:** PII detection implemented (Presidio). Document classification, intent detection, and schema validation not yet implemented.

**Core Tools**
- spaCy (NER + light classification)
- fastText (cheap, fast classifiers)
- Microsoft Presidio (PII detection) — **implemented**, see [PII Detection](pii-detection.md)
- regex / rule packs
- JSON Schema / Pydantic

**What this layer guarantees**
- Deterministic document type classification
- Intent buckets (invoice, contract, onboarding, support, etc.)
- PII detection & redaction gates
- Schema validation with hard failures

**Core use cases**
- Route documents to correct workflow
- Block unsafe content before enrichment
- Redact before agent access
- Enforce "required fields present" guarantees

---

### 4. Identity, Provenance & Deduplication

**Status:** Basic exact dedup exists (SHA256 on attachments). Fuzzy dedup and provenance tracking not yet implemented.

**Core Tools**
- TLSH / ssdeep (fuzzy hashing)
- SHA256 (exact hashing)
- JSON-LD / simple provenance graph
- Custom metadata store

**What this layer guarantees**
- Duplicate detection
- Change detection ("is this the same doc as before?")
- Source traceability (page, section, block)
- Replay-safe enrichment

**Core use cases**
- Avoid reprocessing the same doc
- Auditability for enterprise customers
- Versioned re-runs of enrichment
- Citation-aware agents

---

### 5. HITL Resolver

**Status:** Not yet implemented.

**Goal:** Escalate to humans when automated steps are uncertain or blocked; resolve and continue or quarantine.

**What this layer guarantees**
- Items or jobs that need human review are queued, not dropped
- Audit trail of who decided what and when
- Optional override and re-run after resolution
- Pipeline can continue or item can be quarantined/rejected per decision

**Core use cases**
- Low-confidence classification (human picks bucket or corrects)
- PII or policy hold for review before release to agents
- Disputed deduplication ("same doc" vs "new version")
- Edge cases that fail validation but are legit (exception approval)

---

### 6. Schema Enforcement & Validation

**Status:** Not yet implemented. Not yet scoped.

**What it does**
- Validates extracted data against schemas
- Rejects malformed or incomplete inputs

**Inbox Config**
1. Schema: "what the output must look like" (shape + types + constraints)
2. Mapping/Rules: "how to populate it from normalized inputs"
3. Validation Policy: "what counts as success vs degraded vs failed"
