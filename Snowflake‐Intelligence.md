# Snowflake Intelligence

## Purpose
Augment the platform with insight and explainability.

---

## Use Cases
- Near-duplicate detection
- Amount and volume anomalies
- Bank reply summarisation
- Ops and audit investigations

---

## Guardrails
- AI never creates payments
- AI never updates transaction status
- AI is advisory only

---

## Anomaly Table

```sql
CREATE TABLE CORE.PAYMENT_ANOMALIES (
    TRANSACTION_ID STRING,
    ANOMALY_TYPE STRING,
    SEVERITY STRING,
    DESCRIPTION STRING,
    DETECTED_TS TIMESTAMP
);