# SOC-004 — SOAR Workflow Design

## Simulated scenario
A SIEM generates an unusual-login alert. The SOAR workflow collects account information, checks threat-intelligence context, creates a ticket, and notifies an analyst.

## Workflow
1. SIEM generates the alert.
2. SOAR collects relevant account context.
3. The workflow checks available threat-intelligence context.
4. A ticket is created.
5. An analyst is notified.
6. The final decision remains with the human analyst.

Evidence type: simulated workflow-design exercise; no live account or platform was changed.

Result: **5/5 (100%)**.
