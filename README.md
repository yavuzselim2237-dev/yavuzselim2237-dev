<div align="center">
  <h1>Yavuz Selim</h1>
  <p><strong>Python &amp; n8n Automation | API, CRM, Webhook &amp; AI Integrations</strong></p>
  <p>
    Building deterministic business workflows, resilient webhook pipelines, and privacy-first document automation for remote international teams.
  </p>
</div>

---

### Engineering Focus

I build automation systems with backend engineering discipline rather than fragile glue scripts:

- **n8n &amp; Python Workflow Automation:** Modular workflows with explicit validation, structured logging, error branches, and handover runbooks.
- **Reliable API, CRM &amp; Webhook Engineering:** Constant-time HMAC-SHA256 verification, replay-window protection, SHA-256 idempotency, exponential backoff retries, and Dead Letter Queue (DLQ) replay.
- **Deterministic Business Rules &amp; Financial Math:** Exact `decimal.Decimal` calculations for RFQs, tariffs, VAT reconciliation, and configurable margin guards (`$0` LLM cost where deterministic logic suffices).
- **Privacy-First AI Document Triage:** Strict pre-LLM PII redaction (IBAN, national ID, credit card, email, phone), NUL/zero-width prompt-injection quarantine, and schema-validated fallback routing.

---

### Featured Engineering Demonstrations

> **Transparency Note:** The repositories below are standalone **engineering demonstrations** built with synthetic datasets and automated test suites to showcase production-grade architecture and verification standards.

| Repository | Focus | Core Safeguards |
|---|---|---|
| [`freight-rfq-automation-demo`](https://github.com/yavuzselim2237-dev/freight-rfq-automation-demo) | Multi-modal Freight RFQ Evaluation (Ocean / Air / Road) | Exact `Decimal` tariffs, `>=25%` margin guard, hazmat/cold-chain compliance gate, SHA-256 webhook deduplication |
| [`reliable-webhook-sync-demo`](https://github.com/yavuzselim2237-dev/reliable-webhook-sync-demo) | Resilient Webhook-to-ERP Synchronization | HMAC-SHA256 + 300s replay guard, `PAYLOAD_CONFLICT` detection, v1/v2 schema quarantine, backoff retries &amp; DLQ replay |
| [`document-intake-triage-demo`](https://github.com/yavuzselim2237-dev/document-intake-triage-demo) | Privacy-First Document Intake &amp; Triage | Pre-LLM PII redaction, 25% Nordic VAT `Decimal` reconciliation, SEV1 prompt-injection quarantine, optional local Ollama adapter with deterministic fallback |

---

### Core Stack

`Python 3` · `n8n` · `REST APIs` · `Webhooks (HMAC)` · `PostgreSQL` · `SQLite` · `Docker` · `JSON Schema` · `GitHub Actions CI` · `Local & Hybrid AI Guardrails`

---

### Background &amp; Collaboration Style

- **Education:** Erzincan University — Information Security Technologies (Associate Degree, graduated August 2026)
- **Collaboration:** Asynchronous written-first workflow (clear specifications, fixed milestones, automated tests, and operational runbooks)
- **Availability:** Remote worldwide (UTC+3 base with EU, UK, and US morning overlap)
- **Portfolio Website:** [https://yavuzselim2237-dev.github.io/](https://yavuzselim2237-dev.github.io/)
