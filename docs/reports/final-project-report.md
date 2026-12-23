# SOC Lab — Final Project Report

## 1. Executive Summary

This project implements a practical Blue Team SOC laboratory using Wazuh and Suricata in an isolated virtualized environment.

The laboratory provides centralized security monitoring, endpoint telemetry collection, network intrusion detection, file integrity monitoring, security investigations and Linux hardening.

The project was developed using free and open-source security tools.

## 2. Lab Architecture

The environment consists of:

- Ubuntu Server hosting Wazuh Manager, Indexer and Dashboard.
- Ubuntu Linux endpoint with Wazuh Agent, auditd and Suricata.
- Windows 10 host with Wazuh Agent.
- VirtualBox Host-Only networking and NAT connectivity.

The Linux and Windows agents forward security telemetry to the central Wazuh Manager.

Suricata events are collected from EVE JSON by the Linux Wazuh Agent.

See [Architecture Documentation](../architecture/README.md).

## 3. Detection and Investigation Results

Five security investigation scenarios were documented:

| Investigation | Main capability | Result |
| --- | --- | --- |
| SSH authentication | Linux authentication monitoring | Failed and successful logins detected |
| Windows account changes | Identity and privilege monitoring | Account creation and administrator-group change detected |
| PowerShell | Script Block Logging | Event 4104 detected and analyzed |
| File Integrity Monitoring | File change detection | Creation and modifications detected with SHA-256 evidence |
| Network detection | Suricata IDS integration | Controlled ICMP and TCP SYN scan alerts received by Wazuh |

The individual investigations contain the corresponding evidence, timestamps, rule identifiers and analysis.

## 4. Linux Hardening Results

The Linux endpoint received several security improvements:

- SSH public-key authentication.
- Password authentication disabled.
- Direct root SSH login disabled.
- PAM password quality policy.
- UFW firewall restrictions.
- Automatic security updates.
- Secure temporary filesystem mounts.
- Filesystem kernel module restrictions.

The Wazuh Agent and Suricata services remained operational after the hardening changes.

## 5. CIS / SCA Assessment

The endpoint was assessed using the CIS Ubuntu Linux 24.04 LTS Benchmark v1.0.0.

| Metric | Initial | Final |
| --- | ---: | ---: |
| Passed | 115 | 124 |
| Failed | 147 | 144 |
| Not applicable | 17 | 11 |
| Compliance | 43% | 46% |

The final score improved by three percentage points.

Controls related to `/tmp`, `/var/tmp` and `/dev/shm` were verified as passed.

Some findings remain unresolved, including the kernel-specific limitations associated with control 35509. These exceptions are documented in the SCA assessment.

## 6. Detection Engineering

The laboratory includes custom Wazuh rules for selected Windows and Linux events, as well as custom Suricata signatures.

Rules were validated using Wazuh Logtest where supported, and real event ingestion was verified through the Wazuh Dashboard.

Not every Windows event decoder could be reproduced using synthetic JSON in Logtest. For those cases, actual event ingestion and alert generation were used as validation evidence.

## 7. Technical Limitations

- Suricata only observes traffic visible on its configured capture interface.
- The laboratory does not represent a production-scale SOC deployment.
- Automated SCA checks can produce findings influenced by kernel and policy compatibility.
- Active Response was not configured or tested as an automated blocking workflow.
- Detection coverage is limited to the scenarios and telemetry sources implemented.

## 8. Security and Scope

All tests were performed within the controlled virtual laboratory.

No third-party systems were targeted, and no real malware was used.

Sensitive credentials, private keys and unredacted logs must not be included in the public repository.

## 9. Final Conclusion

The project demonstrates the deployment and operation of a small SOC monitoring environment, including endpoint and network telemetry, security alert analysis, custom detection rules, incident investigations and Linux hardening.

The results are supported by collected events, validated alerts and documented configuration checks.

The laboratory provides a reproducible foundation for further development of Blue Team and SOC analyst skills.

## 10. Further Improvements

Potential future improvements include:

- Additional detection rules and event correlation.
- More Windows Sysmon telemetry.
- Controlled Active Response testing in a disposable environment.
- Expanded detection coverage and false-positive analysis.
- Improved automated documentation and validation.
