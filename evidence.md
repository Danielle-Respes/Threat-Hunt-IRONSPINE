# IRONSPINE | Evidence appendix

[Project overview](README.md) · [Final Hunt Report](IRONSPINE.pdf)

**24 Oct 2026 · LAW-HuntPractice · 14:00–16:00 UTC**  
The CSV clock has no zone. Times below assume EDT and add four hours. Q7 also checks earlier days. Use the hunt window for other queries and a time picker that includes October 24.

AI supplied the KQL and guided interpretation. Q3 and Q5 reconstruct filters from recorded findings. Results come from saved exports and the investigation notes for Q2–Q4. Queries have not been rerun here.

## Q1 · Pipeline installation

1 of 280 pipeline rows mentioned LiteLLM. The weekly job recorded “Successfully installed litellm-1.82.8”. The broader export shows six tests passed at 14:24:21 and deployment followed at 14:25:43.

<details>
<summary>Show KQL and supporting details</summary>

```kusto
CICDPipeline_CL
| where RunId == "is-214-20261024"
| where TimeGenerated between (datetime(2026-10-24 14:00:00) .. datetime(2026-10-24 16:00:00))
| where Computer == "nb-cicd01"
| where StepOutput contains "litellm"
| project TimeGenerated, JobName, JobStatus, StepName, StepOutput
```


```text
Collecting litellm
  Downloading litellm-1.82.8-py3-none-any.whl (6.2 MB)
Successfully installed litellm-1.82.8
```

The pipeline entry precedes the package audit by three seconds.

</details>

## Q2 · Package audit

1.82.6 to 1.82.8 from PyPI. HashVerified = true. The source of the reference hash is unknown. I expanded the Defender time picker from 24 to 90 days to find the record.

<details>
<summary>Show KQL and supporting details</summary>

```kusto
PackageAudit_CL
| where RunId == "is-214-20261024"
| where Computer == "nb-cicd01"
| where PackageName == "litellm"
| project TimeGenerated, PackageName, PreviousVersion,
          Version, Source, Action, HashVerified, InstalledBy
```

</details>

## Q3 · Startup file · reconstructed

At 14:15:26 pip created /opt/venv/lib/python3.11/site-packages/litellm_init.pth. The file event does not establish that Python loaded it.

<details>
<summary>Show KQL and supporting details</summary>

```kusto
DeviceFileEvents_CL
| where RunId == "is-214-20261024" and DeviceName =~ "nb-cicd01"
| where FileName == "litellm_init.pth"
| project Timestamp, FolderPath, FileName, ActionType, InitiatingProcessFileName
```

</details>

## Q4 · First matching command

14:22:49 on the runner. This filter hides the parent process. The displayed Base64 value Li4u decodes to three dots, so the payload is unknown.

<details>
<summary>Show KQL and supporting details</summary>

```kusto
DeviceProcessEvents_CL
| where RunId == "is-214-20261024"
| where DeviceName =~ "nb-cicd01"
| where ProcessCommandLine has "base64" and ProcessCommandLine has "exec"
| summarize FirstSeen = min(Timestamp)
```

</details>

## Q5 · Python during the gap · reconstructed

Six Python events included four earlier checks, then the test and its child. The 7 min 24 sec since the audit entry does not prove an intentional delay.

<details>
<summary>Show KQL and supporting details</summary>

```kusto
DeviceProcessEvents_CL
| where RunId == "is-214-20261024"
| where DeviceName =~ "nb-cicd01"
| where Timestamp >= datetime(2026-10-24 14:15:25) and Timestamp < datetime(2026-10-24 14:22:50)
| where FileName == "python3"
| project Timestamp, ProcessCommandLine, InitiatingProcessFileName
| order by Timestamp asc
```

</details>

## Q6 · Build process tree

41 events. Test PID 3020 started PID 3021 two seconds later. Its six children included PID 3024, which tried to read AWS credentials at 14:23:03. No file contents were logged in this export.

