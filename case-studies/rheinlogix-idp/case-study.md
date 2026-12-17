# Case Study 03: RheinLogix Supply & Freight GmbH - IDP, Finance & HR Automation Engine
> Disclosure: Independent Portfolio Project - Simulated Business Scenario (Functional Technical Demonstration, Not a Paid Client Engagement).

## 1. Business Problem
Manual vendor invoice and customs receipt processing, German VAT verification errors, duplicate invoices, manual reconciliation, and HR CV screening bottlenecks.

## 2. Solution & Architecture
- Finance Pipeline: Multi-format Upload -> SHA-256 Deduplication -> OCR & Local Ollama Extraction -> Pydantic & German VAT Validation -> Human Approval -> Reconciliation.
- HR Pipeline: PDF/DOCX CV Parsing -> GDPR PII Masking -> Bias-Free 100-Point Scoring Rubric -> Human Review -> Interview Scheduling.
- Tech Stack: Python 3, FastAPI, Pydantic, Ollama (llama3.2:3b & llama3.2-vision), SQLite, Streamlit, n8n, Docker, Pytest (3/3 passing).

## 3. Estimated Before-and-After Impact (Modeled Assumptions)
| Metric | Before (Manual) | After (Automated) |
| :--- | :--- | :--- |
| Invoice Validation & Entry | 8 min/invoice | < 45 sec/invoice |
| Duplicate Detection Rate | Manual spot-check | 100% exact SHA-256 block |
| CV Initial Screening | 10 min/CV | < 30 sec/CV (human-reviewed) |
| Monthly Admin Hours | 140 hrs/mo | 32 hrs/mo |
