# SIEM Threat Detection

**Detecting simulated attacks and analysing security data with Elastic and Splunk: log collection, threat
hunting, detection rules and alerts, mapped to MITRE ATT&CK.**

Six modules, from live attacks on Windows and Linux machines to hunting through datasets of up to 759,154
records. Searches that failed are kept in, with the reason they failed.

![Login locations compared with office locations](03-insider-threat-analytics/evidence/login-map.png)

*Module 03: 14 logins far from every office (red) led to seven likely compromised accounts.*

## Modules

| # | Module | What it does | Main result |
|---|---|---|---|
| 01 | [Endpoint Threat Hunting](01-endpoint-threat-hunting) | Four attacks on a Windows Server, hunted with Sysmon and Elastic | Two found, one missed and explained |
| 02 | [Centralized Log Alerting](02-centralized-log-alerting) | Linux and Windows logs in Splunk with alerts | Four attacks, four alerts |
| 03 | [Insider Threat Analytics](03-insider-threat-analytics) | 333,952 access events enriched with employee and office data | 14 off-site sessions on 7 accounts |
| 04 | [DNS Tunnel Traffic Analysis](04-dns-tunnel-traffic-analysis) | Encrypted DNS tunnels compared with normal browsing | Both tunnels caught, no false alarm in 741 minutes |
| 05 | [Malicious PDF Indicators](05-malicious-pdf-indicators) | Features of 8,026 PDF files | 81.7% of malicious files flagged, 2.1% of clean ones |
| 06 | [Attack Technique Explorer](06-attack-technique-explorer) | Searchable library of attack scenarios | 14,133 scenarios mapped to ATT&CK |

## If you have ten minutes

1. [Module 03](03-insider-threat-analytics) for a full investigation, from raw logs to findings.
2. [Why the registry hunt failed](01-endpoint-threat-hunting#2-run-key-persistence-and-why-the-hunt-failed)
   for a false alert traced to its cause.
3. [The DNS tunnel rule](04-dns-tunnel-traffic-analysis#what-it-found) for a detection that works on
   encrypted traffic.
4. [ATT&CK coverage](docs/attack-coverage.md) for everything on one page.

## Tools

| Area | Used |
|---|---|
| SIEM | Elasticsearch, Logstash and Kibana 8.19 and 9.3, Splunk Enterprise 10.2 |
| Log collection | Sysmon, Winlogbeat, Windows Security log, `auth.log`, Apache access log |
| Query languages | KQL, ES\|QL, SPL |
| Attack simulation | nmap, Hydra, ApacheBench, smbclient, impacket |

The machines and log flow are described in [architecture](docs/architecture.md).

## What did not work

Each module README ends with its known problems. The main ones:

- The registry hunt searched for the wrong event and missed the attack. Its rule raised two false alerts.
- The rewritten rules in module 01 were checked against exported logs, but never run as live rules.
- The first import of the DNS captures mixed all four together, so its charts are wrong. They are kept and
  marked.
- The detection rules in modules 04 and 05 were tested on the same data they were built from.

## About this repository

- All attacks ran in an isolated VMware environment, against machines built for this project.
- Datasets are not included. See [data sources](docs/data-sources.md).
- Passwords are removed from commands and covered in screenshots. The IP addresses are private.
