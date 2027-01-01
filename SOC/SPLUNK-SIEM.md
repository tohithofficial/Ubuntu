# Splunk SIEM and SPL Quick Reference

## SIEM workflow

Data input → parsing → indexing → search → detection/alert → triage → case documentation. Validate that the expected data source is onboarded and that the relevant time range contains events before concluding that no activity occurred.

## SPL basics

Replace index, sourcetype, and field names with those that exist in your environment. Field names vary by add-on and data source.

### Search failed Windows logons

```spl
index=windows EventCode=4625
| table _time host user src_ip Logon_Type Failure_Reason
| sort - _time
```

### Count failures by account

```spl
index=windows EventCode=4625
| stats count as failures by user
| sort - failures
```

### Count failures by source IP

```spl
index=windows EventCode=4625
| stats count as failures by src_ip
| sort - failures
```

### Trend failures over time

```spl
index=windows EventCode=4625
| timechart span=5m count by user
```

### Compare success and failure events

```spl
index=windows (EventCode=4624 OR EventCode=4625)
| stats count by EventCode user host
```

### Find privileged logons

```spl
index=windows EventCode=4672
| table _time host user SubjectLogonId
| sort - _time
```

### Search Kerberos activity

```spl
index=windows (EventCode=4768 OR EventCode=4769 OR EventCode=4771)
| stats count by EventCode user Client_Address
| sort - count
```

### Find authentication activity from one host

```spl
index=windows (EventCode=4624 OR EventCode=4625 OR EventCode=4776)
| search Workstation_Name="CLIENT01"
| table _time EventCode user Workstation_Name IpAddress Status
| sort - _time
```

### Use eval and where

```spl
index=windows EventCode=4625
| eval account=coalesce(TargetUserName, user)
| where isnotnull(account)
| stats count as failures by account
| where failures >= 5
| sort - failures
```

The threshold above is only a practice filter, not a universal detection rule. Tune thresholds to business context, time windows, and known service behavior.

## Core SPL commands

| Command | Use |
|---|---|
| search | Filter events |
| table | Display selected fields |
| fields | Keep or remove fields |
| stats | Aggregate data |
| timechart | Time-based chart |
| chart | Tabular chart |
| eval | Create or transform fields |
| where | Filter using expressions |
| sort | Order results |
| dedup | Remove duplicate results |
| top / rare | Find common or uncommon values |
| rex | Extract fields using regex |
| lookup | Enrich events from a lookup |
| bin | Bucket numeric or time values |
| transaction | Group related events; can be resource-intensive |

## Troubleshooting searches

- Confirm the selected time picker range.
- Confirm the index and sourcetype exist.
- Run a broad search first, then add filters.
- Inspect raw events to verify actual field names.
- Use `field=*` or `| fieldsummary` carefully to discover fields.
- Check forwarder, input, parsing, and indexing health if expected events are missing.
- Avoid interpreting zero results as proof that an event did not occur.

## Lab dashboard ideas

Create panels for:
- Failed logons over time.
- Top targeted usernames.
- Top source workstations/IPs.
- Successful logons following repeated failures.
- Privileged logons (4672).
- Account lockouts (4740).
- Kerberos failures (4771).

## Microsoft Sentinel / KQL equivalents

Example failed logon query (table and schema depend on connector):

```kusto
SecurityEvent
| where EventID == 4625
| project TimeGenerated, Computer, Account, IpAddress, LogonType, Activity
| order by TimeGenerated desc
```

Count failures by account:

```kusto
SecurityEvent
| where EventID == 4625
| summarize Failures=count() by Account
| order by Failures desc
```

Always inspect the table schema in your workspace; Windows event connectors can map fields differently.
