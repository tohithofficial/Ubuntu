# SOC Analyst Learning & Practical Lab Repository

A structured, beginner-to-job-ready knowledge base for Security Operations Center (SOC) Analyst L1 preparation. The material emphasizes repeatable investigation workflows, evidence-based alert triage, SIEM searches, Windows/Linux/network telemetry, incident documentation, and authorized hands-on labs.

## Learning path

1. [Roadmap](ROADMAP.md) — staged learning plan and daily practice routine.
2. [SOC fundamentals](FUNDAMENTALS.md) — SOC workflow, networking, security concepts, and analyst responsibilities.
3. [Windows event log guide](WINDOWS-EVENT-LOGS.md) — key event IDs and investigation approach.
4. [Splunk SIEM and SPL](SPLUNK-SIEM.md) — searches, field extraction concepts, triage queries, and dashboards.
5. [Incident response playbooks](INCIDENT-PLAYBOOKS.md) — practical investigation workflows for common alerts.
6. [Network monitoring](NETWORK-TRIAGE.md) — DNS, HTTP/S, firewall, packet analysis, and Wireshark.
7. [Lab environment and projects](LABS-AND-PROJECTS.md) — AD + Splunk lab, VAPT lab, and evidence/report structure.
8. [Linux commands](LINUX-FOR-SOC.md) — command-line skills useful in security operations.
9. [Tools and safe practice](TOOLS-AND-SAFE-LABS.md) — authorized use of security tools.
10. [Interview preparation](INTERVIEW-PREP.md) — L1 questions, sample answers, and practical exercises.

## Background and project context

This repository documents learning and lab work using Splunk Enterprise, Windows Server/Active Directory, Windows client systems, Kali Linux, Nmap, Nessus Essentials, Wireshark, Snort, Burp Suite, Hydra, Wazuh, and Microsoft Sentinel. Use the project notes as a record of lab exercises, not as proof of production SOC employment or enterprise incident-handling experience.

### Known AD + Splunk lab

- Domain: `cyber.domain`
- Domain Controller: Windows Server 2019 evaluation, host `WIN-VBNMIBCTJID`, IP `10.0.0.132`
- Windows 10 client: `CLIENT01`, IP `10.0.0.117`
- Events practiced: 4624, 4625, 4672, 4768, 4769, and 4776
- Example investigation: failed network logons (Logon Type 3) from CLIENT01 to the domain controller.

Do not publish real passwords, tokens, personal data, public IPs, or unredacted screenshots containing sensitive information.

## How to use this repository

- Work through the roadmap in order.
- Run searches only against your own lab or systems you are explicitly authorized to monitor.
- Record the time range, host, user, source IP, event IDs, query, findings, and next action for each exercise.
- Mark an alert as confirmed malicious only when evidence supports that conclusion. Otherwise use labels such as benign, false positive, suspicious, or inconclusive.
- Update these notes with your own sanitized screenshots and observations.

## Learning disclaimer

This is a study and lab reference. Tool interfaces, data fields, and product features vary by version and configuration. Validate commands in your own environment and consult vendor documentation.
