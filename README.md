# Automated Resume Relevance Scoring (n8n)

## Overview
This project implements a **deterministic, automated resume screening workflow** using **n8n**.  
Resumes uploaded to Google Drive are evaluated against the **latest Job Description (JD)** and scored using **rule-based logic**, with results stored in Google Sheets.

---

## Key Capabilities
- Resume-triggered automation
- Dynamic retrieval of the latest JD (stateless)
- Structured candidate detail extraction using LLM
- Fully deterministic, rule-based relevance scoring
- Resume–JD deduplication (idempotent processing)
- Robust validation and failure handling
- Explainable and auditable outputs

---

## Workflow Summary
1. Resume upload triggers workflow
2. Resume text extraction and validation
3. Latest JD fetched from JD folder
4. Resume and JD merged
5. Duplicate resume–JD check
6. Candidate details extracted (LLM)
7. Mandatory field validation
8. Rule-based relevance scoring
9. Results written to Google Sheets

---

## Relevance Scoring
- **Skill Match:** 70%
- **Experience Match:** 30%
- **Final Score:** 0–100  
Scoring is deterministic — the same resume and JD always produce the same result.

---

## Edge Cases Handled
- **Blank or very short resumes** → marked `INVALID`
- **Missing name, email, or phone** → marked `UNREADABLE`
- **Duplicate resume–JD combinations** → skipped
- **JD updates** → automatically reflected via latest-file selection
- **Partial or noisy resume text** → safely rejected before scoring

All failure cases are logged with reason and timestamp.

---

## Robustness & Reliability
- Idempotent execution using `resume_id + jd_id`
- Early exits prevent unnecessary LLM calls
- Stateless JD handling avoids stale data
- Deterministic scoring ensures reproducibility
- Clear audit trail for all workflow outcomes

---

## Outcome
The system delivers a **production-style, explainable, and reliable resume screening pipeline**, closely aligned with real-world ATS workflows.

---
