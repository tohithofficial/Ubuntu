# SOC Analyst L1 Roadmap

## Target outcome

Build the skills expected of an entry-level SOC analyst: understand an alert, validate the evidence, scope affected assets and accounts, determine severity, preserve useful evidence, escalate appropriately, and document the work clearly.

## Stage 1 — Core foundations

Study and explain:
- CIA triad: confidentiality, integrity, availability.
- Threat, vulnerability, exploit, risk, attack surface, indicator of compromise (IOC), and TTP.
- Authentication vs authorization; MFA; least privilege; account lockout.
- Malware, phishing, ransomware, brute force, password spraying, lateral movement, persistence, privilege escalation, and data exfiltration.
- TCP/IP, OSI model, IPv4, subnet, gateway, DNS, DHCP, ARP, NAT, VPN, proxy, firewall, ports, HTTP, HTTPS, TLS, SSH, RDP, SMB, LDAP, Kerberos, and email protocols.
- Windows basics, Linux filesystem and permissions, processes, services, users, and logs.

Practice explaining common ports: 22 SSH, 25 SMTP, 53 DNS, 80 HTTP, 110 POP3, 123 NTP, 143 IMAP, 389 LDAP, 443 HTTPS, 445 SMB, 514 Syslog, 587 mail submission, 636 LDAPS, 3389 RDP. A port number alone does not prove malicious activity.

## Stage 2 — Log analysis

Learn what each log source can and cannot tell you:
- Windows Security logs: logon success/failure, account management, privilege use, Kerberos, NTLM.
- Sysmon (when installed and configured): process creation, network connections, file creation, registry changes.
- Linux authentication and system logs.
- Firewall allow/deny events.
- DNS queries and resolver responses.
- Proxy, web server, VPN, email gateway, endpoint protection, and cloud identity logs.

For every event, identify timestamp/time zone, hostname, account, source/destination, action/result, process, event ID, and correlation identifier where available.

## Stage 3 — SIEM

Learn the pipeline: collection → parsing/normalization → indexing/storage → search/correlation → alerting → triage → case/ticket → reporting.

Practice:
- Splunk: search, fields, stats, chart, timechart, eval, where, sort, dedup, rex, lookup, transaction (understand its performance implications).
- Microsoft Sentinel: tables, KQL filters, summarize, project, extend, bin, joins, watchlists, analytics rules, incidents.
- Wazuh: agents, manager, alerts, rules, decoders, dashboards, and file integrity monitoring.

Understand false positives, alert thresholds, time windows, data-source health, and missing telemetry.

## Stage 4 — Triage and response

For each alert:
1. Validate that the alert is based on real telemetry.
2. Establish a precise time window and normalize time zones.
3. Identify affected user, host, IP, process, and asset criticality.
4. Pivot across authentication, endpoint, DNS, network, email, and identity logs.
5. Build a timeline and look for related activity before and after the alert.
6. Determine scope and likely impact.
7. Record confidence and evidence; avoid unsupported conclusions.
8. Follow the organization's playbook and escalation/containment authority.
9. Preserve evidence and document actions.
10. Close only with a defensible disposition.

An L1 analyst should not independently disable accounts, isolate endpoints, delete files, or block production traffic unless that action is explicitly authorized by the organization's process.

## Stage 5 — Hands-on practice

Recommended sequence:
- Analyze Windows Event ID 4625 failures and compare with 4624 successes.
- Correlate 4672 special privilege assignment with the related logon.
- Review Kerberos 4768/4769 and NTLM 4776 events.
- Build a Splunk dashboard for failed logons by user, host, source, and time.
- Investigate DNS lookups and suspicious outbound connections in a lab PCAP.
- Read Linux SSH authentication logs.
- Analyze a harmless test phishing email without opening links or attachments.
- Investigate a test process tree using endpoint logs.
- Write a ticket for each exercise.

## Suggested daily routine (4–5 hours)

- 45 min: fundamentals or one log source.
- 75 min: SIEM searches and query practice.
- 90 min: one practical scenario in the lab.
- 30 min: write an incident note and timeline.
- 30 min: interview questions and explain findings aloud.

## Progress checklist

- [ ] Explain TCP/IP, DNS, common ports, and authentication.
- [ ] Read Windows Security logs and identify key event IDs.
- [ ] Write basic Splunk SPL searches and aggregations.
- [ ] Explain the difference between alert, event, incident, and case.
- [ ] Investigate a failed-login sequence with evidence.
- [ ] Analyze DNS and network traffic with Wireshark.
- [ ] Explain a phishing triage workflow.
- [ ] Produce a clear incident ticket and escalation note.
- [ ] Explain what you did in your own lab without exaggerating production experience.
