# Webhooks

Sema uses webhooks to notify your application when events occur in your Inboxes. This document covers Sema's webhook implementation, which follows the [Standard Webhooks](https://www.standardwebhooks.com/) specification.

## Overview

Webhooks are HTTP callbacks that Sema sends to your configured endpoint when an Item is ready for consumption. Instead of polling Sema's API, your application receives real-time notifications with the data it needs.

**Key characteristics:**
- Server-to-server HTTP POST requests
- Cryptographically signed for authenticity
- Retried automatically on failure
- Configurable payload density (thin or full)

## Standard Webhooks Compliance

Sema implements the [Standard Webhooks specification](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md) to provide a secure, consistent, and interoperable webhook interface.

### Headers

Every webhook request includes these headers:

| Header | Description |
|--------|-------------|
| `webhook-id` | Unique identifier for this webhook event (use as idempotency key) |
| `webhook-timestamp` | Unix timestamp (seconds) when the webhook was sent |
| `webhook-signature` | Signature(s) for verification |

Example:
```
webhook-id: msg_2KWPBgLlAfxdpx2AI54pPJ85f4W
webhook-timestamp: 1674087231
webhook-signature: v1,K5oZfzN95Z9UVu1EsfQmfVNQhnkZ2pj9o9NDN/H/pI4=
```

### Signature Scheme

Sema uses **HMAC-SHA256** (symmetric) signatures by default.

**Secret format:** Base64-encoded, prefixed with `whsec_` for identification.
Example: `whsec_MfKQ9r8GKYqrTwjUPD8ILPZIo2LaLaSw`

**Signed content:** The signature covers the message ID, timestamp, and payload concatenated with periods:
```
{webhook-id}.{webhook-timestamp}.{payload}
```

For example:
```
msg_2KWPBgLlAfxdpx2AI54pPJ85f4W.1674087231.{"schema_version":"1.0","event_type":"ITEM_READY",...}
```

## Payload Structure

### Event Types

| Event | Description |
|-------|-------------|
| `ITEM_READY` | An Item has been processed and is ready for consumption |

### Schema

All payloads follow this structure:

