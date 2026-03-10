# Ops Runbook

## Daily Operational Checks
- XML files received
- EFT files generated
- Reply files received
- No unhandled FAILED transactions

---

## Common Scenarios

| Scenario | Action |
|--------|--------|
| Duplicate XML | Automatically ignored |
| Duplicate transaction | Blocked |
| Warning reply | No action required |
| Failed transaction | Correct data and resubmit XML |

---

## Reprocessing
- Correct source data
- Re-upload XML
- System safely deduplicates