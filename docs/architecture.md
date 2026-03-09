# Sema Architecture (Ports & Adapters)

## Goals

- Provide a universal **Inbox → Item** ingestion pipeline with strict separation between:
  1. Product logic (identity, authorization, routing, enrichment)
  2. Transport concerns (SQS/ElasticMQ/in-process)
  3. Storage concerns (S3/MinIO/filesystem)
- Allow local dev to run without AWS while preserving production behavior contracts.

## Non-Goals

- Executing downstream agent logic
- Managing customer IAM inside downstream systems
- Letting provider-specific payloads (SES, SMTP, etc.) leak into core logic

## Core Concepts

- **Inbox**: configuration unit controlling channels, policies, routing, enrichment, retention
- **Item**: normalized unit of inbound content tied to an Inbox; always has a `raw_ref`
- **Canonical Events**: the only messages passed between pipeline stages

## Layering

```
sema_core/domain      - Entities, invariants, domain events (pure)
sema_core/application - Use cases and workflow orchestration (pure + ports)
sema_core/ports       - Interfaces for all external systems
adapters/             - AWS/local implementations of ports
```

**Rule:** Domain + Application contain **no** AWS SDKs, HTTP frameworks, databases, or MIME/OCR libraries.

## Canonical Event Model

All pipeline stages use `ItemEvent` (versioned schema). Provider payloads are translated at the boundary.

## Reliability: Outbox Pattern

State changes (Item rows) and event staging happen in the **same DB transaction**. A dispatcher publishes staged events to the configured EventBus.

This yields consistent behavior across SQS/ElasticMQ/InProcess and supports replay.

## Transport: Queue is an Adapter

Queue transport is **not** the product.

| Environment | Adapter |
|-------------|---------|
| Production | SQS |
| Local prod-like | ElasticMQ (SQS-compatible) |
| Local fast | InProcessEventBus |

Core logic must **not** branch on transport type.

---

## Components

### 1) Ingest Gateway

- Receive inbound email/upload/API payload
- Resolve identity + auth (or mark pending in self-managed modes)
- Store raw bytes in `RawStore`
- Create `Item` record (minimal metadata)
- Stage/publish `ITEM_RECEIVED` via Outbox → EventBus

**Key rule:** Ingest does **no heavy work** (OCR, embeddings). It is a durable capture + policy gate.

### 2) Pipeline Worker

- Consume `ITEM_RECEIVED`
- Parse/normalize/enrich (as configured)
- Route
- Publish next events: `ITEM_QUARANTINED`, `ITEM_NORMALIZED`, `ITEM_READY`, `DELIVERY_REQUESTED`

### 3) Delivery Worker

- Consume `DELIVERY_REQUESTED`
- Sign + POST to customer webhook
- Retry/backoff; mark succeeded/failed
- Optionally publish `DELIVERY_SUCCEEDED` / `DELIVERY_FAILED`

**Reason for separation:** webhook retries/timeouts/DLQs must not contaminate ingest correctness.

### 4) Job Worker

- Poll for pending Jobs (by priority, then created_at)
- Route to appropriate `JobHandler` based on `job_type`
- Execute job and update status (pending → in_progress → completed/failed)
- Update PipelineRun progress when jobs are part of a pipeline
- Handle timeouts for long-running jobs
- Publish `JOB_COMPLETED` / `JOB_FAILED` events

**Jobs vs Enrichment:** Jobs are first-class entities with full status lifecycle, retry logic, and timeout tracking. Enrichment results are stored in `job.result`, not in `item.metadata`. See [Enrichment Pipeline](enrichment.md).

---

## Ports (Interfaces)

All ports are defined in `sema_core/ports/` as abstract base classes.

### Storage Port

**Interface:** `RawStore` in `sema_core/ports/raw_store.py`

Methods: `put`, `get`, `presign_get`, `delete`, `exists`

**Adapters:** `adapters/storage/`

| Adapter | Mode | Status |
|---------|------|--------|
| `FilesystemRawStore` | `filesystem` | ✅ Implemented |
| `S3Store` | `s3`, `minio` | ✅ Implemented |

### Queue / Event Bus Port

**Interface:** `EventBus` in `sema_core/ports/event_bus.py`

Methods: `publish`, `consume`, `ack`, `nack`

**Adapters:** `adapters/queue/`

| Adapter | Mode | Status |
|---------|------|--------|
| `InProcessEventBus` | `inprocess` | ✅ Implemented |
| `SQSEventBus` | `elasticmq`, `sqs` | ✅ Implemented |

