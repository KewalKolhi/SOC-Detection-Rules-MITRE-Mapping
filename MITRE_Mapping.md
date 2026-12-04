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

### DR-002 Testing and Validation Results

#### Baseline Dataset Test

- Dataset: Original `access_logs.txt` containing 500 synthetic log entries.
- Result: 31 failed attempts from 10 unique IP addresses within a 10-minute window.
- Outcome: The DR-002 threshold was met in the baseline dataset.
- Assessment: This is a threshold match and does not independently confirm a real brute-force incident.

#### Injected Test Dataset

- Dataset: `attack_logs.txt` containing the original entries and additional synthetic test entries.
- Failed attempts: 10.
- Unique source IPs: 5.
- Time window: 90 seconds.
- Result: The detection condition was manually validated.
- Assessment: The injected test satisfies the DR-002 threshold.

#### Validation Limitation

The detection condition was manually verified using PowerShell. No automated Python detection alert was generated because a separate detection script has not yet been implemented.

### DR-003: Repeated Failures Followed by HTTP 200 Response

- **Detection Rule:** At least 5 failed login attempts from the same IP address followed by an HTTP 200 response within 10 minutes.
- **MITRE ATT&CK ID:** T1078
- **Technique:** Valid Accounts
- **Explanation:** Repeated failed attempts followed by an HTTP 200 response may indicate possible use of a valid account. However, HTTP 200 alone does not confirm successful authentication or valid account usage, so further investigation is required.
- **Business Impact:** Helps identify potentially suspicious access to the firm's document portal.

## DR-003 Testing and Validation Results

### Baseline Dataset Test

- Dataset: Original `access_logs.txt` containing 500 synthetic log entries.
- Result: 13 matching HTTP 200 events from 7 unique source IPs.
- Condition: At least 5 failed attempts from the same IP followed by HTTP 200 within 10 minutes.
- Assessment: The baseline dataset contains multiple threshold matches. These do not independently confirm successful unauthorized access.

### Injected Test Dataset

- Dataset: Separate `dr003_test_logs.txt` containing 6 synthetic log entries.
- Test IP: `198.51.100.77`
- Failed attempts: 5 (HTTP 401 and 403).
- HTTP 200 responses: 1.
- Time window: 49 seconds.
- Result: MATCH.
- Assessment: The injected test satisfies the DR-003 detection condition.

### Validation Limitation

The detection condition was manually verified using PowerShell. No automated Python detection alert was generated because a separate detection script has not yet been implemented. HTTP 200 is treated only as a possible success indicator.

## Important Log Limitations

- The available sample logs contain timestamps, source IP addresses, HTTP status codes, and response sizes.
- Usernames are not available, so account-based detection cannot be performed.
- HTTP 200 does not independently confirm successful authentication.
- HTTP 401 and 403 are treated as failed attempts for this project's detection logic; however, HTTP 403 may also indicate an authorization restriction.
- Detection thresholds are proposed for this project and are not official MITRE ATT&CK thresholds.
- Multiple source IP addresses alone do not confirm a distributed brute-force attack.
- Alerts should be investigated before confirming an incident.

## DR-001 Testing and Validation Results

### Baseline Dataset Test

- Dataset: 500 original synthetic access log entries.
- Result: 0 alerts.
- Reason: No source IP generated more than 5 failed login attempts within a 1-minute window.
- Assessment: Expected result because the baseline dataset did not contain the required login-failure burst.

### Injected Test Dataset

- Dataset: Separate `attack_logs.txt` containing 500 original entries plus 6 additional synthetic test entries.
- Test IP: `198.51.100.99`
- Failed attempts: 6 (HTTP 401 and 403).
- Time window: 50 seconds.
- Result: The detection condition was manually validated.
- Assessment: True positive test scenario. The six entries satisfy the DR-001 threshold.

### Validation Limitation

The detection condition was manually verified using PowerShell. No automated Python detection alert was generated because a separate detection script has not yet been implemented. This validates the rule logic against the test data, not an automated detection pipeline.
