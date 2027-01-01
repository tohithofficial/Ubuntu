# Security Tools and Safe Lab Rules

## Tools in the learning environment

| Tool | SOC / security use | Safe practice |
|---|---|---|
| Splunk Enterprise | Log search, correlation, dashboards | Ingest logs from systems you own/administer |
| Microsoft Sentinel | Cloud SIEM and incident investigation | Use an authorized workspace and approved data |
| Wazuh | Endpoint monitoring, rules, file integrity | Deploy agents only to authorized endpoints |
| Wireshark | Packet inspection | Capture only lab or approved traffic |
| Snort | Network intrusion detection | Use lab PCAPs or authorized network sensors |
| Nmap | Asset/service discovery | Scan only explicitly authorized lab targets |
| Nessus Essentials | Vulnerability assessment | Scan only assets within written scope |
| Kali Linux | Security testing distribution | Keep testing isolated and authorized |
| Burp Suite | Web application security testing | Test your own app or an explicitly authorized target |
| Hydra | Authentication testing | Use only controlled lab accounts and targets |
| VirtualBox | Isolated virtual lab environment | Use host-only/internal networks where possible |

## Rules before every lab

1. Identify the owner of each system and obtain explicit authorization.
2. Define target IPs, domains, ports, dates, and allowed testing methods.
3. Use isolated host-only or internal virtual networks for vulnerable targets.
4. Do not test public IPs, employer systems, college networks, or third-party services without written authorization.
5. Avoid destructive tests, denial-of-service, credential theft, persistence, or data extraction.
6. Use test accounts and synthetic data.
7. Keep credentials and API keys out of Git.
8. Sanitize screenshots, PCAPs, logs, and reports before publishing.
9. Stop immediately if testing affects a system outside scope.
10. Document what was actually done and what was not tested.

## Evidence handling

- Preserve original evidence when possible.
- Record collection time, timezone, source system, and analyst.
- Calculate a SHA-256 hash for exported evidence when appropriate.
- Store evidence in access-controlled locations.
- Redact personal information, tokens, usernames, internal domains, and IPs before public upload.
- Do not publish malware samples, confidential logs, or customer data.

## Useful official documentation

- Splunk Search Reference: https://docs.splunk.com/Documentation/Splunk/latest/SearchReference
- Microsoft Sentinel documentation: https://learn.microsoft.com/azure/sentinel/
- Wazuh documentation: https://documentation.wazuh.com/
- Wireshark User's Guide: https://www.wireshark.org/docs/wsug_html_chunked/
- Snort documentation: https://docs.snort.org/
- Nmap reference guide: https://nmap.org/book/man.html
- MITRE ATT&CK: https://attack.mitre.org/
- NIST Computer Security Incident Handling Guide (SP 800-61): https://csrc.nist.gov/pubs/sp/800/61/r2/final
