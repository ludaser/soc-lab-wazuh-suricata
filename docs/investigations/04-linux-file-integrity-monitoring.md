# SOC Investigation 04 — Linux File Integrity Monitoring

## 1. Objective

Investigate the creation and subsequent modification of a monitored file on the Linux endpoint using Wazuh File Integrity Monitoring (FIM).

## 2. Scope

| Property | Value |
| --- | --- |
| Endpoint | Ubuntu Server 24.04.5 LTS |
| Wazuh Agent ID | 002 |
| Monitored file | `/home/socadmin/portfolio-fim/archivo-prueba.txt` |
| Detection mode | Real-time FIM |

The file operations were performed intentionally as part of the laboratory scenario.

## 3. Evidence and Timeline

Wazuh recorded three relevant events:

| Date and time | Event | Wazuh rule | Level |
| --- | --- | --- | --- |
| 2026-12-22 17:45:05 | File added | 554 | 5 |
| 2026-12-22 17:51:32 | File modified | 550 | 7 |
| 2026-12-22 18:04:53 | File modified | 550 | 7 |

All events were detected in real-time mode by agent `002`.

## 4. SHA-256 Integrity Analysis

The initial file creation generated this SHA-256 hash:

`936ceb9464889089b47d92e0d0b980b3a56290e652230ee5cecb5c98dfd69b7a`

The first modification changed the hash to:

`f03a120acadf24adce0263489cf20d52150e0daccb31f54d821e21285b4e2d4b`

A second modification restored the original SHA-256 value.

This sequence confirms that the file content changed and was subsequently restored to its initial content.

## 5. Analysis

Wazuh generated an alert when the file was created and additional alerts when its integrity changed.

The fields `sha256_before` and `sha256_after` provide evidence of the content modification.

The test demonstrates that FIM can identify changes to monitored files and provide useful forensic context.

The activity was controlled and does not indicate malicious modification.

## 6. MITRE ATT&CK Mapping

- **T1565.001 — Stored Data Manipulation.**

This technique is relevant to the modification of stored data. The mapping describes the behavior tested and does not establish malicious intent.

## 7. Recommendations

- Monitor sensitive configuration and application files.
- Investigate unexpected integrity changes.
- Compare hashes when validating file modifications.
- Restrict write permissions on sensitive paths.
- Correlate FIM alerts with user and process activity.

## 8. Conclusion

Wazuh successfully detected file creation and subsequent modifications on the Linux endpoint.

The SHA-256 comparison confirmed the change and restoration of the test file, demonstrating the value of FIM for integrity monitoring and security investigations.
