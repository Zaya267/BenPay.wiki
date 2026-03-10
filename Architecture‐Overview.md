# Architecture Overview

## Purpose
This page describes the end-to-end architecture for the EasyPay / BenPay
payment processing solution built on AWS and Snowflake.

The architecture is designed to be:
- Deterministic (no double payments)
- Idempotent (safe reprocessing)
- Auditable (bank-grade traceability)
- Intelligence-augmented (not AI-driven payments)

---

## High-Level Flow

Source System
|
| XML Payment Files
v
AWS S3 (Inbound)
|
| Lambda – File Hashing & Guard
v
Snowflake (Staging → Core)
|
| SQL-based EFT Generation
v
AWS S3 (Outbound EFT)
|
| Manual Upload / Bank SFTP
v
Bank
|
| Reply / Acknowledgement Files
v
AWS S3 (Inbound Reply)
|
| Lambda – Reply Parsing
v
Snowflake (Reconciliation + Intelligence)

## Key Architectural Principles

- Bank reply file is the source of truth
- Payments are processed exactly once
- AI never creates or approves payments
- All steps are traceable end-to-end