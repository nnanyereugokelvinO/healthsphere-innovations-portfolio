# HS-SOC-001 — Incident Investigation Report

## Incident Information

| Field | Details |
|---|---|
| Incident reference | HS-SOC-001 |
| Analyst | Nnanyereugo Kelvin Oranezu |
| Report date | 21 December 2026 |
| Environment | Authorised Cyber Range training lab |
| Investigation platform | Microsoft Sentinel |
| Classification | Suspected automated credential attack |
| Severity | High — provisional scenario assessment |
| Status | Under investigation |
| Confirmed compromise | Not established |

## 1. Executive Summary

An investigation conducted using Microsoft Sentinel identified recurring authentication bursts consistent with a suspected automated credential attack.

Repeated authentication failures reached a peak of 46 attempts per minute. Although no compromise has been confirmed, the activity presents a potential security risk.

Containment through approved organisational procedures, preservation of relevant forensic evidence and continued monitoring are recommended.

## 2. Incident Classification and Severity

The activity was classified as a suspected automated credential attack based on repeated, high-frequency authentication failures and targeting of privileged accounts.

A provisional High severity rating was assigned within a hypothetical healthcare scenario, considering:

- Repeated authentication bursts.
- Targeting of privileged accounts.
- Potential unauthorised access to sensitive information.
- Potential disruption of critical healthcare services.

The severity rating requires validation against an organisational incident severity matrix and verified asset criticality.

## 3. Technical Findings and Evidence

### Investigation Results

| Evidence | Finding |
|---|---|
| Telemetry source | Authentication event logs |
| Detection query lookback | 120 days |
| Aggregation interval | One minute |
| Detection threshold | At least 20 failures per source IP per minute |
| Observed peak | 46 failures per minute |
| Total qualifying intervals | 27 |
| Qualifying intervals examined | 13 |
| Source attribution | All 13 examined intervals shared one source IP |
| Successful authentication | Zero observed from the investigated source in an earlier 90-day search |
| Confirmed compromise | Not established |

### Detection Logic

The detection query was constructed using Kusto Query Language (KQL).

The investigation applied the following operations:

1. Filter authentication events within the investigation period.
2. Select failed authentication events.
3. Group events by source IP address and one-minute intervals.
4. Calculate the number of failed authentication attempts.
5. Apply a threshold of at least 20 failures per interval.
6. Sort results by failure count in descending order.

### Evidence Interpretation

The repeated authentication bursts suggest possible automated credential attack activity.

However, the evidence does not conclusively establish the attack technique, attacker identity or successful compromise.

The configured detection threshold of 20 failures per minute is distinct from the observed peak of 46 failures per minute.

## 4. Business Impact Assessment

The following assessment considers a hypothetical healthcare application affected by a successful credential attack.

### Confidentiality

Unauthorised access could expose sensitive patient information, resulting in potential regulatory consequences and loss of patient trust.

### Integrity

Unauthorised modification or deletion of clinical records could compromise data accuracy, potentially resulting in incorrect treatment and patient harm.

### Availability

Disruption of healthcare applications could delay treatment, interrupt clinical operations and affect business continuity.

### Actual Impact

No patient data disclosure, unauthorised record modification or service disruption was established during the investigation.

The healthcare impacts described above are hypothetical.

## 5. Containment and Security Recommendations

### Network Containment

- Validate the suspicious source and legitimate business dependencies.
- Block confirmed malicious traffic through authorised network security controls.
- Monitor the impact of containment on legitimate services.

### Identity and Access Protection

- Restrict unnecessary privileged remote authentication.
- Implement Multi-Factor Authentication where supported.
- Rotate potentially compromised credentials where justified.
- Apply appropriate authentication rate-limiting controls.

### Forensic Evidence Preservation

- Preserve relevant authentication and endpoint logs.
- Maintain evidence integrity and chain of custody.
- Collect volatile evidence where appropriate.
- Avoid unnecessary disruption of critical systems during evidence collection.

### Continuous Detection

- Develop and validate Microsoft Sentinel analytics rules using the tested detection logic.
- Tune thresholds to balance false positives and false negatives.
- Evaluate detection coverage against distributed and low-frequency credential attacks.
- Establish appropriate alert triage and escalation procedures.

These measures are recommendations. No production containment actions or analytics rule deployments were performed.

## 6. Conclusion and Lessons Learned

The investigation identified recurring authentication bursts consistent with a suspected automated credential attack.

No successful authentication was observed from the investigated source in the earlier 90-day search, and compromise remains unconfirmed.

The organisation should strengthen privileged account protection, validate authentication detection rules and improve incident response procedures.

### Lessons Learned

- Detection thresholds and observed peaks represent different measurements.
- Attack frequency alone does not determine incident severity.
- Absence of observed successful authentication does not prove absence of compromise.
- Detection and containment are distinct security functions.
- Technical evidence must be accurately documented.
- Healthcare security assessments must consider confidentiality, integrity, availability and patient safety.

## 7. Investigation Limitations

- Only 13 of the 27 qualifying detection intervals were examined.
- Full attribution of all qualifying intervals remains outstanding.
- The successful authentication search used an earlier 90-day lookback rather than the current 120-day detection window.
- The detection threshold has not been validated for production use.
- Healthcare asset criticality and business impacts are scenario assumptions.
- No production analytics rule was deployed.
- Specific source addresses, account names, internal infrastructure identifiers and raw telemetry have been withheld from this public report.

## 8. Professional Competencies Demonstrated

- Security Operations Centre investigations
- Intrusion Detection and Analysis
- Threat Understanding
- Protective Security
- Detection Engineering
- Incident Response
- Forensic Evidence Awareness
- Business Impact Assessment
- Professional Security Reporting

---

**Prepared by:** Nnanyereugo Kelvin Oranezu

**Project:** HealthSphere Innovations

**Purpose:** Cybersecurity professional development and portfolio evidence.
