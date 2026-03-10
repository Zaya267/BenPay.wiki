# EasyPay / BenPay

## End-to-End AWS + Snowflake + Snowflake Intelligence Solution

This wiki is the **implementation guide** for building a bank‑grade EFT processing platform.

### What this solution does
- Ingests XML payment files
- Prevents file-level and transaction-level duplicates
- Generates bank-compliant EFT files
- Processes bank reply / acknowledgement files
- Reconciles settlement results
- Uses Snowflake Intelligence for insight (not payment decisions)

### How to use this wiki
Follow the pages **in order**.  
Each page builds on the previous one.

---

## Wiki Structure

1. Architecture Overview  
2. Local Dev Prerequisites  
3. AWS Setup  
4. Snowflake Setup  
5. Data Model  
6. File Ingestion  
7. Duplicate Prevention  
8. EFT Generation  
9. Bank Reply Processing  
10. Reconciliation  
11. Snowflake Intelligence  
12. End-to-End Test Flow  
13. Ops Runbook
