# End-to-End Test Flow

## Test Steps

1. Upload XML file to inbound/xml
2. Verify FILE_REGISTRY entry
3. Validate PAYMENT_TRANSACTIONS records
4. Generate EFT file
5. Upload bank reply file
6. Run reconciliation SQL
7. Confirm final transaction statuses

---

## Expected Outcomes
- No duplicate transactions
- Correct settlement statuses
- Full audit trace available