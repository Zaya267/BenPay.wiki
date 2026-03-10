# Duplicate Prevention

## File-Level Deduplication
- SHA-256 file hash
- Enforced by FILE_REGISTRY unique constraint

Prevents:
- File replays
- Accidental resubmissions

---

## Transaction-Level Deduplication

Canonical Transaction ID:


HASH(transaction_ref, account_number, amount, payment_date)

Prevents:
- Double payments
- Cross-file duplicates

---

## Near-Duplicate Detection (Advisory)

```sql
CREATE TABLE CORE.DUPLICATE_CANDIDATES (
    TRANSACTION_ID STRING,
    POSSIBLE_MATCH_ID STRING,
    SIMILARITY_SCORE NUMBER(5,2),
    REASON STRING,
    DETECTED_TS TIMESTAMP
);

Near-duplicates are flagged only, never blocked automatically.