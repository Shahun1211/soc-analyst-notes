# SOC Analyst Notes 🔍

Personal notes and references for SOC Analysis & Blue Team operations.

---

## 📋 Table of Contents
- [SIEM](#siem)
- [Log Analysis](#log-analysis)
- [Incident Response](#incident-response)
- [Network Traffic Analysis](#network-traffic-analysis)
- [Threat Intelligence](#threat-intelligence)

---

## SIEM
*Security Information and Event Management*

### What is SIEM?
- Collects and analyzes logs from multiple sources in real-time
- Helps SOC analysts detect, investigate, and respond to threats
- Examples: **Splunk**, **ELK Stack**, **Microsoft Sentinel**

### Key SIEM Concepts
| Concept | Description |
|---------|-------------|
| Log Ingestion | Collecting logs from endpoints, servers, firewalls |
| Correlation Rules | Rules that trigger alerts when suspicious patterns occur |
| Dashboards | Visual overview of security events |
| Alerts | Notifications when a rule is triggered |

---

## Log Analysis
*Understanding and investigating system/network logs*

### Common Log Types
| Log Type | Source | What to look for |
|----------|--------|-----------------|
| Windows Event Logs | Windows OS | Failed logins (4625), privilege escalation (4672) |
| Syslog | Linux/Network devices | Auth failures, sudo usage |
| Firewall Logs | Firewall/IDS | Blocked connections, port scans |
| Web Server Logs | Apache/Nginx/IIS | SQL injection attempts, directory traversal |

### Important Windows Event IDs
| Event ID | Description |
|----------|-------------|
| 4624 | Successful login |
| 4625 | Failed login |
| 4672 | Special privileges assigned |
| 4688 | New process created |
| 4698 | Scheduled task created |

---

## Incident Response
*Structured approach to handling security incidents*

### IR Phases (PICERL)
1. **Preparation** — Tools, playbooks, and training ready
2. **Identification** — Detect and confirm the incident
3. **Containment** — Stop the spread
4. **Eradication** — Remove the threat
5. **Recovery** — Restore systems to normal
6. **Lessons Learned** — Document and improve

### Common Incident Types
| Incident | Indicators |
|----------|-----------|
| Brute Force | Multiple failed logins (4625) in short time |
| Phishing | Suspicious email + user clicking link |
| Malware | Unusual process, outbound connections |
| Lateral Movement | Login from unexpected internal IPs |

---

## Network Traffic Analysis
*Analyzing packets and network behavior*

### Tools
| Tool | Use |
|------|-----|
| Wireshark | Packet capture and analysis |
| Zeek | Network traffic logging |
| Suricata | IDS/IPS & traffic analysis |
| tcpdump | CLI packet capture |

### Suspicious Traffic Patterns
- Port scanning (many ports hit in short time)
- Large data transfers to unknown external IPs
- Unusual protocols on standard ports
- DNS requests to suspicious domains

---

## Threat Intelligence
*Using IOCs to detect and prevent attacks*

### IOC Types
| IOC | Example |
|-----|---------|
| IP Address | Known malicious IPs |
| Domain | Phishing/C2 domains |
| File Hash | MD5/SHA256 of malware |
| URL | Malicious download links |

### Useful Threat Intel Platforms
| Platform | Use |
|----------|-----|
| VirusTotal | Check files, IPs, domains |
| AbuseIPDB | Check malicious IPs |
| Shodan | Search exposed devices |
| MISP | Share threat intelligence |

---

## 📚 Resources
- [TryHackMe SOC Level 1](https://tryhackme.com/path/outline/soclevel1)
- [MITRE ATT&CK Framework](https://attack.mitre.org)
- [Cyber Kill Chain](https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html)