```json
{
  "schema_version": "1.0",
  "tenant_id": "acme-corp",
  "inbox_id": "550e8400-e29b-41d4-a716-446655440000",
  "item_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "inbound_channel": "api",
  "event_type": "ITEM_READY",
  "occurred_at": "2024-01-15T10:30:00.000Z",
  "deliverable": { ... }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `schema_version` | string | Always `"1.0"` for this version |
| `tenant_id` | string | Your tenant identifier |
| `inbox_id` | UUID | The Inbox that received the Item |
| `item_id` | UUID | Unique identifier for the Item |
| `inbound_channel` | string | Inbound channel (`api` or `email`) |
| `event_type` | string | Event type (currently `ITEM_READY`) |
| `occurred_at` | ISO 8601 | When the event occurred |
| `deliverable` | object | The Item data (structure depends on payload mode) |

## Thin vs Full Payloads

Sema supports two payload modes, configurable per-Inbox:

### Full Payloads (Default)

Full payloads include all processed Item data directly in the webhook:

```json
{
  "schema_version": "1.0",
  "tenant_id": "acme-corp",
  "inbox_id": "550e8400-e29b-41d4-a716-446655440000",
  "item_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "inbound_channel": "email",
  "event_type": "ITEM_READY",
  "occurred_at": "2024-01-15T10:30:00.000Z",
  "deliverable": {
    "raw_ref": "s3://sema-raw/tenant/inbox/item/raw.eml",
    "normalized_ref": "s3://sema-normalized/tenant/inbox/item/normalized.json",
    "attachments": [
      {
        "filename": "invoice.pdf",
        "content_type": "application/pdf",
        "size_bytes": 102400,
        "ref": "s3://sema-attachments/tenant/inbox/item/0_invoice.pdf"
      },
      {
        "filename": "screenshot.png",
        "content_type": "image/png",
        "size_bytes": 54321,
        "ref": "s3://sema-attachments/tenant/inbox/item/1_screenshot.png",
        "content_id": "screenshot001@example.com"
      }
    ],
    "content_summary": {
      "subject": "Bug Report with Screenshot",
      "from": "user@example.com",
      "to": ["support@acme-corp.com"],
      "body_preview": "I found a bug. See the screenshot below...",
      "body_html": "<p>I found a bug. See the screenshot below:</p><img src=\"cid:screenshot001@example.com\"><p>Please fix ASAP.</p>",
      "received_at": "2024-01-15T10:29:45.000Z"
    },
    "sender": {
      "address": "user@example.com",
      "display_name": "Example User",
      "domain": "example.com",
      "verified": true
    }
  }
}
```

**Advantages:**
- Self-contained: no additional API calls needed
- Lower latency for consumers
- Simpler integration

**Trade-offs:**
- Larger payload size
- Data is pushed regardless of consumer interest
- Less control over data access auditing

### Thin Payloads

Thin payloads include only identifiers and references:

```json
{
  "schema_version": "1.0",
  "tenant_id": "acme-corp",
  "inbox_id": "550e8400-e29b-41d4-a716-446655440000",
  "item_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "inbound_channel": "api",
  "event_type": "ITEM_READY",
  "occurred_at": "2024-01-15T10:30:00.000Z",
  "deliverable": {
    "raw_ref": "s3://sema-raw/tenant/inbox/item/raw.eml",
    "normalized_ref": "s3://sema-normalized/tenant/inbox/item/normalized.json"
  }
}
```

**Advantages:**
- Smaller payload size
- Consumer explicitly fetches only needed data
- Better audit trail for data access
- More flexibility for future changes

**Trade-offs:**
- Requires additional API call to fetch Item details
- Higher latency for consumers who need full data

### Choosing a Mode

Configure `payload_mode` in your Inbox settings:

| Mode | Value | Use When |
|------|-------|----------|
| Full | `"full"` | Consumer needs all data immediately; simpler integration preferred |
| Thin | `"thin"` | Data access auditing required; bandwidth constrained; consumer selective about data |

### Inline Images

Emails often contain inline images (e.g., screenshots pasted into the body). These are referenced in HTML using `cid:` URLs and delivered as attachments with a `content_id` field.

**How it works:**

1. The `body_html` field in `content_summary` contains the full HTML body with `cid:` references (e.g., `<img src="cid:screenshot001@example.com">`)
2. Inline image attachments include a `content_id` field matching the `cid:` reference (e.g., `"content_id": "screenshot001@example.com"`)
3. To render inline images, replace `cid:` references with presigned URLs from the attachments API

**Example resolution:**

```python
# Fetch attachments with presigned URLs
attachments = get_item_attachments(item_id)

# Build a lookup from content_id to download URL
cid_to_url = {
    att["content_id"]: att["download_url"]
    for att in attachments
    if att.get("content_id")
}

# Replace cid: references in HTML
html = content_summary["body_html"]
for cid, url in cid_to_url.items():
    html = html.replace(f"cid:{cid}", url)
