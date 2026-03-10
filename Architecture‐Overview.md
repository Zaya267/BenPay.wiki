# Architecture Overview

## High-Level Flow

XML File
↓
AWS S3 (Inbound)
↓
Lambda (File Hash & Guard)
↓
Snowflake (Staging → Core)
↓
EFT File (Snowflake SQL)
↓
AWS S3 (Outbound)
↓
Bank
↓
Reply File
↓
Snowflake (Reconciliation + Intelligence)

## Design Principles
- Deterministic payment processing
- Idempotent ingestion
- Bank reply is the source of truth
- Intelligence is advisory only