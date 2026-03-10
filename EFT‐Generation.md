# EFT Generation

## Purpose
Generate bank-compliant EFT files using deterministic SQL.

---

## EFT Outbound Table

```sql
CREATE TABLE CORE.EFT_OUTBOUND (
    EFT_LINE STRING,
    BATCH_REF STRING,
    LINE_TYPE STRING,
    SEQ_NO NUMBER,
    CREATED_TS TIMESTAMP
);


Generation Rules

Only STATUS = 'PENDING' transactions
Fixed-width format
Balanced debit and credit totals
One EFT per batch


Export EFT File
COPY INTO @AWS_EFT_STAGE
FROM (
    SELECT EFT_LINE
    FROM CORE.EFT_OUTBOUND
    ORDER BY SEQ_NO
)
FILE_FORMAT = (TYPE = CSV FIELD_DELIMITER = NONE)
SINGLE = TRUE;

