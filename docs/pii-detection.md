# PII Detection

PII (Personally Identifiable Information) detection scans extracted text for sensitive data using [Microsoft Presidio](https://microsoft.github.io/presidio/). It runs as an enrichment step in the job worker, chained after text extraction.

## How It Works

1. An item arrives (email or API upload)
2. Text extraction (`text_extract`) runs via Docling, producing text from documents
3. PII detection (`pii_detect`) scans that text using Presidio's NLP + pattern recognizers
4. Results are stored in `job.result` and included in the webhook payload under `enrichment.steps.pii_detect`

PII detection runs **in-process** in the job worker (no separate service). It uses spaCy's `en_core_web_lg` language model (~500MB) for NLP-based entity recognition, plus Presidio's built-in pattern recognizers for structured data.

## Detected Entity Types

**NLP-based (spaCy):**
- `PERSON` — names
- `LOCATION` — addresses, cities, countries
- `NRP` — nationalities, religious/political groups
- `DATE_TIME` — dates and times

**Pattern-based (regex + validation):**
- `US_SSN` — Social Security numbers (validated ranges)
- `CREDIT_CARD` — credit card numbers (Luhn-validated)
- `PHONE_NUMBER` — phone numbers
- `EMAIL_ADDRESS` — email addresses
- `US_PASSPORT`, `US_DRIVER_LICENSE`, `US_ITIN`, `US_BANK_NUMBER`
- `IBAN_CODE`, `UK_NHS`, `CRYPTO`, `IP_ADDRESS`, `URL`
- `MEDICAL_LICENSE`, `MAC_ADDRESS`

## Risk Levels

Each scan produces a `risk_level` derived from the entity types found:

| Level | Condition |
|-------|-----------|
| `none` | No PII detected |
| `low` | Only non-financial/non-identity entities (names, phones, emails, locations, dates, URLs, etc.) |
| `high` | Any of: `US_SSN`, `CREDIT_CARD`, `US_BANK_NUMBER`, `IBAN_CODE`, `US_PASSPORT`, `US_DRIVER_LICENSE`, `UK_NHS`, `US_ITIN`, `MEDICAL_LICENSE`, `CRYPTO` |

## Configuration

### Global (Environment Variables)

| Variable | Default | Description |
|----------|---------|-------------|
| `SEMA_ENRICHMENT__PII_ENABLED` | `false` | Load Presidio engine in the job worker |
| `SEMA_ENRICHMENT__PII_SCORE_THRESHOLD` | `0.5` | Minimum confidence score for detected entities |

Language is configured per-inbox via the step config (`config.language`), not globally. PII detection also requires `SEMA_ENRICHMENT__ENABLED=true` (for text extraction via Docling).

### Per-Inbox (Enrichment Pipeline)

The inbox's `enrichment_pipeline` must include both `text_extract` and `pii_detect` steps:

```json
{
  "enabled": true,
  "steps": [
    { "slug": "text_extract", "enabled": true, "config": { "extract_tables": true } },
    { "slug": "pii_detect", "enabled": true, "config": { "language": "en" } }
  ]
}
```

The UI (create/edit inbox dialogs) exposes this as a "Detect PII" checkbox nested under the "Enrichment" toggle.

## Webhook Payload

PII results appear in `deliverable.enrichment.steps.pii_detect`:

```json
{
  "deliverable": {
    "enrichment": {
      "status": "completed",
      "steps": {
        "text_extract": { "status": "completed", "..." : "..." },
        "pii_detect": {
          "status": "completed",
          "detected_at": "2026-02-27T12:00:00+00:00",
          "pii_detected": true,
          "entity_count": 3,
          "risk_level": "high",
          "by_type": {
            "US_SSN": { "count": 1, "max_score": 0.85 },
            "PERSON": { "count": 2, "max_score": 0.85 }
          },
          "entities": [
            { "type": "US_SSN", "start": 42, "end": 53, "score": 0.85 },
            { "type": "PERSON", "start": 11, "end": 21, "score": 0.85 },
            { "type": "PERSON", "start": 60, "end": 72, "score": 0.85 }
          ],
          "text_length": 150,
          "language": "en"
        }
      }
    }
  }
}
```

In **thin** payload mode, the `entities` list is stripped. The summary fields (`pii_detected`, `entity_count`, `risk_level`, `by_type`) are always included.

## Architecture

| Component | Location | Role |
|-----------|----------|------|
| `PiiDetector` port | `sema_core/ports/pii_detector.py` | Abstract interface |
| `PresidioPiiDetector` | `adapters/enrichment/presidio.py` | In-process Presidio adapter |
| `NoopPiiDetector` | `adapters/enrichment/noop_pii.py` | No-op when disabled |
| `PiiDetectHandler` | `services/job_worker/handlers/pii_detect.py` | Job handler with risk/summary logic |
| `PII_DETECT` job type | `sema_core/domain/entities/job.py` | `JobType` enum value |
| Factory | `adapters/enrichment/__init__.py` | `create_pii_detector()` |

The handler reads text from the completed `text_extract` job for the same item. If text extraction hasn't finished yet (both jobs fire in parallel), the PII job raises a retryable error and is retried with backoff.

## Local Development

```bash
# 1. Install dependencies (includes presidio + spacy)
make install-dev

# 2. Download spaCy model (~500MB)
uv pip install https://github.com/explosion/spacy-models/releases/download/en_core_web_lg-3.8.0/en_core_web_lg-3.8.0-py3-none-any.whl

# 3. Start Docling (text extraction)
cd dev && make docling

# 4. Start the job worker with enrichment + PII enabled
SEMA_ENRICHMENT__ENABLED=true SEMA_ENRICHMENT__PII_ENABLED=true make job-worker
```

Quick smoke test (no stack required):

```bash
.venv/bin/python -c "
from presidio_analyzer import AnalyzerEngine
analyzer = AnalyzerEngine()
results = analyzer.analyze(text='SSN: 234-56-7890, name: John Smith', language='en')
for r in results:
    print(f'{r.entity_type}: score={r.score:.2f}')
"
```

## Deployment

The `pii` optional extra is included in the Dockerfile. The spaCy model is downloaded at build time. The job worker Fargate task may need a memory bump (~500MB for the spaCy model).

No new infrastructure required — PII detection runs in the existing job worker process.

## Current Scope (v1)

**Included:**
- Detection + structured reporting (entities, risk level, by_type summary)
- Per-inbox enable/disable via enrichment pipeline config
- UI toggle in create/edit inbox dialogs
- Thin payload stripping (summary only, no entity list)

**Not included (future):**
- Redaction (`presidio-anonymizer` is installed but not wired up; future `mode: "detect" | "redact"` toggle)
- HITL quarantine on PII detection
- Aggregate PII reporting across items/inboxes
- Custom entity recognizers
- Non-English language models

## Related Docs

- [Enrichment Pipeline](enrichment.md) — enrichment layer architecture and future phases
- [Webhooks & Delivery](webhooks.md) — webhook payload format including enrichment data
- [Architecture](architecture.md) — overall system architecture
