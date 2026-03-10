# Reconciliation

## Purpose
Apply bank reply outcomes to payment transactions.

---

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

EFT generation ≠ settlement
Bank reply is source of truth