# SOC Analyst L1 Interview Preparation

Use these as answer frameworks. Speak naturally and connect answers to exercises you actually performed. Do not claim production experience if your work was in a home lab.

## Core questions and concise answer points

1. **What is a SOC?**  
   A team that monitors security telemetry, detects suspicious activity, investigates alerts, coordinates response, and improves security monitoring.

2. **What does an L1 analyst do?**  
   Monitor alerts, validate evidence, enrich context, perform initial triage, document findings, and escalate according to playbooks.

3. **Event vs alert vs incident?**  
   An event is recorded activity; an alert is a detection notification; an incident is a security matter requiring investigation and response.

4. **What is SIEM?**  
   Security Information and Event Management collects and analyzes logs from multiple sources to support search, correlation, alerting, and investigations.

5. **What is a false positive?**  
   A detection that fires on activity that is benign in context. I verify the underlying telemetry and business context before closing it.

6. **What is an IOC?**  
   An observable artifact such as an IP, domain, URL, file hash, or filename that may help identify malicious activity.

7. **What is MITRE ATT&CK?**  
   A knowledge base describing adversary tactics and techniques, useful for categorizing observed behavior and improving detections.

8. **What is brute force?**  
   Repeated authentication attempts against an account or service. I look at rate, source, accounts targeted, failures, and any subsequent successful login.

9. **What is password spraying?**  
   Trying a small set of common passwords across many accounts, often to avoid per-account lockout thresholds.

10. **What is phishing?**  
    A social-engineering attempt to trick users into revealing information, transferring money, or executing malicious content.

11. **How do you investigate a phishing email?**  
    Preserve the message and headers, validate sender and authentication results, inspect URLs and attachments safely, identify recipients, and check click or credential-submission evidence.

12. **What is DNS?**  
    A naming system that resolves domain names to records such as IP addresses. DNS logs can help identify unusual queries and related connections.

13. **What is the difference between TCP and UDP?**  
    TCP provides connection-oriented reliable ordered delivery; UDP is connectionless and has lower overhead.

14. **What is the CIA triad?**  
    Confidentiality, integrity, and availability.

15. **What is least privilege?**  
    Giving users and services only the access required to perform their tasks.

16. **What does Windows Event ID 4624 indicate?**  
    A successful logon. I inspect the account, host, logon type, source, and authentication details.

17. **What does Event ID 4625 indicate?**  
    A failed logon. I review failure status, account, source, logon type, and nearby activity.

18. **What does Event ID 4672 indicate?**  
    Special privileges were assigned to a new logon. I correlate it with the account and session and determine whether the privileges are expected.

19. **What is Event ID 4740?**  
    An account lockout event. I investigate related failures and the source/caller computer.

20. **What are Events 4768 and 4769?**  
    Kerberos TGT request and service ticket request events, respectively. I review account, client, service, status, and timing.

21. **What is Event ID 4776?**  
    NTLM credential validation activity. I review the account, source workstation, and result.

22. **What is the purpose of a firewall?**  
    It enforces traffic policy by allowing or denying network connections based on configured rules.

23. **What is EDR?**  
    Endpoint Detection and Response collects endpoint telemetry and supports detection, investigation, and response actions.

24. **What is the difference between IDS and IPS?**  
    An IDS detects and alerts; an IPS can also block or prevent traffic, depending on deployment and configuration.

25. **What is vulnerability scanning?**  
    Automated assessment for known weaknesses or configuration issues. Findings need validation and prioritization.

26. **What is the difference between vulnerability and threat?**  
    A vulnerability is a weakness; a threat is a potential cause of harm that may exploit a weakness.

27. **How do you prioritize alerts?**  
    Consider severity, asset criticality, account privilege, confidence, exploitability, exposure, business impact, and evidence of active compromise.

28. **What do you do if you do not understand an alert?**  
    Validate the source and data, review the detection description and runbook, collect relevant context, document uncertainty, and escalate rather than guess.

29. **How do you handle a suspected compromised account?**  
    Review authentication and MFA events, device/source context, account actions, and scope; preserve evidence and request response actions through the approved process.

30. **How do you write an incident report?**  
    Summarize the alert, time range, affected assets/accounts, evidence, timeline, assessment, actions, confidence, and next steps.

## Explain your Splunk + Active Directory lab

**Suggested answer:**  
"I built a home lab using Windows Server with Active Directory and a Windows client, and configured Windows security event collection into Splunk. I practiced reviewing events such as 4624 and 4625 for successful and failed logons, 4672 for special privilege assignment, and Kerberos/NTLM-related events. I used SPL searches to filter and summarize authentication activity and documented a failed network logon investigation. This was a hands-on lab, not a production SOC deployment."

Only say you configured a component if you personally completed it and can demonstrate it.

## Practical interview exercises

- Given 20 failed logons, identify the account, source, time window, and whether there is a later success.
- Explain why Event ID 4625 alone does not prove brute force.
- Write an SPL query to count failures by user.
- Explain how you would triage a suspicious PowerShell alert.
- Describe how to inspect a phishing email without opening its attachment.
- Explain what DNS and firewall logs can contribute to one investigation.
- Write a concise escalation note from supplied evidence.

## A clear escalation example

"Between [start time] and [end time] UTC, the SIEM recorded [number] failed logon events for [account] from [source]. The events were [event IDs/log sources]. I checked for a subsequent successful logon and found [result]. The source and activity are [expected/unexpected/unknown] based on available context. I have not performed containment. Requesting [team] to validate [specific next step]."

Replace every bracket with verified evidence; do not invent numbers or findings.
