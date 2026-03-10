XML File
 ↓
AWS S3 (Inbound)
 ↓
Lambda (Hash + Guard)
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
Snowflake Reconciliation + Intelligence