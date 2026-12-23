
# SOC Lab — Wazuh + Suricata

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Ubuntu%20%7C%20Windows-blue)
![Security](https://img.shields.io/badge/Focus-Blue%20Team-blue)
![License](https://img.shields.io/badge/License-MIT-green)

## Español

### Descripción

Laboratorio práctico de ciberseguridad Blue Team orientado a la monitorización de endpoints, detección de amenazas, análisis de eventos e investigaciones de seguridad.

El proyecto integra Wazuh como plataforma SIEM y Suricata como sistema de detección de intrusiones de red (IDS), dentro de un entorno virtualizado y aislado.

### Tecnologías

- Wazuh Manager, Indexer y Dashboard.
- Wazuh Agent para Linux y Windows.
- Suricata IDS.
- Linux auditd.
- Windows Event Logging y PowerShell Script Block Logging.
- VirtualBox y Ubuntu Server 24.04 LTS.

### Casos prácticos

- Detección de intentos fallidos de autenticación SSH.
- Monitorización de autenticaciones Windows.
- Detección de creación de usuarios y cambios de privilegios.
- Análisis de actividad PowerShell.
- Monitorización de tareas programadas.
- File Integrity Monitoring (FIM).
- Detección de reconocimiento de puertos mediante Suricata.
- Evaluación de seguridad mediante CIS/SCA.
- Hardening del endpoint Linux.

### Objetivos de aprendizaje

- Centralizar y analizar eventos de seguridad.
- Investigar alertas y construir líneas temporales.
- Correlacionar telemetría de host y red.
- Crear y validar reglas de detección.
- Aplicar medidas de hardening y evaluar su eficacia.
- Documentar investigaciones y evidencias técnicas.

### Documentación

Consulta [`docs/`](docs/README.md) para acceder a la arquitectura, instalación, investigaciones, hardening e informes.

### Entorno y seguridad

Todas las pruebas se realizan en un laboratorio virtualizado y aislado, utilizando actividad controlada y herramientas gratuitas o de código abierto.

No se realizan pruebas contra sistemas de terceros.

---

## English

### Overview

Practical Blue Team cybersecurity lab focused on endpoint monitoring, threat detection, event analysis and security investigations.

The project integrates Wazuh as a SIEM platform and Suricata as a network intrusion detection system (IDS) in an isolated virtualized environment.

### Technologies

- Wazuh Manager, Indexer and Dashboard.
- Wazuh agents for Linux and Windows.
- Suricata IDS.
- Linux auditd.
- Windows Event Logging and PowerShell Script Block Logging.
- VirtualBox and Ubuntu Server 24.04 LTS.

### Practical scenarios

- SSH authentication failure detection.
- Windows authentication monitoring.
- Local account and privilege changes.
- PowerShell activity analysis.
- Scheduled task monitoring.
- File Integrity Monitoring (FIM).
- Network port-scan detection.
- CIS/SCA security assessment.
- Linux endpoint hardening.

### Security and scope

All tests are performed in an isolated virtual lab using controlled activity and free or open-source tools.

No testing is conducted against third-party systems.
