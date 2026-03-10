# File Ingestion

## Inbound Location


s3://easypay-benpay/inbound/xml/

## Ingestion Flow

1. XML file uploaded to S3
2. Lambda calculates SHA-256 hash
3. Hash inserted into FILE_REGISTRY
4. Duplicate files rejected
5. Raw XML inserted into Snowflake

---

## XML Parsing into Transactions

```sql
INSERT INTO CORE.PAYMENT_TRANSACTIONS
SELECT
    HASH(
        r.value:"TransactionReference"::STRING,
        r.value:"PayeeAccountNumber"::STRING,
        r.value:"AmountNet"::NUMBER,
        CURRENT_DATE
    ) AS TRANSACTION_ID,
    r.value:"TransactionReference"::STRING,
    RAW_XML:"ExtractPayment":"BatRef"::STRING,
    r.value:"PayeeAccountNumber"::STRING,
    r.value:"AmountNet"::NUMBER(18,2),
    CURRENT_DATE,
    'PENDING',
    CURRENT_TIMESTAMP
FROM STAGING.RAW_XML_FILES,
LATERAL FLATTEN(input => RAW_XML:"ExtractPayment":"Rec") r;

This operation is safe to rerun due to uniqueness constraints.