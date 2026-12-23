# SOC Investigation 01 — SSH Authentication Analysis

## 1. Objective

Investigate repeated failed SSH authentication attempts followed by a successful login on the Linux endpoint.

## 2. Scope

| Property | Value |
| --- | --- |
| Monitored endpoint | Ubuntu Server 24.04.5 LTS |
| Wazuh Agent ID | 002 |
| Source IP | 192.168.56.1 |
| Target account | socadmin |
| Service | SSH |

All observed activity belongs to the controlled SOC laboratory.

## 3. Evidence and Timeline

The investigation identified three failed SSH authentication attempts:

- December 17, 2026: two failed attempts.
- December 18, 2026: one failed attempt.
- December 18, 2026: a subsequent successful authentication.

The failed attempts were processed by Wazuh rule `5760` (level 5).

The successful authentication was processed by Wazuh rule `5715` (level 3).

The failed and successful events on December 18 originated from `192.168.56.1` and targeted the account `socadmin`. The successful login occurred approximately 64 seconds after the failed attempt.

## 4. Analysis

The event sequence demonstrates repeated authentication failures followed by successful access using the same account and source IP.

The source address corresponds to the Windows host used to administer the laboratory.

The observed activity is consistent with the controlled authentication tests performed during the project. There is no evidence from these events alone of unauthorized access.

## 5. MITRE ATT&CK Mapping

- **T1110.001 — Password Guessing:** relevant to repeated authentication failures.
- **T1078 — Valid Accounts:** relevant to the subsequent successful authentication.
- **T1021.004 — SSH:** identifies the remote access service involved.

These mappings describe the observed techniques and do not establish malicious intent.

## 6. Recommendations

- Prefer SSH public-key authentication.
- Disable password-based SSH authentication where operationally appropriate.
- Restrict SSH access to authorized management addresses.
- Monitor repeated authentication failures and subsequent successful logins.
- Investigate authentication attempts originating from unknown addresses.

## 7. Conclusion

Wazuh successfully detected and correlated failed and successful SSH authentication events on the Linux endpoint.

The investigation confirmed the expected monitoring capability within the controlled laboratory environment.
