# 03 · Insider Threat Analytics

**Finds compromised accounts, out-of-role access and leaver activity in 13 months of access logs,
using Logstash, Elasticsearch and Kibana.**

The log holds 333,952 events from 100 employee accounts across four offices. Each event is enriched
with the employee's department, their last working day, the department that owns the resource and the
distance to the nearest office. The detections are then short queries on those fields.

![Login locations compared with office locations](evidence/login-map.png)

## What it found

| # | Finding | Result | Assessment |
|---|---|---|---|
| 1 | Logins far from every office | 14 logins, 7 accounts, from China and eastern Russia, 6,329 to 8,864 km from the nearest office | Likely stolen credentials |
| 2 | What those sessions did | Each one requested **every resource of one department in the same minute** (11 to 38 resources) | Looks automated |
| 3 | Access that succeeded | 8 sessions from 3 accounts (10161, 10167, 10193) reached 68 resources in their own departments | **Highest priority** |
| 4 | Access that was denied | 6 sessions from 4 accounts (10100, 10123, 10145, 10183) tried another department and were refused 94 times | Access control worked |
| 5 | Leavers | 16 login attempts on the accounts of 3 former employees, 36 to 70 days after the last working day, each attempt from a different IP address. All failed | Offboarding worked, accounts were being probed |

**Response this points to:** reset credentials and end sessions for the 7 accounts, review the 68
resources that were reached, require MFA for logins away from an office, and alert on burst access.

Closest MITRE ATT&CK techniques: T1078 Valid Accounts (1, 3), T1119 Automated Collection (2), T1110 Brute Force (5).

## How it works

```mermaid
flowchart LR
  A[access log] --> L[Logstash<br/>4 separate pipelines]
  B[employees] --> L
  C[resources] --> L
  D[offices] --> L
  L --> R[(access-logs-raw)]
  L --> T[(lookup indices)]
  R --> E[Enrichment pipeline]
  T --> E
  E --> F[(access-logs)]
  F --> K[Kibana map, KQL, ES&#124;QL]
```

| Field added | Meaning | Used for |
|---|---|---|
| `nearest_office_km` | Great-circle distance to the closest office | Off-site logins |
| `cross_department` | Employee's department differs from the resource owner's | Out-of-role access |
| `after_end_date` | Event is later than the employee's last working day | Leaver activity |
| `employee_known` | Account exists in the employee table | Data-quality check |

## Evidence

### Off-site logins and what followed

Every off-site session is either fully allowed (own department) or fully denied (another department).

![Off-site sessions with allowed and denied requests](evidence/offsite-sessions.png)

The 100 km limit comes from the data: the farthest normal login is 48 km from an office and the
closest off-site login is 6,329 km away.

The same 14 sessions can be found without location. No account normally touches more than one resource
per minute, while these touched at least 11.

### Out-of-role access

99.95% of access events stay inside the employee's own department. All 95 that crossed departments,
including print jobs, were denied. 94 came from the off-site sessions. The other was a single request
at 01:32 from headquarters by account 10193, which appears again in the off-site logins months later.

![Share of access events inside the employee's own department](evidence/department-access-ratio.png)

### Activity after the last working day

![Login attempts on accounts of former employees](evidence/leaver-login-attempts.png)

## Problems solved

| Symptom | Cause | Fix |
|---|---|---|
| 14,401 events flagged as leaver activity | Every event of anyone who *later* left was flagged, including normal work while employed | Compare each event with the employee's end date. 16 events remain |
| Logins in Asia shown as normal on the map | The map filter used `Latitude` and `Longitude`, which the pipeline removes after building the `geo_point` | Calculate `nearest_office_km` and filter on that |
| London logins looked suspicious, and one account and one printer matched nothing | The last line of each lookup file has no newline, and Logstash's tail mode never emits it. London, employee 10199 and Printer7 were missing | `mode => "read"`, plus a query that lists unmatched accounts and resources. It went from 6,385 events to 0 |
| 4 million junk documents, and rows from one file in another file's index | Files in `conf.d` are merged into a single pipeline, so every event goes to every output. With `sincedb_path` set to `/dev/null`, each restart also read every file again | One pipeline per file in `pipelines.yml`, and a hash of the raw line as the document ID so a repeat import overwrites instead of adding |

## Run it

1. Put the four CSV files in the folder named in the [`logstash`](pipeline/logstash) configs.
2. Run [`1-mappings.console`](pipeline/1-mappings.console) in Kibana Dev Tools.
3. Run Logstash with [`pipelines.yml`](pipeline/logstash/pipelines.yml). It stops by itself when the
   files are read.
4. Run [`2-enrichment.console`](pipeline/2-enrichment.console).
5. Use the queries in [`detections.md`](queries/detections.md).

Tested on Elasticsearch, Logstash and Kibana 8.19 in an isolated VMware environment. The results were
checked against a separate recount of the source CSV files in Python.

## Limits

- This is a sample dataset, not a live environment. The CSV files are not included because their
  redistribution terms are unknown.
- The log does not explain how a location was recorded. Off-site sessions carry private 192.168.x.x
  addresses, which would fit a VPN, but the data cannot confirm it.
- Office coordinates are written into the enrichment pipeline. A new office has to be added there.
- `after_end_date` treats the last working day itself as authorised.

## Files

```
03-insider-threat-analytics/
├── pipeline/
│   ├── 1-mappings.console       index mappings
│   ├── 2-enrichment.console     lookups, detection fields, final index
│   └── logstash/                one config per source file, plus pipelines.yml
├── queries/detections.md        KQL and ES|QL detections
└── evidence/                    Kibana screenshots
```
