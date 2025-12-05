# Security Portfolio Project: DDoS Incident Response & Strategy (NIST CSF)

## Objective

The goal of this project was to analyze a recent **Distributed Denial of Service (DDoS) ICMP flood attack** using the **National Institute of Standards and Technology (NIST) Cybersecurity Framework (CSF)**. This analysis serves as an official incident report and a comprehensive plan to harden the company's network security posture against future attacks.

The objective was to gain practical experience in:
1. **Structuring an incident report** using an industry-standard framework (NIST CSF).
2. **Identifying the root cause** of a network-layer DDoS attack (ICMP flood).
3. **Translating reactive mitigation steps** into a proactive, multi-function security strategy (Identify, Protect, Detect, Respond, Recover).

## Scenario Overview

A multimedia company experienced a **two-hour network outage** due to a DDoS attack involving a flood of ICMP packets. The investigation found the root cause was an **unconfigured firewall** that failed to block external ICMP traffic.

|**Incident Detail**  |**Description**                                              |
|---------------------|-------------------------------------------------------------|
| Attack Type | DDoS (ICMP Flood) |
| Impact | Two hours of complete network service downtime. |
| Vulnerability | Unconfigured/overly permissive firewall rules. |
| Initial Mitigation | Blocked incoming ICMP, non-critical services taken offline. |

## Skills Demonstrated
- **Incident Management**: Applying a formal framework (NIST CSF) to a real-world security event.
- **Network Security**: Understanding and mitigating network-layer attacks (ICMP Flood, DDoS).
- **Firewall Hardening**: Implementing rate limiting, source IP verification, and "Deny by Default" policies.
- **Security Operations**: Establishing comprehensive detection and response plans.
- **Risk Reduction**: Translating analysis into actionable Protect and Recover procedures.

## Key Framework Application (NIST CSF)
The following actions were defined across the five core NIST CSF functions to improve security:

### 1. Identify
- **Root Cause Confirmed**: Malicious ICMP packet flood exploiting an unconfigured firewall.
- **Assets Affected**: All critical and non-critical services across the internal network.

### 2. Protect
- **Firewall Hardening**: Implemented a new firewall rule to enforce rate limiting on incoming ICMP packets.
- **Spoofing Prevention**: Added Source IP Address Verification on the firewall to drop spoofed IP packets commonly used in DDoS campaigns.
- **Principle of Least Privilege**: Disabled external network exposure for any unnecessary protocols (like external ICMP Pings).

### 3. Detect
- **Traffic Monitoring**: Deployed network monitoring software to establish a baseline of normal traffic and detect abnormal traffic patterns (high volume, unusual protocols).
- **Active Defense**: Implemented an IDS/IPS system to actively filter out ICMP traffic based on suspicious characteristics (e.g., abnormally large packets).

### 4. Respond
- **Containment**: Created a pre-approved, documented action plan for immediate blocking of malicious traffic and isolation of non-essential network segments.
- **Coordination**: Established a communication plan for contacting the upstream ISP or a cloud-based scrubbing service for high-volume attacks.
- **Analysis**: Defined a Post-Incident Review (PIR) process using firewall and IDS logs to gather intelligence for threat feed updates.

### 5. Recover
- **Prioritization**: Established a service hierarchy to ensure the rapid restoration of critical services before non-critical ones.
- **Validation**: Incorporated a mandatory post-incident health check to verify system integrity and firewall configurations for any unauthorized changes before declaring full recovery.
- **Continuous Improvement**: Mandated quarterly tabletop exercises focused on DDoS scenarios.

## Tools and Controls Recommended

|**Incident Detail**            |**Description**                                    |
|-------------------------------|---------------------------------------------------|
| Control Implemented (Protect) | Detection Tool (Detect) |
| Firewall Rate Limiting | Network Monitoring Software |
| Source IP Verification | Intrusion Detection/Prevention System (IDS/IPS) |
| "Deny by Default" Policy |  Centralized Log Analysis |

## Final Incident Report Analysis
- <a href="https://docs.google.com/document/d/14nZ32GTJvueHbXNI2Vve7gGJhAlU4U-p7IGijCOb2wE/edit?usp=sharing">Incident Report Analysis (NIST CSF)</a>

## Documents Used for Incident Report Analysis
- <a href="https://docs.google.com/document/d/1-gLMvICUilJ-6bSZB0lIxE97iKTbD6D0/edit?usp=sharing&ouid=103510502431602522712&rtpof=true&sd=true">Applying the NIST CSF</a>
- <a href="https://docs.google.com/document/d/1Xb9T1D_r9VPrmyHMo_vsiJu8MLL2MDfq/edit?usp=sharing&ouid=103510502431602522712&rtpof=true&sd=true">Example of a Cybersecurity Incident Report</a>
