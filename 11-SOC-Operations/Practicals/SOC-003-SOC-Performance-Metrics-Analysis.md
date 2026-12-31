# SOC-003 — SOC Performance Metrics Analysis

## Supplied training dataset
- Total alerts: 1,200.
- False positives: 300.
- Average detection time: 12 minutes.
- Average response time: 35 minutes.
- Confirmed incidents: 60.
- Escalated incidents: 24.

## Calculations
- False-positive rate = 300 / 1,200 = **25%**.
- Escalation rate = 24 / 60 = **40% of confirmed incidents**.

## Interpretation
The exercise used average response time after identification as its response measure. MTTR is not defined identically by every organisation; some use it to mean mean time to resolve or recover. Define the metric before comparing results.

Evidence type: supplied training dataset, not live SOC telemetry.

Result: **5/5 (100%)**.
