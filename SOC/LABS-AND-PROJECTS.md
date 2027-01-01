# SOC Labs and Project Documentation

## Lab 1 — Active Directory Security Monitoring with Splunk

### Environment recorded

- Windows Server 2019 Standard Evaluation (1809)
- Domain Controller hostname: `WIN-VBNMIBCTJID`
- Domain: `cyber.domain`
- Domain Controller lab IP: `10.0.0.132`
- Windows 10 Pro client: `CLIENT01`
- Client lab IP: `10.0.0.117`
- Splunk Enterprise and Splunk Universal Forwarder
- Events observed/practiced: 4624, 4625, 4672, 4768, 4769, 4776

These are lab environment details. Do not assume they are still active; verify the VM configuration before running commands.

### Project objective

Collect Windows security telemetry centrally and use Splunk to identify authentication patterns, failed logons, privileged logons, and Kerberos/NTLM activity.

### Suggested build sequence

1. Configure the isolated virtual network and record VM addresses.
2. Confirm the Windows domain and client connectivity.
3. Enable appropriate Windows audit policies for logon and account activity.
4. Install and configure the Splunk Universal Forwarder on the Windows systems.
5. Configure collection of the Windows Security log using the supported input configuration.
6. Confirm events arrive in Splunk and identify the actual index, sourcetype, and field names.
7. Search for 4624 and 4625 events.
8. Investigate 4672 and authentication events 4768, 4769, and 4776.
9. Build dashboard panels and record screenshots with timestamps.
10. Write a short incident-style finding with evidence, limitations, and conclusion.

### Example investigation

A failed network logon (Logon Type 3) was observed from CLIENT01 to the domain controller in the lab. To document it correctly:
- Capture the raw event and timestamp.
- Identify the target account and source workstation/address.
- Record status/substatus and authentication package if present.
- Search for repeated failures and any later successful logon.
- Check whether the activity is expected for the test performed.
- State only what the available evidence demonstrates.

### Sample SPL (adapt field names to your events)

```spl
index=windows (EventCode=4624 OR EventCode=4625)
| table _time host EventCode TargetUserName IpAddress WorkstationName Logon_Type Status
| sort - _time
```

### Project evidence checklist

- [ ] Architecture diagram with sanitized addresses.
- [ ] VM and domain configuration screenshots.
- [ ] Forwarder input configuration (remove secrets).
- [ ] Proof that Windows Security events reach Splunk.
- [ ] SPL queries and screenshots.
- [ ] Investigation timeline.
- [ ] Findings and limitations.
- [ ] Lessons learned and future improvements.

## Lab 2 — VAPT fundamentals in an isolated lab

Document authorized scanning and validation with Nmap and Nessus Essentials:
- Define the lab scope and obtain authorization.
- Record target IPs and network boundaries.
- Perform discovery and service enumeration only on lab systems.
- Compare scanner findings with actual service/version evidence.
- Validate findings safely; do not exploit production systems.
- Prioritize by severity, exposure, asset importance, and evidence.
- Recommend remediation and retest.

Historical lab observations mentioned in earlier notes included anonymous FTP, IIS uploaded content, and an MS17-010-related finding. Treat these as prior lab observations, not current vulnerabilities or proof of exploitation. Revalidate in a controlled environment before describing them as findings.

## Lab 3 — Linux and network security practice

Use Kali Linux, Wireshark, Snort, and deliberately vulnerable training targets in an isolated virtual network. Keep notes on:
- Objective and authorization.
- Lab topology and target versions.
- Tool version and safe configuration.
- Commands run and expected output.
- Evidence collected.
- Findings, false positives, remediation, and limitations.

## Report format

1. Title and date.
2. Objective and scope.
3. Lab architecture and tools.
4. Methodology.
5. Evidence and observations.
6. Findings with severity and supporting proof.
7. Risk and business impact.
8. Recommendations.
9. Retest/verification.
10. Limitations and conclusion.

## Resume-safe project wording

**Active Directory Security Monitoring with Splunk SIEM — Home Lab**  
Configured a Windows Server/Active Directory and Windows client lab, forwarded Windows Security events to Splunk, and practiced monitoring authentication activity including successful/failed logons, privileged logons, and Kerberos/NTLM events. Created SPL searches to review event patterns and document investigation findings.

Only include tasks you personally completed and can explain in an interview. Label this as a lab/project, not client production work.