<details>
<summary>Show KQL and supporting details</summary>

```kusto
DeviceProcessEvents_CL
| where RunId == "is-214-20261024"
| where DeviceName =~ "nb-cicd01"
| where Timestamp between (datetime(2026-10-24 14:15:00) .. datetime(2026-10-24 14:25:00))
| project Timestamp, AccountName, FileName, ProcessId, ProcessCommandLine,
          InitiatingProcessFileName, InitiatingProcessId,
          InitiatingProcessCommandLine, InitiatingProcessParentFileName
| order by Timestamp asc
```

![Defender process tree from pytest to child Python](tests.webp)

![Defender showing the AWS file read attempt](access.webp)

</details>

## Q7 · Network comparison

Of the two addresses compared, 198.51.100.44:443 had seven successful connections on Oct 24. PID 3061 made one and PID 3070 made six. No payloads were available.

<details>
<summary>Show KQL and supporting details</summary>

```kusto
DeviceNetworkEvents_CL
| where RunId == "is-214-20261024"
| where DeviceName =~ "nb-app01"
| where RemoteIP in ("52.25.130.122", "198.51.100.44")
| project Timestamp, RemoteIP, RemotePort, InitiatingProcessFileName, InitiatingProcessId, ActionType
| order by Timestamp asc
```

| UTC | PID | Destination | Outcome |
|---|---|---|---|
| 14:26:50 | 3061 | 198.51.100.44:443 | ConnectionSuccess |
| 14:35:20 | 3070 | 198.51.100.44:443 | ConnectionSuccess |
| 14:35:22 | 3070 | 198.51.100.44:443 | ConnectionSuccess |
| 14:35:30 | 3070 | 198.51.100.44:443 | ConnectionSuccess |
| 14:35:34 | 3070 | 198.51.100.44:443 | ConnectionSuccess |
| 14:35:39 | 3070 | 198.51.100.44:443 | ConnectionSuccess |
| 15:00:00 | 3070 | 198.51.100.44:443 | ConnectionSuccess |

</details>

## Q8 · Application processes

Gunicorn started PID 3061 at 14:26:43. User-level systemd started PID 3070 at 14:28:44 to run /home/app_svc/.config/sysmon/sysmon.py. Survival after a restart remains untested.

<details>
<summary>Show KQL and supporting details</summary>

```kusto
DeviceProcessEvents_CL
| where RunId == "is-214-20261024"
| where DeviceName =~ "nb-app01"
| where ProcessId in (3061, 3070)
| project Timestamp, FileName, ProcessId, ProcessCommandLine, InitiatingProcessCommandLine
| order by Timestamp asc
```

</details>

## Q9 · PostgreSQL activity

235 statements, 21 distinct, 12 seen once. SELECT 1 appeared 100 times. A customer export and a request for active API keys each appeared once. No returned rows or session IDs were available.

<details>
<summary>Show KQL and supporting details</summary>

```kusto
Syslog
| where RunId_CF == "is-214-20261024"
| where Computer == "nb-db01"
| where ProcessName == "postgres"
| where TimeGenerated between (datetime(2026-10-24 14:00:00) .. datetime(2026-10-24 16:00:00))
| where SyslogMessage contains "statement:"
| extend SQLQuery = extract(@"statement:\s*(.*)", 1, SyslogMessage)
| summarize Frequency = count() by SQLQuery
| order by Frequency desc
```

