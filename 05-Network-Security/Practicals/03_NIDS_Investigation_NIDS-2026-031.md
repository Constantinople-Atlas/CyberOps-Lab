# Practical: NIDS Investigation — NIDS-2026-031

## Exercise type

Simulated network-based intrusion detection investigation. All addresses and events are training data.

## Objective

Investigate unusual outbound communication, identify the source asset, correlate endpoint context, and avoid treating suspicious activity as confirmed compromise without supporting evidence.

## Scenario

A NIDS generated alert `NIDS-2026-031`.

Initial alert information:
- Timestamp: 11:20 AM
- Source IP: `192.168.1.75`
- Destination IP: `203.0.113.50`
- Protocol: TCP
- Destination port: 443
- Detection: Unusual outbound network communication
- Method: Anomaly-based
- Severity: Medium
- Status: New

The destination address is from a documentation-only IP range and is used here as simulated data.

## Investigation and evidence

### 1. Identify the source asset

Asset inventory identified `192.168.1.75` as:
- Device: `FINANCE-PC-05`
- Type: Employee workstation
- Department: Finance
- Operating system: Windows 11

### 2. Review endpoint records

Endpoint records showed an application named `UnknownUpdater.exe` making outbound communication over port 443. The application was not approved, and no approved installation was recorded.

### 3. Interpret the evidence

TCP port 443 is commonly used for HTTPS, but the port number alone does not prove the application protocol, destination legitimacy, or maliciousness. The unapproved application and unusual outbound communication warrant further investigation.

## Analyst decision

The appropriate response was to document the observations, gather supporting evidence, and escalate according to procedure. The evidence supports suspicion, not a confirmed compromise finding.

## Final report

**Alert:** NIDS-2026-031  
**Asset:** FINANCE-PC-05  
**Assessment:** Unusual outbound communication associated with an unapproved application.

The NIDS detected unusual outbound TCP communication from `FINANCE-PC-05` (`192.168.1.75`) to the simulated destination `203.0.113.50` over destination port 443. Asset inventory identified the source as a Finance employee workstation running Windows 11. Endpoint records showed `UnknownUpdater.exe` communicating outbound, and the application was not approved or recorded as an authorised installation. The activity requires further investigation, but the available evidence does not by itself establish compromise or identify the remote service. Findings were documented and escalated.

## Lessons learned

- Asset inventory helps identify the role and owner of a source system.
- Port 443 is common for HTTPS but does not prove application identity.
- Endpoint telemetry can add context to network alerts.
- Unapproved software is a reason to investigate, not automatic proof of malware.
- Reports should state what is known and what remains unconfirmed.

## Completion checklist

- [x] Reviewed the NIDS alert.
- [x] Identified the source asset.
- [x] Reviewed endpoint records.
- [x] Distinguished suspicious observations from confirmed compromise.
- [x] Documented and escalated the findings.
