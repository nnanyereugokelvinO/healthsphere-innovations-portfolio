# HS-SOC-001 — Credential Attack Investigation

## Project Overview

This project demonstrates a practical Security Operations Centre (SOC) investigation into suspected automated credential attack activity using Microsoft Sentinel and Kusto Query Language (KQL).

The investigation was conducted in an authorised Cyber Range training environment as part of the HealthSphere Innovations cybersecurity portfolio.

## Objectives

- Investigate suspicious authentication activity.
- Identify suspicious source IP addresses and targeted accounts.
- Analyse authentication attack timelines.
- Develop and test threshold-based detection logic.
- Assess potential business and security impacts.
- Produce professional incident documentation.

## Tools and Technologies

- Microsoft Azure
- Microsoft Sentinel
- Log Analytics
- Kusto Query Language (KQL)
- GitHub

## Key Findings

| Investigation Metric | Result |
|---|---|
| Detection threshold | 20 failed logins per minute |
| Observed peak | 46 failed logins per minute |
| Qualifying detection intervals | 27 |
| Detection intervals examined | 13 |
| Successful authentication | None observed from the investigated source in the earlier 90-day search |
| Confirmed compromise | Not established |
| Threat classification | Suspected automated credential attack |

## Investigation Methodology

1. Examine available authentication telemetry.
2. Identify failed authentication events.
3. Analyse targeted accounts and source IP addresses.
4. Investigate successful authentication activity.
5. Construct an authentication timeline.
6. Develop threshold-based detection logic.
7. Assess potential business impact.
8. Document findings and recommend containment measures.

## Professional Competencies Demonstrated

- Intrusion Detection and Analysis
- Cyber Security Operations
- Threat Understanding
- Protective Security
- Incident Documentation
- Detection Engineering
- Evidence-Based Security Analysis

## Recommended Security Improvements

- Apply approved network containment controls.
- Strengthen privileged account protection.
- Preserve relevant forensic evidence.
- Develop and validate Microsoft Sentinel analytics rules.
- Tune detection thresholds to reduce false positives and false negatives.

## Investigation Limitations

The investigation identified suspicious activity but did not establish successful compromise.

Only 13 of the 27 qualifying detection intervals were examined. Full attribution requires further investigation.

The detection threshold was selected for training purposes and has not been validated for production deployment.

Healthcare business impacts are hypothetical scenario assessments. No actual patient data breach was established.

Containment measures were recommended, not executed.

## Project Status

- [x] Authentication investigation
- [x] Timeline analysis
- [x] Detection query testing
- [x] Incident response assessment
- [x] Incident report sections drafted
- [x] Final incident report uploaded
- [x] KQL query files uploaded
- [x] Evidence register created and verified
- [ ] Supporting screenshots verified and approved for publication

The investigation and technical documentation are complete.
Supporting screenshot publication remains pending Cyber Range
permission and verification of the redacted original evidence.

## Author

Nnanyereugo Kelvin Oranezu

HealthSphere Innovations | Cybersecurity and Information Security Portfolio
