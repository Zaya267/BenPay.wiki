# Ops Runbook

## Daily Checks
- Inbound files processed
- EFT generated
- Reply received
- No unhandled FAILED transactions

## Common Scenarios

| Scenario | Action |
|-------|--------|
| Duplicate XML | Ignored automatically |
| Duplicate transaction | Blocked |
| Warning reply | No action |
| Failed reply | Correct data and resend |

## Reprocessing
Re-submit corrected XML.
System is idempotent.