# Windows Endpoint Deployment

## 1. Overview

The Windows host is integrated into the SOC laboratory as a monitored endpoint using the Wazuh Agent.

Its purpose is to collect Windows security events and PowerShell telemetry and forward them to the central Wazuh Manager.

## 2. Environment

| Property | Value |
| --- | --- |
| Operating system | Windows 10 Home 22H2 |
| Architecture | 64-bit |
| Wazuh Agent ID | 001 |
| Agent name | WINDOWS10-HOST |
| Host-Only IP | 192.168.56.1 |
| Wazuh Manager | 192.168.56.10 |
| Communication | TCP/1514 |

## 3. Collected Telemetry

The endpoint provides security telemetry used in the laboratory investigations:

- Windows Security events.
- Successful and failed logon events.
- Local user and group management events.
- PowerShell Script Block Logging events (Event ID 4104).
- Task Scheduler operational events.

## 4. Integration and Validation

The agent was registered with the Wazuh Manager and its connection was verified.

Event ingestion was validated through the following laboratory scenarios:

- Failed and successful authentication.
- Local user creation and administrator group membership.
- PowerShell script execution.
- Scheduled task creation and removal.

## 5. Security Considerations

- The endpoint is monitored within the isolated laboratory network.
- Security events are forwarded to the Wazuh Manager.
- Test accounts and activities are limited to the laboratory.
- Sensitive information must be sanitized before publishing evidence.

## 6. Evidence

Relevant screenshots and sanitized event records are stored in the project's `evidence/` directory.
