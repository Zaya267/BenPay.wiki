# Bank Reply Processing

## Inbound Location


s3://easypay-benpay/inbound/reply/

---

## Processing Flow

1. Reply file uploaded to S3
2. Lambda calculates file hash
3. Duplicate reply files rejected
4. Reply records loaded into Snowflake

---

## Reply Table

```sql
CREATE TABLE CORE.BANK_REPLY (
    TRANSACTION_ID STRING,
    MESSAGE_CODE STRING,
    MESSAGE_TEXT STRING,
    LOAD_TS TIMESTAMP,
    CONSTRAINT UQ_REPLY UNIQUE (TRANSACTION_ID, MESSAGE_CODE)
);

Bank reply is the authoritative settlement result.