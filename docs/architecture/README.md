# SOC Lab Architecture

## Overview

The laboratory uses VirtualBox isolated networking to connect
the Wazuh SIEM server, a Linux endpoint and the Windows host.

## Components

- Wazuh Manager, Indexer and Dashboard: Ubuntu Server.
- Linux endpoint: Ubuntu Server with Wazuh Agent, auditd and Suricata.
- Windows host: Windows 10 with Wazuh Agent.

## Telemetry flow

- Linux auditd events are collected by the Linux Wazuh Agent.
- Suricata EVE JSON events are collected by the Linux Wazuh Agent.
- Windows Security and PowerShell events are collected by the Windows Agent.
- Both agents forward events to Wazuh Manager over TCP/1514.

## Network

The Host-Only network uses 192.168.56.0/24.
VirtualBox NAT interfaces provide separate network connectivity.

## Architecture diagram

![SOC Lab Architecture](soc-lab-architecture.png)