| Statement | Count |
|---|---:|
| `SELECT 1` | 100 |
| `SELECT c.name, COUNT(r.id) FROM customers c JOIN analytics_results r ON c.id = r.customer_id GROUP BY c.name ORDER BY count DESC LIMIT 10` | 22 |
| `INSERT INTO analytics_results (customer_id, model, score, created_at) VALUES ($1, $2, $3, now())` | 21 |
| `SELECT result_id, score, model FROM analytics_results WHERE customer_id = $1 AND created_at > $2` | 18 |
| `DELETE FROM session_tokens WHERE expires_at < now()` | 16 |
| `SELECT model, AVG(score), COUNT(*) FROM analytics_results WHERE created_at > now() - interval '24 hours' GROUP BY model` | 16 |
| `SELECT id, name, plan FROM customers WHERE active = true AND plan = 'enterprise'` | 12 |
| `SELECT COUNT(*) FROM analytics_results WHERE created_at > now() - interval '1 hour'` | 11 |
| `UPDATE customers SET last_active = now() WHERE id = $1` | 7 |
| `SELECT table_name, table_schema FROM information_schema.tables WHERE table_schema = 'public'` | 1 |
| `SELECT schemaname, tablename, n_live_tup FROM pg_stat_user_tables ORDER BY n_live_tup DESC` | 1 |
| `SELECT * FROM customers LIMIT 5000` | 1 |
| `SELECT column_name, data_type FROM information_schema.columns WHERE table_name = 'customers'` | 1 |
| `COPY (SELECT * FROM customers) TO STDOUT WITH CSV` | 1 |
| `SELECT * FROM analytics_results WHERE created_at > '2026-03-01'` | 1 |
| `SELECT * FROM user_accounts` | 1 |
| `SELECT column_name, data_type FROM information_schema.columns WHERE table_name = 'analytics_results'` | 1 |
| `SELECT * FROM pg_catalog.pg_roles WHERE rolcanlogin` | 1 |
| `SELECT * FROM analytics_results ORDER BY created_at DESC LIMIT 10000` | 1 |
| `SELECT email, api_key_hash, role FROM user_accounts WHERE role = 'admin'` | 1 |
| `SELECT * FROM api_keys WHERE revoked = false` | 1 |

</details>

## Detection proposals

| Data source | Alert logic | Check before escalating |
|---|---|---|
| DeviceFileEvents_CL + DeviceProcessEvents_CL | On the same host, flag a new .pth file followed within 15 minutes by Python decoding and executing text. | Approved installers and test tools can do both. Check the process tree. |
| DeviceNetworkEvents_CL + DeviceProcessEvents_CL | Match a Python process started by user systemd to a successful connection outside approved AI destinations by host, PID and process lifetime. | Check new vendors and legitimate background services. |
| Syslog | Flag a full customer table export outside approved jobs. | Check scheduled reporting and backup sessions. |

## MITRE ATT&CK

T1195.001 · compromised dependency  
T1059.006 · Python execution  
T1552.001 · attempted credential file access  
T1543.002 · systemd service activity  
T1041 · possible exfiltration over a control channel, unconfirmed

## Proposed response details

1. **Credentials and keys** — Immediately revoke and replace potentially exposed LLM API keys, AWS credentials, database passwords and Docker registry tokens from a clean system. Rotate `CUSTOMER_ENCRYPTION_KEY` on `nb-app01` through a controlled migration that preserves access to existing customer data.
2. **Persistence** — Preserve evidence on `nb-cicd01` and `nb-app01`. On both hosts, check each affected account, disable the systemd user service where present and remove `~/.config/systemd/user/sysmon.service`, `~/.config/sysmon/sysmon.py` and `litellm_init.pth` from affected Python environments.
3. **Dependencies** — Block LiteLLM `1.82.7` and `1.82.8`. Rebuild environments and Docker images with a verified clean release. The range suggests the prior version, `1.82.6`, subject to verification.
4. **Network** — Block `models.litellm.cloud` and `198.51.100.44` at the lab network perimeter. Monitor for retries.
5. **CI/CD** — Require review of version changes. Reject builds that differ from pinned versions or hashes in a trusted, independently approved manifest. Add dependency scanning with tools such as Dependabot or Snyk before deployment.

**Why the reference matters** · The lab recorded `HashVerified = true` for the compromised package. A hash can match a malicious release if that release supplied the reference value.

