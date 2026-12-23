# Security Log Investigation and Incident Reporting

## Project Overview

This project investigates synthetic authentication logs to identify suspicious login activity, develop detection rules, construct an incident timeline, and recommend defensive response actions.

The investigation was completed as a cybersecurity defensive analysis exercise.

## Objectives

- Normalize authentication event records.
- Detect possible brute-force activity.
- Detect possible password spraying.
- Identify unusual account access for further review.
- Build a chronological incident timeline.
- Separate observed evidence from analyst assumptions.
- Recommend proportionate defensive response actions.

## Tools Used

- Windows PowerShell
- CSV data analysis
- Git and GitHub
- Microsoft Edge PDF export

## Project Structure

```text
Security-Log-Investigation/
├── data/
│   ├── authentication-log-sample.csv
│   └── normalized-authentication-log.csv
├── investigation/
│   ├── detection-findings.csv
│   └── incident-timeline.csv
├── reports/
│   ├── incident-report.html
│   └── incident-report.pdf
├── evidence/
└── README.md


q

## Investigation Summary

The supplied dataset contained 12 authentication events.

| Metric | Result |
|---|---:|
| Total events | 12 |
| Failed password logins | 7 |
| Successful password logins | 2 |
| Account lock events | 1 |
| Rate-limit events | 1 |
| Refresh-token events | 1 |
| Detection findings | 3 |

## Detection Rules

### DET-01: Possible Brute Force
Three or more failed login attempts against one account from one source IP.

### DET-02: Possible Password Spraying
Failed login attempts from one source IP against three or more distinct accounts.

### DET-03: Unusual Access
A failed login followed by a successful login for the same account from a different source IP. This is a review signal, not proof of compromise.

## Key Findings

1. Possible brute-force activity involving account `stu-117` and source IP `198.51.100.27`.
2. Possible password-spraying activity involving four accounts and source IP `203.0.113.42`.
3. Unusual access requiring review involving account `stu-311` and source IP `192.0.2.99`.

An account-lock event and a rate-limit blocked event were also observed.

## Evidence and Limitations

The findings are based on recorded authentication events.

The dataset does not contain attempted passwords, verified user locations, or user confirmation of login legitimacy. Therefore, the investigation does not claim that an account was compromised.

All IP addresses and account identifiers belong to the supplied fictional dataset.

## Recommended Defensive Actions

- Review affected accounts and authentication activity.
- Verify unusual successful logins with account owners.
- Maintain account lockout and rate-limiting controls.
- Enable multi-factor authentication.
- Monitor repeated failures across multiple accounts.
- Preserve synchronized authentication logs.
- Investigate additional evidence before confirming an incident.

## Deliverables

- Original authentication dataset.
- Normalized authentication dataset.
- Automated detection findings.
- Chronological incident timeline.
- Incident report in HTML and PDF formats.

## Conclusion

This project demonstrates a structured approach to authentication log analysis, detection engineering, incident timeline development, and evidence-based security reporting.

The investigation identified suspicious patterns requiring further review but did not establish confirmed unauthorized access.
