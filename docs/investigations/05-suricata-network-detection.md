# SOC Investigation 05 — Suricata Network Detection

## 1. Objective

Investigate network activity detected by Suricata and forwarded to Wazuh for centralized security monitoring.

## 2. Scope

| Property | Value |
| --- | --- |
| Monitored endpoint | Ubuntu Server 24.04.5 LTS |
| Wazuh Agent ID | 002 |
| Network interface | `enp0s8` |
| Host-Only network | `192.168.56.0/24` |
| Suricata version | 7.0.3 |
| Wazuh Manager | `192.168.56.10` |

All tests were performed within the isolated laboratory network.

## 3. Test 1 — ICMP Detection

A controlled ICMP test was generated from the Linux endpoint towards the Wazuh server.

Suricata detected the traffic using the custom signature:

- Signature ID: `1000001`
- Signature: `PORTFOLIO LAB ICMP Echo Request Detectado`

Three alert records were generated in Suricata EVE JSON.

Wazuh received and processed these records using rule `86601`, level 3.

The source and destination addresses were:

- Source: `192.168.56.102`
- Destination: `192.168.56.10`

## 4. Test 2 — TCP SYN Port Scan Detection

A controlled Nmap port-scan test was performed against the laboratory endpoint.

Suricata generated an alert using the custom signature:

`TCP SYN Port Scan Detectado`

The relevant event was forwarded to Wazuh and processed using rule `86601`, level 3.

The alert details included the source and destination addresses, TCP protocol, destination port `55000`, capture interface `enp0s8` and custom signature ID `1000002`.

## 5. Telemetry Integration

The integration follows this process:

1. Suricata monitors traffic visible on `enp0s8`.
2. Detected events are written to `/var/log/suricata/eve.json`.
3. The Wazuh Linux Agent collects the JSON events.
4. The agent forwards the telemetry to Wazuh Manager.
5. Wazuh analyzes the events and generates security alerts.
6. The events are available in Wazuh Dashboard for investigation.

## 6. Analysis

The tests demonstrate that Suricata can identify selected network patterns and that Wazuh can centralize the resulting alerts.

The ICMP test validates custom signature detection and event forwarding.

The TCP SYN scan test demonstrates visibility into controlled port-reconnaissance activity.

These alerts represent expected laboratory activity and do not indicate an external attack.

## 7. MITRE ATT&CK Mapping

- **T1046 — Network Service Discovery:** relevant to the controlled port-scanning activity.

The mapping describes the observed behavior and does not establish malicious intent.

## 8. Recommendations

- Monitor unusual network reconnaissance activity.
- Review source and destination addresses.
- Correlate network alerts with endpoint telemetry.
- Tune signatures to reduce false positives.
- Restrict network visibility and access to authorized laboratory systems.

## 9. Conclusion

Suricata successfully detected the controlled ICMP and TCP SYN test traffic.

Wazuh received and displayed the resulting alerts, demonstrating the integration of network intrusion detection with centralized SIEM monitoring.
