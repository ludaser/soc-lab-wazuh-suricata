# Wazuh Server Deployment

## 1. Overview

The SOC server hosts the Wazuh All-in-One deployment, including:

- Wazuh Manager: event collection, analysis and alert generation.
- Wazuh Indexer: security event storage and indexing.
- Wazuh Dashboard: centralized monitoring and investigation interface.

## 2. Environment

| Property | Value |
| --- | --- |
| Operating system | Ubuntu Server 24.04.5 LTS |
| Wazuh version | 4.14.11 |
| Deployment type | All-in-One |
| Virtualization | Oracle VirtualBox |
| Host-Only IP | 192.168.56.10 |
| Agent communication | TCP/1514 |

## 3. Deployment Status

The Wazuh All-in-One deployment was completed successfully.

The Manager, Indexer and Dashboard components are installed on the same Ubuntu Server virtual machine.

## 4. Validation

The deployment was validated by checking:

- Wazuh Manager service status.
- Agent registration and connectivity.
- Dashboard accessibility through the Host-Only network.
- Reception and processing of endpoint security events.

## 5. Security Considerations

- The Dashboard is accessed through the private laboratory network.
- Agent communication uses the configured TCP/1514 connection.
- Administrative credentials must not be stored in this repository.
- Services must not be exposed directly to the public Internet.

## 6. Evidence

Screenshots documenting service status, agent connectivity and Dashboard operation are maintained in the project's `evidence/` directory.
