# splunk-windows-log-monitoring

A local blue-team SIEM lab built with Splunk Enterprise on a Windows host to ingest Windows Security Event Logs, detect suspicious authentication and account changes using SPL (Search Processing Language), and display results in a 3-panel triage dashboard. All hostnames, usernames, and sample exports are anonymized so anyone can reproduce the searches safely.

## Data Flow

```text
[Windows Security Event Log]
            │
            ▼  (Local Event Log Collection)
[Splunk Enterprise — index: lab_security]
            │
            ▼  (SPL Detection Queries)
[3-Panel SOC Monitoring Dashboard]
```
