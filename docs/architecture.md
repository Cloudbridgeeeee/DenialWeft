# DenialWeft — proposed AWS architecture

DenialWeft is designed on AWS to organize denial notices into work queues and surface administrative documentation gaps. Textract extracts scanned notices, Bedrock classifies denial explanations with a customer-configured taxonomy, and billing specialists verify classifications, deadlines and evidence before responding.

## Request flow

1. Denial notice
2. Amazon S3 + KMS
3. Amazon Textract
4. Amazon Bedrock
5. AWS Lambda
6. Work queue
7. Specialist review
8. Case packet

## Services

### Amazon Textract

**Role:** Extract denial notices

Extracts payer names, claim numbers, notice dates and explanation text from scanned letters and portal PDFs, including tables and multi-page notices.

### Amazon Bedrock

**Role:** Classify payer explanations

Classifies each denial explanation against the customer's configured taxonomy and drafts a likely evidence checklist, citing the sentence it relied on.

### Amazon S3

**Role:** Store case documents

Stores denial notices, supporting documents and exported case packets with encryption at rest, versioning and per-customer separation.

### AWS Lambda

**Role:** Run case workflows

Manages document processing, creates and updates cases, applies payer response-window rules and moves cases between work queues.

### AWS KMS

**Role:** Manage encryption keys

Manages the encryption keys for documents and case records that may contain protected health information, with key usage logged for audit.

## Principles

- **PHI handled carefully** — Encrypted with managed keys, least-privilege access and minimum necessary data on screen.
- **Your taxonomy** — Classifications use the denial reasons your team configures.
- **Administrative scope** — The system organizes paperwork; it never assesses care.

## Safeguards

- **Specialists verify everything** — Classifications, deadlines and evidence lists are suggestions until a billing specialist confirms them.
- **No clinical or coding advice** — DenialWeft never judges medical necessity or suggests changing diagnosis or procedure codes.
- **Not legal advice** — Deadlines and checklists are administrative aids; your team and advisers own every response.
- **Protected health information** — KMS-managed encryption, role-based access, audit logs and only the fields each task needs.

## MVP scope

We start with one practice or billing client and its existing denial notices. DenialWeft extracts and classifies each notice against your taxonomy, drafts an evidence checklist and notice date, and billing specialists verify every case before exporting packets.

- Scanned and PDF notice upload
- Classification to your denial taxonomy
- Evidence checklist per case
- Notice date extraction for confirmation
- Case packet export
