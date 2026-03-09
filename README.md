# Sema: Architecture & Engineering Design

Engineering documentation for [Sema](https://docs.withsema.com) — universal ingestion infrastructure for AI agents.

**Browse the docs:** [agibson22.github.io/sema-portfolio-docs](https://agibson22.github.io/sema-portfolio-docs/)

## What's Here

- **Architecture** — Ports & adapters, canonical event model, outbox pattern, idempotency
- **Webhooks & Delivery** — Standard Webhooks, HMAC-SHA256 signing, retry strategy
- **Enrichment Pipeline** — Multi-phase document processing (extraction, PII, integrity, AI firewall)
- **Document Integrity** — Forensic tampering detection (ELA, metadata, Benford's Law, signature validation)
- **AI Document Firewall** — Adversarial content detection (prompt injection, hidden text, Unicode attacks, steganography)
- **PII Detection** — Microsoft Presidio integration with structured risk classification
