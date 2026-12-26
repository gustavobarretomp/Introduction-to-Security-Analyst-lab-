# TryHackMe – Introduction to Security Analyst

![SOC Level 1](https://img.shields.io/badge/TryHackMe-SOC%20Level%201-red)
![Category](https://img.shields.io/badge/Category-Blue%20Team-blue)
![Focus](https://img.shields.io/badge/Focus-SOC%20Operations-green)

## About This Lab

This repository documents my practical learning journey in cybersecurity through the TryHackMe SOC Level 1 learning path.

In this exercise, I explored the responsibilities of a Security Operations Center (SOC) Analyst and performed a simulated security incident investigation.

## Investigation Workflow

### 1. SOC Dashboard – Security Monitoring

Inspected the SOC dashboard and identified critical security alerts, including unauthorized SSH login attempts and a successful SSH authentication from a suspicious IP address.

![SOC Dashboard](Introduction-to-Security-Analyst/screenshots/01-soc-dashboard.png)

### 2. IP Hunter – Threat Intelligence

Investigated the suspicious IP address using the IP Hunter tool.

The simulated threat intelligence database classified the IP as malicious and associated it with:

- Port Scanning
- Command and Control (C2)
- PlugX

![IP Hunter](Introduction-to-Security-Analyst/screenshots/02-ip-hunter.png)

### 3. Team Chat – Incident Escalation

Communicated the findings to a Senior Security Analyst and escalated the incident after identifying a successful SSH authentication from the malicious IP.

![Team Chat](Introduction-to-Security-Analyst/screenshots/-03-team-chat.png)

### 4. Firewall – Threat Containment

Performed the simulated firewall blocking procedure to prevent further connections from the malicious IP while the investigation continued.

![Firewall](Introduction-to-Security-Analyst/screenshots/-04-firewall.png)

## Skills Practiced

- Security Monitoring
- Alert Triage
- Threat Intelligence
- IOC Investigation
- SSH Security Monitoring
- Incident Escalation
- Firewall Management
- Incident Response

## Key Takeaways

This practical exercise helped me understand the workflow of a SOC Analyst, from identifying suspicious activities to investigating threats, escalating incidents and applying containment measures.

## Platform

[TryHackMe – SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

---

**Author:** Gustavo Barreto Meneses Pacheco

*Educational project developed for cybersecurity learning and professional development.*
