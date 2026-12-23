# Linux Endpoint Deployment

## 1. Overview

The Linux endpoint is integrated into the SOC laboratory as a monitored system using the Wazuh Agent.

It provides host-based security telemetry through auditd and network security monitoring through Suricata.

## 2. Environment

| Property | Value |
| --- | --- |
| Operating system | Ubuntu Server 24.04.5 LTS |
| Wazuh Agent | 4.14.12 |
| Suricata | 7.0.3 |
| Wazuh Agent ID | 002 |
| Host-Only IP | 192.168.56.102 |
| Wazuh Manager | 192.168.56.10 |
| Agent communication | TCP/1514 |

## 3. Installed Components

### Wazuh Agent

The agent collects local security events and forwards them to the central Wazuh Manager.

### Linux auditd

The audit subsystem provides system activity telemetry, including monitored file operations.

Custom Wazuh rules were configured and validated for selected auditd events.

### Suricata IDS/IPS

Suricata monitors network traffic through interface `enp0s8` and generates EVE JSON events.

The Wazuh Agent collects events from:

`/var/log/suricata/eve.json`

A custom ICMP detection rule and a TCP SYN port-scan detection rule were tested in the isolated laboratory.

## 4. Security Configuration

The endpoint received several hardening measures:

- SSH public-key authentication.
- Password-based SSH authentication disabled.
- Direct root SSH login disabled.
- UFW firewall enabled with restricted SSH access.
- Automatic security updates configured.
- PAM password quality policy enabled.
- File Integrity Monitoring enabled.
- Security Configuration Assessment enabled.
- Secure mount options applied to `/tmp`, `/var/tmp` and `/dev/shm`.

## 5. Integration and Validation

The deployment was validated through:

- Wazuh Agent connectivity.
- auditd event collection.
- Suricata EVE JSON ingestion.
- Detection of controlled ICMP and TCP SYN traffic.
- File Integrity Monitoring alerts.
- Security Configuration Assessment results.

## 6. Evidence

Screenshots and sanitized event records are maintained in the project's `evidence/` directory.
