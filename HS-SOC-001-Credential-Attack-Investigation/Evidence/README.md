# HS-SOC-001 — Investigation Evidence Register

## Purpose

This register documents supporting evidence collected during
the credential attack investigation conducted using Microsoft
Sentinel and Kusto Query Language (KQL).

## Evidence Register

| Evidence ID | Description | Status |
|---|---|---|
| E01 | Credential attack detection screenshot | Reviewed and redacted; publication pending |
| E02 | Authentication timeline results | Screenshot verification pending |
| E03 | Successful authentication search | Screenshot verification pending |

## Evidence 01 — Credential Attack Detection

### Findings Visually Verified

- Investigation lookback: 120 days.
- Authentication outcome: LogonFailed.
- Aggregation interval: One minute.
- Detection threshold: 20 failed attempts per source IP per minute.
- Observed peak: 46 failed attempts per minute.
- Visible failure counts: 46, 46, 42, 38 and 34.

### Evidence Limitations

The screenshot does not display the total number of
qualifying detection intervals.

The investigation did not establish successful compromise.

## Evidence Handling

- Original evidence is retained separately from public copies.
- Workspace names and source IP addresses are redacted.
- Public copies are not substitutes for original forensic evidence.
- Publication is subject to Cyber Range sharing permissions.
- No production healthcare data is included.

## Author

Nnanyereugo Kelvin Oranezu

HealthSphere Innovations | Cybersecurity Portfolio
