# Task 2: Detection Rules and MITRE ATT&CK Mapping

## Project Overview
This task focuses on developing basic detection rules for identifying suspicious login activity in the internal document portal of Justice & Co. Law Associates.

## Objectives
- Define three security detection rules.
- Map each rule to the MITRE ATT&CK framework.
- Explain the security risks in simple business language.
- Test the rules against synthetic access logs.

## Detection Rules

The project includes three detection rules:

1. **DR-001 – Repeated Failed Login Attempts:** Detects more than 5 failed login attempts from the same IP address within 1 minute.
2. **DR-002 – Distributed Authentication Failures:** Detects 10 or more failed login attempts from at least 5 different source IP addresses within 10 minutes.
3. **DR-003 – Failed Attempts Followed by HTTP 200:** Identifies at least 5 failed attempts from the same IP followed by an HTTP 200 response within 10 minutes. This requires further investigation.

## MITRE ATT&CK Mapping

| Rule | Technique ID | Technique |
|---|---|---|
| DR-001 | T1110.001 | Password Guessing |
| DR-002 | T1110 | Brute Force |
| DR-003 | T1110.001 | Password Guessing |

## Testing Results

The three detection rules were evaluated against 500 synthetic log entries.

| Rule ID | Verified Test Result |
|---|---|
| DR-001 | 0 alerts triggered |
| DR-002 | Trigger condition met in multiple overlapping 10-minute windows |
| DR-003 | 13 matching HTTP 200 events from 7 unique source IPs |

### Testing Notes
- All 500 log entries were successfully parsed.
- DR-001 did not meet its configured threshold.
- DR-002 detected activity meeting its configured conditions.
- DR-003 identified 13 matching HTTP 200 events involving 7 unique source IPs.
- Multiple overlapping detection windows should not be counted as separate incidents.
- HTTP 200 responses do not independently confirm successful authentication.
- All results are based on synthetic sample logs and require further investigation.

## Limitations
- The sample logs do not contain usernames.
- HTTP 200 does not independently confirm successful authentication.
- HTTP 403 may indicate an authorization restriction rather than an incorrect password.
- Detection thresholds are proposed for this project, not official MITRE thresholds.
- Multiple source IP addresses alone do not confirm distributed brute-force activity.
- Alerts require further investigation before an incident is confirmed.

## Tools Used
- Python 3
- Visual Studio Code
- Synthetic Apache-style access logs
- MITRE ATT&CK Framework
- GitHub

## Project Status
Task 2 detection rules, MITRE ATT&CK mapping, and testing documentation prepared.
