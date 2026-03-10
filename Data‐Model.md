# Data Model

## Purpose
Defines the canonical Snowflake data structures used for ingestion,
deduplication, EFT generation, reconciliation, and intelligence.

---

## File Registry (File-Level Deduplication)

```sql
CREATE TABLE AUDIT.FILE_REGISTRY (
    FILE_NAME STRING,
    FILE_TYPE STRING, -- XML / EFT / REPLY
    FILE_HASH STRING,
    FILE_SIZE NUMBER,
    LOAD_TS TIMESTAMP,
    STATUS STRING,
    CONSTRAINT UQ_FILE UNIQUE (FILE_HASH, FILE_TYPE)
);

## Raw XML Storage
CREATE TABLE STAGING.RAW_XML_FILES (
    FILE_NAME STRING,
    LOAD_TS TIMESTAMP,
    RAW_XML VARIANT
);

## Payment Transactions (Canonical)
CREATE TABLE CORE.PAYMENT_TRANSACTIONS (
    TRANSACTION_ID STRING,
    TRANSACTION_REF STRING,
    BATCH_REF STRING,
    ACCOUNT_NUMBER STRING,
    AMOUNT NUMBER(18,2),
    PAYMENT_DATE DATE,
    STATUS STRING,
    LOAD_TS TIMESTAMP,
    CONSTRAINT UQ_TRANSACTION UNIQUE (TRANSACTION_ID)
);
TRANSACTION_ID enforces transaction-level idempotency.


