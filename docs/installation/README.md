# Installation and Deployment

## 1. Overview

This section documents the deployment and configuration of the SOC laboratory using free and open-source security tools.

The environment is deployed in Oracle VirtualBox using an isolated Host-Only network, with NAT interfaces for separate network connectivity.

## 2. Lab Components

| Component | Operating system | Role |
| --- | --- | --- |
| SOC Server | Ubuntu Server 24.04.5 LTS | Wazuh Manager, Indexer and Dashboard |
| Linux Endpoint | Ubuntu Server 24.04.5 LTS | Wazuh Agent, Suricata and auditd |
| Windows Endpoint | Windows 10 Home 22H2 | Wazuh Agent and Windows event collection |

## 3. Software Versions

- Wazuh Server: 4.14.11
- Wazuh Linux Agent: 4.14.12
- Suricata: 7.0.3
- Linux auditd: enabled on the Linux endpoint
- VirtualBox: 7.2.22

## 4. Network Configuration

The laboratory uses the following Host-Only network:

- Network: `192.168.56.0/24`
- SOC Server: `192.168.56.10`
- Linux Endpoint: `192.168.56.102`
- Windows Host: `192.168.56.1`

Wazuh agents communicate with the Manager using TCP port `1514`.

VirtualBox NAT interfaces provide separate network connectivity.

## 5. Deployment and Integration

The following components have been deployed and integrated:

- Wazuh All-in-One server.
- Windows and Linux Wazuh agents.
- Linux auditd event collection.
- Suricata IDS/IPS with EVE JSON integration into Wazuh.
- Windows Security and PowerShell event collection.
- File Integrity Monitoring (FIM).
- Security Configuration Assessment (SCA).

## 6. Validation

The deployment was validated through:

- Wazuh agent connectivity and status checks.
- Verification of Wazuh Manager services.
- Suricata service and event generation checks.
- Linux auditd event collection.
- Windows event ingestion.
- Successful detection and visualization of security alerts.

## 7. Security Considerations

- The laboratory uses an isolated Host-Only network.
- No Wazuh services are intentionally exposed to the public Internet.
- SSH access to the Linux endpoint uses public-key authentication.
- Linux firewall rules restrict incoming SSH access to the laboratory host.
- Credentials, private keys and sensitive configuration data must never be committed to this repository.

## 8. Reproducibility

The configuration and validation procedures are documented as part of this portfolio. Screenshots and sanitized evidence are maintained separately in the `evidence/` directory.
