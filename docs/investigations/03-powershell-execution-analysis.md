# SOC Investigation 03 — PowerShell Execution Analysis

## 1. Objective

Investigate PowerShell script execution, including the use of the `-EncodedCommand` parameter, using Windows Script Block Logging and Wazuh.

## 2. Scope

| Property | Value |
| --- | --- |
| Endpoint | Windows 10 Home 22H2 |
| Wazuh Agent ID | 001 |
| Event ID | 4104 |
| PowerShell channel | Microsoft-Windows-PowerShell/Operational |
| Custom Wazuh rule | 100103 |
| Alert level | 5 |

All commands were benign and executed intentionally within the laboratory.

## 3. Evidence and Analysis

Two controlled PowerShell tests generated relevant Event ID 4104 records.

### Test 1 — Script block logging

A benign PowerShell command generated the marker:

`SOC_PORTFOLIO_ESCENARIO4_POSTDECODER_20261222`

Wazuh received the event and generated an alert using custom rule `100103`, level 5.

### Test 2 — Encoded command

A second benign command was executed using the PowerShell parameter `-EncodedCommand`.

The marker was:

`SOC_PORTFOLIO_ESCENARIO4_ENCODED_20261222`

The Windows logs recorded both the invocation and the decoded script block content.

The corresponding events were identified as:

- EventRecordID `710365`.
- EventRecordID `710369`.

Both events were received from agent `001` and processed by custom rule `100103`, level 5.

## 4. Security Analysis

The investigation confirms that PowerShell Script Block Logging provides visibility into executed script content.

Base64 encoding does not encrypt a command or make it inherently malicious. The use of `-EncodedCommand` should be interpreted together with the command content, execution context, account, process and surrounding activity.

The tests used harmless commands and do not demonstrate malicious execution.

## 5. MITRE ATT&CK Mapping

- **T1059.001 — Command and Scripting Interpreter: PowerShell.**

This mapping describes the execution technique, not malicious intent.

## 6. Recommendations

- Enable PowerShell Script Block Logging.
- Forward PowerShell operational events to the SIEM.
- Monitor unusual PowerShell execution patterns.
- Correlate script content with user, process and host context.
- Investigate encoded commands based on their decoded content and execution circumstances.

## 7. Conclusion

Wazuh successfully received and detected controlled PowerShell Script Block Logging events through custom rule `100103`.

The investigation demonstrates visibility into both ordinary script execution and a benign encoded-command test.
