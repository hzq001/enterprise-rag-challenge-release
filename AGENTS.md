# AGENTS.md

## Purpose

This repository is a public, reproducible release of a human-style Vision RAG workflow for enterprise annual-report question answering.

## Working rules

1. Preserve the existing commit history and the evidence already recorded in `README.md`, `00_方案/`, `03_测试集/`, `04_评分/`, and `05_结果/`.
2. Do not add API keys, cookies, private PDFs, cached model files, or other credentials. Use environment variables for model access.
3. Do not change a reported score, answer key, or verification result unless the underlying run and the changed evidence are recorded.
4. Prefer the documented one-question-at-a-time workflow:
   `scan_index -> read_text/read_vision -> deep-read -> verify_answer`.
5. For numeric answers, record the raw value, scale, unit, currency, period, quote, and physical page. For N/A, record the searched terms and why the field was not disclosed.
6. Keep model and runtime details explicit. Record the exact model, base URL, input mode, OCR engine, date, and command for every new evidence run.
7. Keep public documentation safe to share. Do not include private customer data, unpublished credentials, or claims that were not verified.
8. Before a submission, verify that the default branch contains the intended `AGENTS.md`, Evidence Pack, reproducible commands, and a runnable release or live URL. Do not claim a live deployment unless it has been tested from an external client.

## Repository map

- `00_方案/`: design and decision rules.
- `01_skill/`: Vision RAG skill and tools.
- `03_测试集/`: public question sets, templates, submissions, and review reports.
- `04_评分/`: scoring implementations.
- `05_结果/`: recorded validation results.
- `06_Evidence_Pack/`: Codex challenge evidence and submission checklist.

## Safe validation

Use the commands in `README.md` and `06_Evidence_Pack/README.md`. Never replace an existing evidence result with an unverified rerun.
