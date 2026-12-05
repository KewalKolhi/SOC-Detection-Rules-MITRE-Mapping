
# SOC Detection Rules

**Project:** SOC Log Analysis and Incident Detection Pipeline  
**Client:** Justice & Co. Law Associates  
**Analyst:** Kewal Kolhi  
**Task:** 2 – Detection Rules and MITRE Mapping

## DR-001: Repeated Login Failures

**Trigger Condition:** More than 5 failed login attempts (HTTP 401 or 403) from the same IP address within 1 minute.

**MITRE ATT&CK ID:** T1110.001 – Password Guessing

**Explanation:** Detects repeated unsuccessful login attempts from one IP address, which may indicate password guessing activity.

**Business Importance:** Helps protect confidential legal documents by identifying repeated attempts to access employee accounts.

## DR-002: Distributed Authentication Failures

**Trigger Condition:** 10 or more failed login attempts from at least 5 different source IP addresses within 10 minutes.

**MITRE ATT&CK ID:** T1110 – Brute Force

**Explanation:** Detects failed login activity coming from multiple source IP addresses within a short period. This may indicate distributed brute-force activity and requires further investigation.

**Business Importance:** Helps the law firm's security team identify suspicious login activity involving multiple sources that may threaten the document portal.

## DR-003: Repeated Failures Followed by HTTP 200 Response

## DR-003: Repeated Failures Followed by HTTP 200 Response

**Trigger Condition:** At least 5 failed login attempts from the same IP address, followed by an HTTP 200 response from that IP within the same 10-minute observation window.

**MITRE ATT&CK ID:** T1078 – Valid Accounts

**Explanation:** Identifies a login sequence where repeated failures are followed by an HTTP 200 response. This may indicate suspicious activity, but further investigation is required to determine whether authentication was successful.

**Business Importance:** Helps identify potentially suspicious access to the firm's document portal and supports investigation of possible unauthorized access.


## Limitations

- The available sample logs contain timestamps, IP addresses and HTTP status codes.
- Usernames are not recorded, so account-based detection cannot be performed.
- HTTP 200 does not independently confirm successful authentication.
- HTTP 401 and 403 responses are treated as failed attempts for this project's sample-log detection logic; however, HTTP 403 may also indicate an authorization restriction.
- These are proposed detection rules and their thresholds are not official MITRE ATT&CK thresholds.
- Alerts require investigation and do not automatically confirm an attack.
- Multiple source IP addresses alone do not confirm a distributed brute-force attack.
