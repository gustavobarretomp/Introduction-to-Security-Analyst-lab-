# TryHackMe – Introduction to Security Analyst

**Learning Path:** SOC Level 1  
**Platform:** TryHackMe  
**Category:** Blue Team | Security Operations  
**Status:** Completed

## Objective

Understand the daily responsibilities of a Security Operations Center (SOC) Analyst through a simulated security incident investigation.

## Investigation Workflow

### 1. SOC Dashboard – Alert Monitoring

Inspected the SOC dashboard and identified critical security alerts, including unauthorized SSH login attempts and a successful SSH authentication from a suspicious IP address.

### 2. IP Hunter – Threat Intelligence

Investigated the suspicious IP address using the IP reputation tool.

The simulated intelligence database classified the address as malicious and associated it with port scanning, Command and Control (C2), and PlugX activity.

### 3. Team Chat – Incident Escalation

Communicated the findings to a Senior Security Analyst and escalated the incident after identifying a successful authentication from the malicious IP.

### 4. Firewall – Threat Containment

Performed the simulated firewall blocking procedure to prevent further connections from the malicious IP while the investigation continued.

## Skills Practiced

- SOC Monitoring
- Security Alert Triage
- Threat Intelligence
- IOC Investigation
- SSH Security Monitoring
- Incident Escalation
- Firewall Management
- Incident Response

## Key Takeaways

This exercise demonstrated the importance of identifying suspicious activity, validating threat intelligence, communicating security incidents, and applying containment measures.

## Evidence

Screenshots documenting each stage of the practical exercise are available in the `screenshots/` directory.

## Disclaimer

Educational laboratory performed in the TryHackMe simulated environment.
