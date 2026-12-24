# Architecture

Everything ran in an isolated VMware environment on a NAT network. No system here is reachable from
the internet, and every attack was launched against machines built for this project.

```mermaid
flowchart LR
  subgraph attack[Attack machines]
    K[Kali Linux<br/>nmap, smbclient, impacket]
    U[Ubuntu<br/>Hydra, ApacheBench]
  end
  subgraph targets[Monitored machines]
    W[Windows Server 2019<br/>Sysmon + Winlogbeat]
    X[Ubuntu web server<br/>SSH, Apache]
  end
  subgraph siem[Detection]
    E[Elastic 9.3.1<br/>rules and alerts]
    S[Splunk Enterprise 10.2<br/>searches and alerts]
    A[Elastic 8.19<br/>dataset analysis]
  end
  D[CSV datasets] --> A
  K --> W
  U --> X
  W -- Beats, port 5044 --> E
  W -- Security event log --> S
  X -- auth.log, access.log --> S
```

## Machines

| Role | System | Main software | Used in |
|---|---|---|---|
| Monitored Windows host `WIN-GS5UR6RH9FK` | Windows Server 2019 | Sysmon, Winlogbeat 8.17 | [01](../01-endpoint-threat-hunting), [02](../02-centralized-log-alerting) |
| Elastic SIEM | Windows Server | Elasticsearch, Logstash and Kibana 9.3.1 | [01](../01-endpoint-threat-hunting) |
| Attack machine | Kali Linux | nmap, smbclient, impacket | [01](../01-endpoint-threat-hunting) |
| Monitored Linux host | Ubuntu | OpenSSH, Apache | [02](../02-centralized-log-alerting) |
| Splunk server | Ubuntu | Splunk Enterprise 10.2.0 | [02](../02-centralized-log-alerting) |
| Analysis server | Ubuntu | Elasticsearch, Logstash and Kibana 8.19.9 | [03](../03-insider-threat-analytics) to [06](../06-attack-technique-explorer) |

## Addresses

The network is NAT with DHCP, so addresses changed between sessions. Screenshots from January and
March 2026 use `192.168.83.0/24`. The machine names stay the same.

## Security of the environment itself

The analysis server runs Elasticsearch without authentication. That is acceptable only because the
network is isolated. A real deployment needs TLS, authentication, role-based access and separate
accounts for ingestion and for analysts.
