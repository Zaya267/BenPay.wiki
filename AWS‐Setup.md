# AWS Setup

## S3 Bucket

Create one bucket:

BenPay

inbound/xml/
inbound/xml_duplicates/
inbound/reply/
inbound/reply_duplicates/
outbound/eft/
archive/xml/
archive/eft/
archive/reply/

## Lambda Functions

### xml_ingest_lambda
Responsibilities:
- Calculate file SHA-256 hash
- Insert file record into Snowflake
- Block duplicate files
- Load XML into Snowflake

### reply_ingest_lambda
Responsibilities:
- Parse bank reply files
- Load reply records into Snowflake
- Block duplicate reply files