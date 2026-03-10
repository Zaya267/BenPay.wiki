# Snowflake Setup

## Database & Schemas

```sql
CREATE DATABASE EASYPAY;
CREATE SCHEMA EASYPAY.STAGING;
CREATE SCHEMA EASYPAY.CORE;
CREATE SCHEMA EASYPAY.AUDIT;

External Stage (S3)
Create an external stage pointing to AWS S3 for EFT exports.