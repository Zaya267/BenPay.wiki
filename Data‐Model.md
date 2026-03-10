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

