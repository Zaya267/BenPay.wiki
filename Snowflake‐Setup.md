# Snowflake Setup

## Database & Schemas

```sql
CREATE DATABASE EASYPAY;
CREATE SCHEMA EASYPAY.STAGING;
CREATE SCHEMA EASYPAY.CORE;
CREATE SCHEMA EASYPAY.AUDIT;

External Stage (S3)
Create an external stage pointing to AWS S3 for EFT exports.


---

# ✅ `05-Data-Model.md`

```markdown
# Data Model

## File Registry (File-Level Deduplication)

```sql
CREATE TABLE AUDIT.FILE_REGISTRY (
    FILE_NAME STRING,
    FILE_TYPE STRING,
    FILE_HASH STRING,
    FILE_SIZE NUMBER,
    LOAD_TS TIMESTAMP,
    STATUS STRING,
    CONSTRAINT UQ_FILE UNIQUE (FILE_HASH, FILE_TYPE)
);

Raw XML Storage
CREATE TABLE STAGING.RAW_XML_FILES (
    FILE_NAME STRING,
    LOAD_TS TIMESTAMP,
    RAW_XML VARIANT
);

Payment Transactions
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

s3://easypay-benpay/inbound/xml/

## Ingestion Logic

1. File uploaded to S3
2. Lambda calculates SHA-256 hash
3. Hash inserted into FILE_REGISTRY
4. Duplicate files are rejected
5. New files are loaded into Snowflake

## XML Parsing

```sql
INSERT INTO CORE.PAYMENT_TRANSACTIONS
SELECT
    HASH(
        r.value:"TransactionReference"::STRING,
        r.value:"PayeeAccountNumber"::STRING,
        r.value:"AmountNet"::NUMBER,
        CURRENT_DATE
    ),
    r.value:"TransactionReference"::STRING,
    RAW_XML:"ExtractPayment":"BatRef"::STRING,
    r.value:"PayeeAccountNumber"::STRING,
    r.value:"AmountNet"::NUMBER(18,2),
    CURRENT_DATE,
    'PENDING',
    CURRENT_TIMESTAMP
FROM STAGING.RAW_XML_FILES,
LATERAL FLATTEN(input => RAW_XML:"ExtractPayment":"Rec") r;

---

# ✅ `07-Duplicate-Prevention.md`

```markdown
# Duplicate Prevention

## File-Level
- SHA-256 hash
- Enforced via FILE_REGISTRY unique constraint

## Transaction-Level
Canonical Transaction ID:


HASH(transaction_ref, account_number, amount, payment_date)

Prevents:
- File replays
- Accidental reprocessing
- Double payments

## Near-Duplicate Detection (Advisory)

```sql
CREATE TABLE CORE.DUPLICATE_CANDIDATES (
    TRANSACTION_ID STRING,
    POSSIBLE_MATCH_ID STRING,
    SIMILARITY_SCORE NUMBER(5,2),
    REASON STRING,
    DETECTED_TS TIMESTAMP
);


---

# ✅ `08-EFT-Generation.md`

```markdown
# EFT Generation

## EFT Outbound Table

```sql
CREATE TABLE CORE.EFT_OUTBOUND (
    EFT_LINE STRING,
    BATCH_REF STRING,
    LINE_TYPE STRING,
    SEQ_NO NUMBER,
    CREATED_TS TIMESTAMP
);

EFT Rules

Only STATUS = 'PENDING'
Balanced debit/credit
Fixed-width bank format

Export

COPY INTO @AWS_EFT_STAGE
FROM (
    SELECT EFT_LINE
    FROM CORE.EFT_OUTBOUND
    ORDER BY SEQ_NO
)
FILE_FORMAT = (TYPE = CSV FIELD_DELIMITER = NONE)
SINGLE = TRUE;


---

# ✅ `09-Bank-Reply-Processing.md`

```markdown
# Bank Reply Processing

## Reply Upload Location


s3://easypay-benpay/inbound/reply/

## Reply Table

```sql
CREATE TABLE CORE.BANK_REPLY (
    TRANSACTION_ID STRING,
    MESSAGE_CODE STRING,
    MESSAGE_TEXT STRING,
    LOAD_TS TIMESTAMP,
    CONSTRAINT UQ_REPLY UNIQUE (TRANSACTION_ID, MESSAGE_CODE)
);

Duplicate reply files are blocked using FILE_REGISTRY.

---

# ✅ `10-Reconciliation.md`

```markdown
# Reconciliation

## Status Mapping

```sql
UPDATE CORE.PAYMENT_TRANSACTIONS t
SET STATUS =
    CASE
        WHEN r.MESSAGE_CODE LIKE '000%' THEN 'SUCCESS'
        WHEN r.MESSAGE_CODE LIKE '00080%' THEN 'SUCCESS_WITH_WARNING'
        ELSE 'FAILED'
    END
FROM CORE.BANK_REPLY r
WHERE t.TRANSACTION_ID = r.TRANSACTION_ID;

Rules

Bank reply is the source of truth
EFT success ≠ settlement success


---

# ✅ `11-Snowflake-Intelligence.md`

```markdown
# Snowflake Intelligence

## Purpose
Snowflake Intelligence provides:
- Anomaly detection
- Near-duplicate detection
- Bank reply summaries
- Ops and audit insights

## Guardrails
- AI never creates payments
- AI never changes transaction status
- AI outputs are advisory only

## Anomalies

```sql
CREATE TABLE CORE.PAYMENT_ANOMALIES (
    TRANSACTION_ID STRING,
    ANOMALY_TYPE STRING,
    SEVERITY STRING,
    DESCRIPTION STRING,
    DETECTED_TS TIMESTAMP
);


---

# ✅ `12-End-to-End-Test-Flow.md`

```markdown
# End-to-End Test Flow

1. Upload XML file
2. Confirm FILE_REGISTRY entry
3. Validate PAYMENT_TRANSACTIONS
4. Generate EFT file
5. Upload bank reply file
6. Run reconciliation
7. Validate final statuses