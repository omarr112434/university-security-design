# University Security Design

A layered security architecture for a private university: what needs protecting, which threats matter most, and the controls, products and budget to deal with them.

**Omar Hany** | Cryptography and Network Security (25CSCN05I), The British University in Egypt | March 2026

> This is a coursework case study. It describes a generic private university and contains no information about any real organisation's systems.

![Defense in Depth: layered security model](defense-in-depth.png)

## What the report covers

- **Assets and users:** student records, learning platform, finance and HR systems, campus Wi-Fi, email, research data and physical infrastructure
- **Risk assessment:** six threats rated by likelihood and impact
- **Controls:** technical, administrative and physical, each tied to a specific risk
- **Data protection:** the CIA triad, encryption at rest and in transit, and 3-2-1 backups
- **Architecture mapping:** 13 security requirements, each matched to a control and a product that exists today
- **Budget:** about $19,000 to $50,000 to set up and $4,700 to $13,000 a year to run
- **Continuous improvement:** monitoring, yearly audits, patching, incident reviews and a Plan-Do-Check-Act cycle

## Risk assessment

| Threat | Likelihood | Impact |
|---|---|---|
| Phishing | High | High |
| Data breach | Medium | Very high |
| Malware and ransomware | Medium | High |
| Unauthorised access | Medium | High |
| Insider threats | Low | High |
| Physical theft | Low | Medium |

## Main controls

| Need | Control | Example products |
|---|---|---|
| See attacks across every system | SIEM | Splunk, IBM QRadar |
| Detect and respond on devices | EDR | CrowdStrike Falcon, Microsoft Defender for Endpoint |
| Detect and block intrusions | IDS/IPS | Snort, Suricata |
| Filter network traffic | Next-generation firewall | Palo Alto, Fortinet |
| Protect logins | Multi-factor authentication | Google Authenticator |
| Limit what users can reach | RBAC and least privilege | Active Directory |
| Find weaknesses first | Vulnerability scanning | Nessus, OpenVAS |
| Secure remote access | VPN | Cisco AnyConnect, OpenVPN |
| Protect data | AES-256 at rest, TLS 1.3 in transit | |
| Recover from disasters | 3-2-1 backups | |

## Frameworks

The design follows **Defense in Depth**, with ideas from **Zero Trust** and **ISO 27001**, and covers all five functions of the **NIST Cybersecurity Framework**:

| Function | Where it is in the report |
|---|---|
| Identify | Assets, users and risk assessment (sections 1 and 3) |
| Protect | Security controls (section 4) |
| Detect | IDS/IPS and continuous monitoring |
| Respond | Incident response plan |
| Recover | Backup strategy and disaster recovery |

## Files

| File | What it is |
|---|---|
| [`Security-Design-Report.pdf`](Security-Design-Report.pdf) | The full report (14 pages) |
| [`defense-in-depth.png`](defense-in-depth.png) | The layered security diagram |
