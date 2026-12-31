# SOC-005 — APT Investigation and MITRE ATT&CK Mapping

## Simulated Northstar Finance observations
| Event | Observation |
|---|---|
| E-01 | Employee account accessed the network from an unfamiliar location. |
| E-02 | Account accessed internal resources outside its normal responsibilities. |
| E-03 | Unexpected administrative permission changes were recorded. |
| E-04 | Unusual outbound data transfers were detected. |

## Exercise mapping
- E-02: Discovery.
- E-03: Privilege Escalation.
- E-04: possible Data Exfiltration.
- E-01: unfamiliar login context requiring validation.

## Conclusion
The observations were suspicious and warranted correlation and further investigation. They did not, by themselves, prove an APT or confirm data theft.

Evidence type: simulated training scenario.

Result: **5/5 (100%)**.
