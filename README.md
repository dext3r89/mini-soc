# Raspberry Pi Mini SOC

## Overview
This project implements a Raspberry Pi–based Mini Security Operations Center (SOC)
designed to monitor, detect, and respond to security events on a small network.

The system focuses on visibility-first security, using lightweight, open-source tools.

## Objectives
- Secure and harden a Linux host
- Monitor DNS and network traffic
- Detect suspicious activity
- Visualize security events
- Simulate attacks to validate detections

## Architecture
![Architecture Diagram](diagrams/mini-soc-architecture.png)

## Phases
- Phase 1: Base System & Hardening
- Phase 2: DNS Monitoring (Pi-hole)
- Phase 3: Intrusion Detection (Suricata)
- Phase 4: Network Analysis (Zeek)
- Phase 5: Log Visualization
- Phase 6: Attack Simulation & Validation

## Technologies Used
- Raspberry Pi OS Lite (64-bit)
- Linux, Bash
- Pi-hole
- Suricata
- Zeek
- Fail2Ban
- Grafana

## Key Security Principles Applied
- Least Privilege
- Defense in Depth
- Attack Surface Reduction
- Visibility Before Response

## Limitations
- Single-node deployment
- Home network scale
- Limited hardware resources

## Future Improvements
- Dockerized services
- ELK stack integration
- Alerting via Telegram
- VLAN isolation

## Author
Kabelo Monnakgotla
