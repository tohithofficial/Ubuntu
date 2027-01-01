# SOC L1 Incident Triage Playbooks

These are investigation guides for authorized monitoring environments. They are not instructions to attack systems. Follow your organization's incident response plan and escalation authority.

## Universal triage sequence

1. Read the detection name, logic, severity, timestamp, and source.
2. Confirm the alert is not duplicate, stale, or based on malformed telemetry.
3. Set a clear investigation window and timezone.
4. Identify host, user, source/destination, process, and asset owner.
5. Collect related events from identity, endpoint, DNS, firewall, proxy, email, and cloud logs.
6. Build a chronological timeline.
7. Compare behavior to known business activity and baseline.
8. Determine scope, impact, confidence, and evidence gaps.
9. Record disposition and escalate according to policy.
10. Preserve evidence and document every approved action.

## 1. Repeated failed logons / possible brute force

**Evidence:** Windows 4625, identity-provider failures, VPN failures.

**Investigate:** number of failures, time distribution, targeted accounts, source hosts/IPs, logon type, failure codes, successful logon afterward, other accounts targeted, MFA activity, and expected automation.

**Escalate when:** activity is sustained, targets multiple users, comes from an unusual source, is followed by a suspicious success, or affects a privileged account.

**Do not conclude:** a few failures automatically equal brute force.

## 2. Password spraying

Look for a low number of failures across many accounts from a common source or coordinated sources. Compare time patterns, identity logs, MFA events, and successful authentication. Distinguish from a misconfigured application or shared NAT egress.

## 3. Suspicious successful login

Review user, device, source location/network, time, MFA result, authentication method, impossible-travel signal, device compliance, and post-login actions. Geolocation and IP reputation are clues, not identity proof.

## 4. Account lockout

Review Event 4740 and nearby 4625 events. Identify the caller computer, source, services, scheduled tasks, mobile clients, and stale credentials. Escalate repeated unexplained lockouts.

## 5. Privileged account activity

Review 4672 and account/group changes such as 4720, 4722, 4724, 4732. Determine who initiated the action, which account was affected, whether there was an approved change, and what the account did afterward.

## 6. New account or group membership

Correlate account creation, enablement, password reset, group membership, sign-in, and privilege use. Validate against change tickets and identity lifecycle records.

## 7. Suspicious PowerShell activity

Use process creation telemetry (4688 or Sysmon Event 1 where configured), command-line logging, PowerShell operational logs, parent process, user, host, script path, and network connections. Encoded or obfuscated commands deserve review but are not automatically malicious. Preserve command lines and relevant script content under policy.

## 8. Suspicious process execution

Review process name/path, hash, signer, parent-child chain, user context, command line, prevalence, file creation, persistence indicators, and network activity. Check endpoint protection verdicts and approved software inventory.

## 9. Malware / endpoint detection

Validate the endpoint alert, detection name, file path/hash, process tree, user, host criticality, prevalence, and related network traffic. Follow endpoint containment policy; do not delete evidence or run untrusted samples.

## 10. Ransomware indicators

Look for endpoint detections, unusual file modifications/renames, ransom notes, suspicious process behavior, backup tampering alerts, and unusual network connections. Escalate immediately through the organization's major-incident path. Endpoint isolation or shutdown must follow authorized procedures.

## 11. Phishing email

Preserve the message and headers. Inspect sender display name vs actual address, reply-to, authentication results (SPF/DKIM/DMARC), URLs, attachment names/types, recipients, and delivery scope. Search for other recipients and determine whether a user clicked, submitted credentials, or executed an attachment. Do not open suspicious links or files on a normal workstation.

## 12. Suspicious DNS activity

Review queried domain, record type, query volume, NXDOMAIN rate, host, process/user if available, response, and subsequent connections. Consider software updates, CDNs, telemetry, and enterprise applications before classifying.

## 13. Unusual outbound traffic / possible exfiltration

Review source host/process, destination, protocol, bytes sent/received, timing, frequency, proxy/firewall decision, DNS context, and business justification. Compare to baseline and approved transfer tools. Do not infer data theft from high traffic volume alone.

## 14. Port scan alert

Validate source/destination, ports, time range, packet counts, firewall action, and whether the source is an approved scanner or monitoring system. Confirm authorization before investigating any active probing.

## 15. Suspicious RDP access

Review logon type 10, 4624/4625, VPN and MFA events, source device, account privilege, time, and subsequent process activity. Compare with approved remote support access.

## 16. SSH authentication anomalies

On Linux, review authentication logs, source addresses, usernames, accepted/rejected outcomes, and subsequent sudo/session activity. Distinguish internet background noise from access to an exposed or sensitive host.

## 17. Web server alert

Review request path, method, status, user agent, source, destination, application logs, WAF result, and nearby requests. Validate whether the application actually executed or returned the suspicious request.

## 18. Vulnerability alert

Validate asset identity, software/version, scanner evidence, exposure, exploitability context, compensating controls, and remediation owner. A scanner finding is not proof that exploitation occurred.

## 19. Security log cleared

Investigate Windows 1102 or equivalent log-management alerts. Identify actor, host, time, preceding privileged activity, log forwarding status, and whether this was approved maintenance. Treat unexplained log clearing as high priority.

## 20. Disabled security control / agent stopped

Review who changed the setting, process/user context, endpoint management records, agent health, policy changes, and nearby detections. Escalate unexpected tampering or telemetry loss.

## Incident note template

**Summary:** One or two sentences describing the alert and current finding.

**Timeline:** Timestamp (timezone) — source — event — interpretation.

**Evidence:** Event IDs, host, account, IP, process, hashes, query references.

**Scope:** Confirmed affected assets/accounts and what remains unknown.

**Assessment:** Benign / false positive / suspicious / confirmed incident / inconclusive; include confidence and rationale.

**Action:** Actions actually taken, by whom, and under what authorization.

**Next step:** Escalation team, containment request, or additional evidence needed.

Never invent findings, claim containment that was not performed, or state that a system is clean without sufficient evidence.
