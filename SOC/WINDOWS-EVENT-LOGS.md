# Windows Security Event Log Guide

Windows Event Viewer path: **Event Viewer → Windows Logs → Security**. In a lab, confirm that the relevant audit policy is enabled and that the events are actually being generated and forwarded.

## High-value event IDs

| Event ID | Meaning | Investigation focus |
|---|---|---|
| 4624 | Successful logon | Account, logon type, source address, workstation, authentication package |
| 4625 | Failed logon | Failure reason/status, account, source, logon type, repeated pattern |
| 4634 | Logoff | Session end; correlate with logon ID |
| 4647 | User-initiated logoff | User/session context |
| 4672 | Special privileges assigned to new logon | Account, logon ID, whether expected |
| 4688 | Process creation (if auditing enabled) | Process, parent process, command line if configured |
| 4720 | User account created | Who created it, target account, time, approval |
| 4722 | User account enabled | Actor and target |
| 4724 | Password reset attempt | Actor, target, result |
| 4725 | User account disabled | Actor, target, reason |
| 4726 | User account deleted | Actor, target, approval |
| 4732 | Member added to security-enabled local group | Group, member, actor |
| 4740 | User account locked out | Target account, caller computer where available |
| 4768 | Kerberos TGT requested | Account, client address, result/status |
| 4769 | Kerberos service ticket requested | Account, service, client address, encryption/status |
| 4771 | Kerberos pre-authentication failed | Account, client, failure code |
| 4776 | NTLM credential validation | Account, source workstation, status |
| 1102 | Security audit log cleared | Actor and host; investigate promptly |

Event availability depends on Windows version, audit policy, domain configuration, and log retention. Some events require advanced audit policy or additional logging configuration.

## Event 4625 investigation

1. Identify the target account and source workstation/IP.
2. Review timestamp and timezone.
3. Check logon type and authentication package.
4. Review status and substatus fields to understand the failure category.
5. Group failures by account, source, and time window.
6. Look for a successful 4624 event after the failures.
7. Check whether other accounts were targeted from the same source.
8. Compare with expected activity such as a stale service password or scheduled task.
9. Escalate if the pattern is unexplained or linked to other suspicious events.

A single failed login is common and does not establish brute force.

## Useful Event Viewer filters

In Event Viewer, use **Filter Current Log** and enter event IDs such as:
- `4624,4625` for successful and failed logons.
- `4672` for special privilege assignment.
- `4768,4769,4771,4776` for authentication-related events.
- `4720,4722,4724,4725,4726,4732,4740` for account management and lockout activity.

## PowerShell examples

Run on a system you administer, with permissions appropriate to the log:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 20 |
  Select-Object TimeCreated, Id, MachineName, Message
```

Query multiple event IDs:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624,4625; StartTime=(Get-Date).AddHours(-4)} |
  Select-Object TimeCreated, Id, MachineName, Message
```

## Correlation tips

- Use Logon ID to connect related events on the same host where appropriate.
- Compare source workstation/IP across 4625 and 4624.
- Check whether the same account is used by a service or scheduled task.
- Treat blank, loopback, or unavailable source-address fields carefully.
- Normalize timestamps when correlating Windows, firewall, SIEM, and endpoint logs.

## Lab exercise

Generate a small number of failed sign-in attempts against your own Windows lab account, then sign in successfully. Collect the events, record the exact time range, and answer:
1. Which account was targeted?
2. What was the source host/address?
3. What logon type was recorded?
4. What failure status/substatus was recorded?
5. Was there a later successful logon?
6. What evidence would you need before calling this a brute-force incident?

Do not intentionally lock out shared or production accounts.