```

## Enrichment Data

When enrichment is enabled for an Inbox, the webhook `deliverable` includes an `enrichment` section containing results from the enrichment pipeline. Webhook delivery is **deferred** until enrichment completes, so results are always available when the webhook fires.

### Enrichment in Full Mode

Full payloads include complete enrichment results, including extracted text:

```json
{
  "deliverable": {
    "raw_ref": "s3://...",
    "normalized_ref": "s3://...",
    "content_summary": { ... },
    "sender": { ... },
    "attachments": [ ... ],
    "enrichment": {
      "pipeline_run_id": "a1b2c3d4-...",
      "status": "completed",
      "steps": {
        "text_extract": {
          "status": "completed",
          "extracted_text": "Full extracted text from the document...",
          "total_text_length": 4500,
          "page_count": 3,
          "table_count": 1,
          "source": "attachments"
        }
      }
    }
  }
}
```

### Enrichment in Thin Mode

Thin payloads include enrichment metadata but **omit large content fields** like `extracted_text`:

```json
{
  "deliverable": {
    "raw_ref": "s3://...",
    "normalized_ref": "s3://...",
    "enrichment": {
      "pipeline_run_id": "a1b2c3d4-...",
      "status": "completed",
      "steps": {
        "text_extract": {
          "status": "completed",
          "total_text_length": 4500,
          "page_count": 3,
          "table_count": 1,
          "source": "attachments"
        }
      }
    }
  }
}
```

### Enrichment Fields

| Field | Description |
|-------|-------------|
| `pipeline_run_id` | UUID of the pipeline run |
| `status` | Overall pipeline status: `completed`, `failed`, `in_progress`, `pending` |
| `steps` | Per-step results keyed by step slug (e.g., `text_extract`) |

Each step includes a `status` field plus step-specific results. The `steps` object is extensible — current steps include `text_extract` and `pii_detect` (see [PII Detection](pii-detection.md)), with future types (tagging, embeddings) adding additional keys.

### When Enrichment is Disabled

When enrichment is not enabled for an Inbox, the `enrichment` field is absent from the deliverable. Webhook delivery timing is unchanged from the default behavior.

### Delivery Timing

When enrichment is enabled, webhook delivery is deferred until the enrichment pipeline completes. This means:

- Slightly later delivery compared to non-enriched items
- But the webhook contains **everything** — no follow-up API calls needed
- If enrichment fails, the webhook still fires with the failure status in the enrichment section

## Receiving Webhooks

### Signature Verification

Always verify webhook signatures before processing.

> **Tip:** The official SDKs (`sema-sdk` for Python, `@withsema/sdk` for Node.js) handle signature verification, timestamp tolerance, and payload parsing automatically.
Here's how to verify manually:

**Python:**
```python
import hmac
import hashlib
import base64
import time

def verify_webhook(payload: bytes, headers: dict, secret: str) -> bool:
    # Extract the base64 secret (remove whsec_ prefix)
    secret_bytes = base64.b64decode(secret.replace("whsec_", ""))

    webhook_id = headers.get("webhook-id")
    webhook_timestamp = headers.get("webhook-timestamp")
    webhook_signature = headers.get("webhook-signature")

    if not all([webhook_id, webhook_timestamp, webhook_signature]):
        return False

    # Check timestamp is within tolerance (5 minutes)
    current_time = int(time.time())
    if abs(current_time - int(webhook_timestamp)) > 300:
        return False

    # Construct signed content
    signed_content = f"{webhook_id}.{webhook_timestamp}.{payload.decode('utf-8')}"

    # Calculate expected signature
    expected_sig = base64.b64encode(
        hmac.new(secret_bytes, signed_content.encode(), hashlib.sha256).digest()
    ).decode()

    # Check against provided signatures (may be multiple for rotation)
    for sig in webhook_signature.split(" "):
        if sig.startswith("v1,"):
            provided_sig = sig[3:]  # Remove "v1," prefix
            if hmac.compare_digest(expected_sig, provided_sig):
                return True

    return False
```

**Node.js:**
```javascript
const crypto = require('crypto');

function verifyWebhook(payload, headers, secret) {
  // Extract the base64 secret (remove whsec_ prefix)
  const secretBytes = Buffer.from(secret.replace('whsec_', ''), 'base64');

  const webhookId = headers['webhook-id'];
  const webhookTimestamp = headers['webhook-timestamp'];
  const webhookSignature = headers['webhook-signature'];

  if (!webhookId || !webhookTimestamp || !webhookSignature) {
    return false;
  }

  // Check timestamp is within tolerance (5 minutes)
  const currentTime = Math.floor(Date.now() / 1000);
  if (Math.abs(currentTime - parseInt(webhookTimestamp)) > 300) {
    return false;
  }

  // Construct signed content
  const signedContent = `${webhookId}.${webhookTimestamp}.${payload}`;

  // Calculate expected signature
  const expectedSig = crypto
    .createHmac('sha256', secretBytes)
    .update(signedContent)
    .digest('base64');

  // Check against provided signatures (may be multiple for rotation)
  const signatures = webhookSignature.split(' ');
  for (const sig of signatures) {
    if (sig.startsWith('v1,')) {
      const providedSig = sig.slice(3); // Remove "v1," prefix
      if (crypto.timingSafeEqual(
        Buffer.from(expectedSig),
        Buffer.from(providedSig)
      )) {
        return true;
      }
    }
  }

  return false;
}
```

### Idempotency

Use the `webhook-id` header as an idempotency key to prevent duplicate processing:

```python
def handle_webhook(request):
    webhook_id = request.headers.get("webhook-id")

    # Check if already processed (e.g., in Redis with 5-minute TTL)
    if redis.exists(f"webhook:{webhook_id}"):
        return Response(status=200)  # Already processed, acknowledge

    # Process the webhook
    process_item(request.json())

    # Mark as processed
    redis.setex(f"webhook:{webhook_id}", 300, "1")

    return Response(status=200)