### Cache Port

**Interface:** `Cache` in `sema_core/ports/cache.py`

Methods: `get`, `set`, `delete`, `delete_pattern`, `exists`, `close`

**Adapters:** `adapters/cache/`

| Adapter | Mode | Status |
|---------|------|--------|
| `NullCache` | `disabled` | ✅ Implemented |
| `MemoryCache` | `memory` | ✅ Implemented |
| `RedisCache` | `redis` | ✅ Implemented |

### Outbox Port

**Interface:** `Outbox` in `sema_core/ports/outbox.py`

Methods: `stage`, `mark_published`, `mark_failed`, `get_pending`, `increment_retry`

**Adapter:** `PostgresOutbox` in `adapters/db/postgres/outbox.py`

### Repository Ports

**Interfaces:** `sema_core/ports/`

| Port | Description |
|------|-------------|
| `TenantRepository` | Tenant CRUD and lookup |
| `UserRepository` | User CRUD, lookup by email/external_id |
| `OrganizationRepository` | Organization CRUD |
| `InboxRepository` | Inbox CRUD, lookup by owner/email |
| `ItemRepository` | Item CRUD with transaction support, dedupe lookup |
| `DeliveryRepository` | Delivery tracking and attempts |
| `ApiKeyRepository` | API key storage and lookup |
| `AttachmentRepository` | Item attachment storage |
| `JobRepository` | Job lifecycle, worker polling, timeout handling |
| `PipelineRunRepository` | Pipeline run tracking and progress |

**Adapters:** All PostgreSQL implementations in `adapters/db/postgres/`

### Job Handler Port

**Interface:** `JobHandler` in `sema_core/ports/job_handler.py`

Methods: `supports(job_type)`, `execute(job)`, `get_timeout_seconds(job)`

**Handlers:** `services/job_worker/handlers/`

| Handler | Job Type | Description |
|---------|----------|-------------|
| `TextExtractHandler` | `text_extract` | Extract text from attachments via Docling |

### Text Extraction Port

**Interface:** `TextExtractor` in `sema_core/ports/text_extractor.py`

Methods: `extract(request)`, `is_supported(content_type)`

**Adapters:** `adapters/enrichment/`

| Adapter | Mode | Status |
|---------|------|--------|
| `DoclingExtractor` | `docling` | ✅ Implemented |

### Identity & Authorization Ports

- `IdentityResolver` - Resolve sender identity from address
- `AuthorizationEngine` - Check inbound/user permissions (RBAC)

The full RBAC model is defined separately.

---

## Idempotency

Workers must be safe under **at-least-once** delivery.

**Dedupe keys:**
- Primary: `(tenant_id, inbox_id, provider_message_id)`
- Fallback: `(tenant_id, inbox_id, sha256(raw_bytes))`

**Implementation:**
- `ItemRepository.find_by_dedupe_key()` for duplicate detection
- Unique constraint on `(tenant_id, dedupe_key)` in items table
- `ProcessedEvent` table for consumer idempotency

---

## For AI Agents

### Architecture Rules

1. **Domain is pure** - No I/O, no frameworks, no external dependencies
2. **Ports define contracts** - All external access through abstract interfaces
3. **Adapters are swappable** - Same behavior, different implementations
4. **Events are canonical** - Provider payloads translated at boundary
5. **Outbox ensures reliability** - State + event in same transaction

### When Adding Features

1. Define any new port interfaces in `sema_core/ports/`
2. Implement adapters in `adapters/`
3. Use factory functions for DI
4. Never import adapters from domain/application layers
5. Test adapters independently with mocks

### File Locations

| Concern | Location |
|---------|----------|
| Domain entities | `sema_core/domain/entities/` |
| Domain events | `sema_core/domain/events/` |
| Value objects | `sema_core/domain/value_objects/` |
| Port interfaces | `sema_core/ports/` |
| PostgreSQL adapters | `adapters/db/postgres/` |
| Cached repository wrappers | `adapters/db/cached/` |
| Storage adapters | `adapters/storage/` |
| Queue adapters | `adapters/queue/` |
| Cache adapters | `adapters/cache/` |
| Parsing adapters | `adapters/parsing/` |
| Authorization | `adapters/authorization/` |
| Enrichment adapters | `adapters/enrichment/` |
| Job handlers | `services/job_worker/handlers/` |
