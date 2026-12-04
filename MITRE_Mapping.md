# MITRE ATT&CK Detection Mapping

## Project: SOC Log Analysis and Incident Detection Pipeline

**Client:** Justice & Co. Law Associates  
**Analyst:** Kewal Kolhi  
**Task:** 2 – Detection Rules and MITRE Mapping

### DR-001: Repeated Login Failures

- **Detection Rule:** More than 5 failed login attempts (HTTP 401 or 403) from the same IP address within 1 minute.
- **MITRE ATT&CK ID:** T1110.001
- **Technique:** Password Guessing
- **Explanation:** Repeated failed login attempts from one IP address may indicate attempts to guess a user's password.
- **Business Impact:** Helps identify suspicious attempts to access employee accounts and protect confidential legal documents.

### DR-002: Distributed Authentication Failures

- **Detection Rule:** 10 or more failed login attempts from at least 5 different source IP addresses within 10 minutes.
- **MITRE ATT&CK ID:** T1110
- **Technique:** Brute Force
- **Explanation:** Detects failed login activity involving multiple source IP addresses within a short period. This may indicate distributed brute-force activity and requires investigation.
- **Business Impact:** Helps the law firm's security team identify suspicious login activity involving multiple sources.

### DR-003: Repeated Failures Followed by HTTP 200 Response

- **Detection Rule:** At least 5 failed login attempts from the same IP address followed by an HTTP 200 response within 10 minutes.
- **MITRE ATT&CK ID:** T1110.001
- **Technique:** Password Guessing (suspicious behavior context)
- **Explanation:** Repeated failed attempts followed by an HTTP 200 response may indicate suspicious login activity. Further investigation is required to determine whether authentication was successful.
- **Business Impact:** Helps identify potentially suspicious access to the firm's document portal.

## Important Log Limitations

- The available sample logs contain timestamps, source IP addresses, HTTP status codes, and response sizes.
- Usernames are not available, so account-based detection cannot be performed.
- HTTP 200 does not independently confirm successful authentication.
- HTTP 401 and 403 are treated as failed attempts for this project's detection logic; however, HTTP 403 may also indicate an authorization restriction.
- Detection thresholds are proposed for this project and are not official MITRE ATT&CK thresholds.
- Multiple source IP addresses alone do not confirm a distributed brute-force attack.
- Alerts should be investigated before confirming an incident.

## Detection Rule Testing Results


The three detection rules were evaluated against 500 synthetic log entries.

| Rule ID | Verified Test Result |
|---|---|
| DR-001 | 0 alerts triggered |
| DR-002 | Trigger condition met in multiple overlapping 10-minute windows |
| DR-003 | 13 matching HTTP 200 events from 7 unique source IPs |

### Testing Notes

- All 500 log entries were successfully parsed.
- DR-001 did not meet its configured threshold.
- DR-002 detected distributed failed-login activity meeting the configured conditions.
- DR-003 identified 13 matching HTTP 200 events involving 7 unique source IPs.
- HTTP 200 responses do not independently confirm successful authentication.
- Multiple overlapping detection windows should not be counted as separate incidents.
- All results are based on synthetic sample logs and require further investigation.