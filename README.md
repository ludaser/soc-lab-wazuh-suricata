# SOC Lab — Wazuh + Suricata

![Status](https://img.shields.io/badge/Status-Functional%20Lab-blue)
![Platform](https://img.shields.io/badge/Platform-Ubuntu%20%7C%20Windows-lightgrey)
![Focus](https://img.shields.io/badge/Focus-Blue%20Team%20%7C%20SOC-blue)
![License](https://img.shields.io/badge/License-MIT-green)

[Español](#español) | [English](#english)

---

## Español

## 1. Descripción del proyecto

Este proyecto implementa un laboratorio doméstico de ciberseguridad orientado a operaciones Blue Team y funciones de un Security Operations Center (SOC).

El entorno utiliza **Wazuh** como plataforma de monitorización y gestión de eventos de seguridad, junto con **Suricata** como sistema de detección de intrusiones de red (IDS).

El objetivo es practicar la recopilación de eventos, detección de actividad sospechosa, análisis de alertas, monitorización de integridad, evaluación de configuración de seguridad e investigación de incidentes en sistemas Windows y Linux.

Todo el laboratorio se desarrolla en un entorno controlado y aislado mediante máquinas virtuales.

## 2. Arquitectura y tecnologías

| Componente | Función |
| --- | --- |
| Wazuh Manager | Recepción, análisis y correlación de eventos |
| Wazuh Dashboard | Visualización y análisis de alertas |
| Wazuh Agent | Recopilación de eventos en los endpoints |
| Suricata | Detección de actividad de red |
| Ubuntu Server | Servidor central del laboratorio |
| Ubuntu Endpoint | Sistema Linux monitorizado |
| Windows 10 | Sistema Windows monitorizado |
| VirtualBox | Virtualización del laboratorio |

### Arquitectura

Consulta el diagrama de arquitectura:

[Ver diagrama del laboratorio](docs/architecture/soc-lab-architecture.jpg)

La infraestructura utiliza una red Host-Only para mantener las comunicaciones del laboratorio aisladas de otras redes. Las interfaces NAT se utilizan para la conectividad externa necesaria durante la instalación y actualización.

## 3. Funcionalidades implementadas

- Despliegue de Wazuh Manager y Dashboard.
- Instalación y enrolamiento de agentes Windows y Linux.
- Recopilación de eventos de seguridad.
- Integración de Suricata con Wazuh mediante registros EVE JSON.
- Detección de actividad de red mediante reglas personalizadas.
- Monitorización de integridad de archivos (FIM).
- Monitorización de autenticaciones SSH y Windows.
- Análisis de ejecución de PowerShell.
- Monitorización de creación de usuarios y cambios de privilegios.
- Evaluación de seguridad mediante Security Configuration Assessment (SCA).
- Aplicación y validación de medidas de hardening en Linux.

## 4. Investigaciones SOC

Se han documentado las siguientes investigaciones realizadas en el laboratorio:

| ID | Investigación | Documentación |
| --- | --- | --- |
| 01 | Análisis de autenticaciones SSH | [Ver investigación](docs/investigations/01-ssh-authentication-analysis.md) |
| 02 | Cambios de cuentas y privilegios en Windows | [Ver investigación](docs/investigations/02-windows-account-privilege-changes.md) |
| 03 | Ejecución de PowerShell | [Ver investigación](docs/investigations/03-powershell-execution-analysis.md) |
| 04 | Monitorización de integridad en Linux | [Ver investigación](docs/investigations/04-linux-file-integrity-monitoring.md) |
| 05 | Detección de red con Suricata | [Ver investigación](docs/investigations/05-suricata-network-detection.md) |
| 06 | Gestión de vulnerabilidades en Windows | [Ver investigación](docs/investigations/06-windows-vulnerability-management.md) |

Cada investigación incluye, según corresponda:

- Objetivo y alcance.
- Procedimiento de validación.
- Evidencias técnicas.
- Análisis de eventos y alertas.
- Identificadores de reglas.
- Relación con MITRE ATT&CK cuando está justificada.
- Conclusiones y recomendaciones defensivas.

## 5. Hardening y evaluación de seguridad

Se han aplicado medidas de hardening en Ubuntu, incluyendo:

- Endurecimiento de SSH.
- Restricción del acceso remoto mediante autenticación por clave pública.
- Deshabilitación del acceso SSH directo de root.
- Configuración de firewall.
- Actualizaciones automáticas.
- Revisión de permisos y opciones de montaje.
- Evaluación de controles CIS mediante Wazuh SCA.

### Resultados SCA

La evaluación documentada pasó de un cumplimiento inicial del **43 %** a un resultado final del **46 %**.

Esto representa una mejora de 3 puntos porcentuales. Los controles que continúan fallando se documentan como trabajo pendiente, sin afirmar que el sistema cumple completamente el benchmark.

Más información:

- [Evaluación SCA](docs/hardening/sca-assessment.md)
- [Medidas de hardening](docs/hardening/hardening-measures.md)

## 6. Documentación técnica

La documentación completa se encuentra organizada por áreas:

- [Arquitectura](docs/architecture/README.md)
- [Instalación](docs/installation/README.md)
- [Instalación del servidor Wazuh](docs/installation/wazuh-server.md)
- [Agente Linux](docs/installation/linux-agent.md)
- [Agente Windows](docs/installation/windows-agent.md)
- [Hardening](docs/hardening/README.md)
- [Investigaciones SOC](docs/investigations/README.md)
- [Informe final](docs/reports/final-project-report.md)

Las evidencias gráficas están organizadas en el directorio `evidence/`, siguiendo las fases del proyecto.

## 7. Reproducción del laboratorio

Para reproducir el entorno:

1. Preparar VirtualBox y las máquinas virtuales necesarias.
2. Instalar Ubuntu Server y desplegar Wazuh.
3. Instalar los agentes Wazuh en los endpoints.
4. Configurar la recopilación de eventos en Linux y Windows.
5. Instalar y configurar Suricata.
6. Integrar los registros EVE JSON con Wazuh.
7. Validar la recepción de eventos.
8. Ejecutar las pruebas controladas documentadas.
9. Revisar las alertas y registrar las evidencias.

Los procedimientos detallados se encuentran en `docs/installation/`.

## 8. Limitaciones y consideraciones

Este proyecto es un laboratorio educativo y no representa una infraestructura SOC empresarial en producción.

Entre sus limitaciones se encuentran:

- La visibilidad de Suricata depende de la interfaz de red monitorizada.
- La cobertura de detección depende de las reglas y fuentes de eventos configuradas.
- La evaluación SCA mantiene controles pendientes.
- Active Response no está configurado ni validado en este proyecto.
- Las pruebas se realizan en un entorno controlado y no deben interpretarse como una auditoría de producción.

## 9. Objetivo profesional

El propósito del proyecto es desarrollar habilidades prácticas relacionadas con:

- Monitorización de seguridad.
- Análisis de alertas.
- Investigación de incidentes.
- Detección de amenazas.
- Análisis de registros.
- Hardening de sistemas.
- Documentación técnica.
- Uso de herramientas habituales en operaciones Blue Team y SOC.

---

## English

## 1. Project Overview

This project implements a home cybersecurity laboratory focused on Blue Team operations and Security Operations Center (SOC) practices.

The environment uses **Wazuh** as its security monitoring and event analysis platform, combined with **Suricata** as a network intrusion detection system (IDS).

The main goal is to practice event collection, suspicious activity detection, alert analysis, file integrity monitoring, security configuration assessment and incident investigation across Windows and Linux systems.

The laboratory is deployed in a controlled and isolated virtual environment.

## 2. Architecture and Technologies

| Component | Purpose |
| --- | --- |
| Wazuh Manager | Event collection, analysis and correlation |
| Wazuh Dashboard | Alert visualization and analysis |
| Wazuh Agent | Endpoint event collection |
| Suricata | Network threat detection |
| Ubuntu Server | Central laboratory server |
| Ubuntu Endpoint | Monitored Linux system |
| Windows 10 | Monitored Windows system |
| VirtualBox | Virtualization platform |

[View laboratory architecture](docs/architecture/soc-lab-architecture.jpg)

## 3. Implemented Capabilities

- Wazuh Manager and Dashboard deployment.
- Windows and Linux agent enrollment.
- Security event collection.
- Suricata integration through EVE JSON logs.
- Network activity detection using custom rules.
- File Integrity Monitoring (FIM).
- SSH and Windows authentication monitoring.
- PowerShell execution monitoring.
- Windows account and privilege change monitoring.
- Security Configuration Assessment (SCA).
- Linux system hardening.

## 4. SOC Investigations

The laboratory includes six documented technical investigations:

1. [SSH Authentication Analysis](docs/investigations/01-ssh-authentication-analysis.md)
2. [Windows Account and Privilege Changes](docs/investigations/02-windows-account-privilege-changes.md)
3. [PowerShell Execution Analysis](docs/investigations/03-powershell-execution-analysis.md)
4. [Linux File Integrity Monitoring](docs/investigations/04-linux-file-integrity-monitoring.md)
5. [Suricata Network Detection](docs/investigations/05-suricata-network-detection.md)
6. [Windows Vulnerability Management](docs/investigations/06-windows-vulnerability-management.md)

Each investigation includes technical evidence, analysis, findings and defensive recommendations where applicable.

## 5. Hardening and Security Assessment

Linux hardening measures include SSH configuration, firewall rules, automatic updates and filesystem mount restrictions.

Wazuh SCA results improved from an initial compliance score of **43%** to a final score of **46%**.

Remaining failed controls and technical limitations are documented.

- [SCA Assessment](docs/hardening/sca-assessment.md)
- [Hardening Measures](docs/hardening/hardening-measures.md)

## 6. Technical Documentation

- [Architecture](docs/architecture/README.md)
- [Installation](docs/installation/README.md)
- [Wazuh Server Installation](docs/installation/wazuh-server.md)
- [Linux Agent](docs/installation/linux-agent.md)
- [Windows Agent](docs/installation/windows-agent.md)
- [Hardening](docs/hardening/README.md)
- [SOC Investigations](docs/investigations/README.md)
- [Final Project Report](docs/reports/final-project-report.md)

## 7. Reproducing the Laboratory

1. Prepare VirtualBox and the required virtual machines.
2. Install Ubuntu Server and deploy Wazuh.
3. Install Wazuh agents on the endpoints.
4. Configure Windows and Linux event collection.
5. Install and configure Suricata.
6. Integrate EVE JSON logs with Wazuh.
7. Validate event ingestion.
8. Execute the documented controlled tests.
9. Review alerts and collect evidence.

Detailed procedures are available in `docs/installation/`.

## 8. Limitations

This is an educational laboratory, not a production SOC deployment.

Detection coverage depends on configured rules, event sources and monitored network interfaces. Some security controls remain pending, and Active Response has not been configured or validated.

All tests are performed in a controlled environment.

## 9. Professional Objective

This project demonstrates practical experience with security monitoring, alert analysis, incident investigation, threat detection, log analysis, system hardening and technical documentation.

---

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).
