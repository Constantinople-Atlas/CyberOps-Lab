# SOC-006 — Threat Hunting for APT Activity

## Simulated observations
| Event | Observation |
|---|---|
| L-01 | Multiple failed login attempts against an employee account. |
| L-02 | A successful login shortly after the failed attempts. |
| L-03 | The account accessed an internal server it rarely uses. |
| L-04 | An endpoint generated an alert for unusual process activity. |
| L-05 | The endpoint communicated with an unfamiliar external domain. |

## Investigation approach
- Form a hypothesis from the suspicious authentication pattern.
- Review login time, source, device, and account context.
- Check whether internal-server access was authorised and consistent with responsibilities.
- Correlate endpoint and network logs.
- Document findings, gaps, and recommended follow-up.

## Conclusion
Suspicious patterns require investigation, but unfamiliar activity does not automatically establish compromise or APT attribution.

Evidence type: simulated training scenario.

Result: **5/5 (100%)**.
