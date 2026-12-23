
# SOC Lab Architecture

## 1. Overview

The SOC laboratory is deployed in an isolated VirtualBox environment. It combines centralized security monitoring with endpoint telemetry and network intrusion detection.

## 2. Lab topology

```mermaid
flowchart TB
    subgraph NETWORK["VirtualBox Host-Only Network — 192.168.56.0/24"]
        WIN["Windows 10 Host<br/>192.168.56.1<br/>Wazuh Agent 001"]
        LINUX["Ubuntu Linux Endpoint<br/>192.168.56.102<br/>Wazuh Agent 002"]
        SERVER["Ubuntu SOC Server<br/>192.168.56.10<br/>Wazuh Manager<br/>Indexer and Dashboard"]
    end

    SURICATA["Suricata IDS<br/>enp0s8"]
    AUDIT["Linux auditd"]
    WINDOWS["Windows Event Logs<br/>Security and PowerShell"]

    WIN -->|"Security events"| SERVER
    LINUX -->|"Wazuh Agent — TCP 1514"| SERVER
    SURICATA -->|"EVE JSON logs"| LINUX
    AUDIT -->|"Audit logs"| LINUX
    WINDOWS -->|"Windows telemetry"| WIN
```

## 3. Main components

| Component | Role |
|---|---|
| Wazuh Manager | Central event analysis and alert generation |
| Wazuh Indexer | Security event storage and indexing |
| Wazuh Dashboard | Monitoring and investigation interface |
| Wazuh Agent | Endpoint telemetry collection |
| Suricata | Network intrusion detection |
| auditd | Linux security auditing |

## 4. Telemetry and alert flow

1. Windows and Linux endpoints generate security events.
2. Wazuh agents collect and forward endpoint telemetry.
3. Linux auditd provides additional system audit events.
4. Suricata monitors traffic visible on the Linux endpoint's host-only interface.
5. Suricata writes network events to `eve.json`.
6. The Wazuh Linux agent collects Suricata JSON events.
7. Wazuh Manager analyzes the received events and generates alerts.
8. Events are indexed and displayed in Wazuh Dashboard.

## 5. Network isolation

The laboratory uses a VirtualBox Host-Only network for communication between the SOC server, Linux endpoint and Windows host.

The Linux and SOC server virtual machines also have NAT interfaces for controlled outbound connectivity.

No SOC services are intentionally exposed to the public Internet.

## 6. Architecture scope

The architecture supports endpoint monitoring, network detection, security investigations, file integrity monitoring and Linux hardening.

All detection scenarios are executed within the controlled laboratory environment.
```

### 2. Guarda el cambio

Mensaje del commit:

`docs: document SOC lab architecture and telemetry flow`

No hagas una captura todavía. Primero quiero comprobar que el diagrama Mermaid se representa correctamente en GitHub.

**Cuando lo guardes, dime «ya» y revisamos el resultado.**
