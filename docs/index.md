# Sema: Architecture & Engineering Design

I'm [Alex Gibson](https://linkedin.com/in/alex-gibson) — founder, product person, and builder. This is a curated selection of engineering documentation from [Sema](https://docs.withsema.com), a product I designed and built: universal ingestion infrastructure for AI agents.

Sema provides secure Inboxes that accept content (files, emails, API submissions), run configurable enrichment pipelines, and deliver normalized events to downstream systems via webhooks. It's a production SaaS on AWS, with Python and Node SDKs.

These docs are a window into how I think about system design: Architecture decisions, trade-offs, and the "why" behind the engineering. They're pulled directly from the project's living documentation.

These documents allow us to build faster and also within defined guardrails and constraints, both for humans and LLMs.

## System Design

- **[Architecture](architecture.md)** — Ports & adapters, canonical event model, outbox pattern, idempotency, and the full component breakdown (ingest gateway, pipeline worker, delivery worker, job system).

- **[Webhooks & Delivery](webhooks.md)** — Standard Webhooks compliance, HMAC-SHA256 signing, thin vs full payloads, retry schedule, enrichment data delivery, and signature verification examples.

## Enrichment Pipeline

- **[Enrichment Pipeline](enrichment.md)** — Enrichment layer architecture across 6 phases (structural parsing → table extraction → classification → identity/provenance → HITL → schema enforcement), pipeline sequencing design, and the roadmap for language detection and sentiment analysis.

- **[PII Detection](pii-detection.md)** — Microsoft Presidio integration for NLP + pattern-based entity recognition, risk level classification, and structured webhook output.

## Document Security

- **[Document Integrity](document-integrity.md)** — Forensic tampering detection: Error Level Analysis, metadata forensics, digital signature validation, Benford's Law analysis on financial data, and optional vision-model anomaly detection.

- **[AI Document Firewall](ai-document-firewall.md)** — Adversarial content detection for AI pipelines: hidden text extraction, prompt injection pattern matching, Unicode homoglyph/bidi attacks, steganographic content detection, and suspicious document structure analysis.