```

### Response Codes

Return appropriate HTTP status codes:

| Status | Meaning | Sema's Action |
|--------|---------|---------------|
| `2xx` | Success | Delivery complete |
| `4xx` (except `429`) | Client error / non-retriable | Mark delivery as failed (no retry) |
| `429` | Rate limited | Retry with backoff |
| `5xx` | Server error | Retry with backoff |
| Network/timeout | Transport failure | Retry with backoff |

## Reliability & Delivery

### Retry Schedule

Failed deliveries are retried with exponential backoff:

| Attempt | Delay | Cumulative Time |
|---------|-------|-----------------|
| 1 | Immediate | 0s |
| 2 | 5 seconds | 5s |
| 3 | 25 seconds | ~30s |
| 4 | 125 seconds | ~2.5m |
| 5 | 625 seconds | ~13m |
| 6 | 3125 seconds | ~65m |
| 7 | 15625 seconds | ~5.4h |
| 8 | 78125 seconds | ~27h |
| 9 | 24 hours (cap) | ~51h |
| 10 | 24 hours (cap) | ~75h |

After 10 failed attempts (~3 days), the delivery is marked as failed (terminal).

### Timeouts

By default, Sema waits **15 seconds** for a response (configurable). Design your webhook handler to:
- Acknowledge quickly (return 2xx)
- Process asynchronously if needed
- Avoid long-running operations in the request path

### Failure Notifications

When webhooks fail repeatedly, Sema:
1. Continues retrying per the schedule above
2. Records delivery attempts and marks terminal failures after max attempts
3. Emits delivery outcome events (`DELIVERY_SUCCEEDED` / `DELIVERY_FAILED`) for downstream monitoring (dashboard/alerts are planned)

## Security Considerations

### HTTPS Enforcement

Webhook endpoints **should** use HTTPS.

**Note:** HTTPS enforcement is not currently enforced in code; treat it as a requirement for production deployments and apply it at the edge (e.g. load balancer policy) until Sema enforces it directly.

### Secret Rotation

**Planned:** zero-downtime secret rotation.

Today, Sema signs each webhook with a **single** secret and sends a single `Webhook-Signature` value.

When rotation support is added, the header will include multiple signatures during a transition window and receivers should try each signature until one matches.

### SSRF Prevention (Implementation Note)

**Planned:** egress restrictions / SSRF prevention.

Today, webhook delivery is a direct outbound HTTP request from the delivery worker process. For production deployments, run webhook workers in a network environment that prevents access to internal/private ranges.

## Configuration

### Inbox Webhook Settings

| Setting | Description | Default |
|---------|-------------|---------|
| `webhook_url` | HTTPS endpoint for webhook delivery | Required |
| `webhook_secret` | Signing secret (auto-generated if not provided) | Auto |
| `payload_mode` | `"full"` or `"thin"` | `"full"` |

### Environment Variables (Delivery Worker)

| Variable | Description | Default |
|----------|-------------|---------|
| `SEMA_WEBHOOK_TIMEOUT_MS` | Request timeout in milliseconds | `15000` |
| `SEMA_WEBHOOK_MAX_ATTEMPTS` | Maximum retry attempts | `10` |

## Related Documentation

- [Architecture](architecture.md) — System design and Delivery Worker details
