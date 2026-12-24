# 01 · Endpoint Threat Hunting

**Four simulated attacks on a Windows Server, hunted in Elastic with Sysmon events and turned into
detection rules.**

Two hunts found the attack. One missed it and raised false alerts, and that failure is documented
here together with its cause.

## How it works

```mermaid
flowchart LR
  K[Kali Linux] -- attacks --> W[Windows Server 2019<br/>Sysmon + Winlogbeat]
  W -- port 5044 --> L[Logstash]
  L --> E[(Elasticsearch 9.3.1)]
  E --> H[Hunts in Kibana Discover]
  E --> R[Detection rules and alerts]
```

| Sensors on the monitored server | Services on the SIEM server |
|---|---|
| ![Sysmon and Winlogbeat running and connected](evidence/monitored-host-sensors.png) | ![Elasticsearch, Logstash and Kibana running](evidence/siem-services.png) |

## Results

| # | Attack | ATT&CK | Hunt | Alert |
|---|---|---|---|---|
| 1 | Connect to a file share as Administrator and delete a file | T1021.002 | Found, 8 events | Fired |
| 2 | Add `EvilApp` to a Run key so it starts at sign-in | T1547.001 | **Missed** | **Fired twice, both false** |
| 3 | Scan the server's ports and services | T1046 | Not hunted | Rule enabled, no alert captured |
| 4 | Copy `fakeword.exe` to `C:\Windows\Temp` over the network | T1570 | Found | Rule enabled, no alert captured |

The commands are in [`attack-simulation`](attack-simulation) and the searches in [`hunts`](hunts):

| Hunt | As it was run | Second version |
|---|---|---|
| File share access | [`1-smb-connections.kql`](hunts/1-smb-connections.kql) | Not needed |
| Run key persistence | [`2-run-key-first-attempt.kql`](hunts/2-run-key-first-attempt.kql), missed the attack | [`2-run-key-corrected.kql`](hunts/2-run-key-corrected.kql) |
| File dropped in Temp | [`3-temp-file-drop.kql`](hunts/3-temp-file-drop.kql) | [`3-temp-file-drop-narrowed.kql`](hunts/3-temp-file-drop-narrowed.kql) |

### 1. File share access

![SMB share access and file deletion from Kali](evidence/attack-smb-share.png)
![Hunt for connections to port 445](evidence/hunt-smb-connections.png)

### 2. Run key persistence, and why the hunt failed

![EvilApp added to the Run key from Kali](evidence/attack-run-key.png)
![Registry hunt returning only a Windows time service key](evidence/hunt-run-key-false-positive.png)

The hunt returned two events, and neither is the attack. Both are the Windows time service using a
key called `RunTime`. The hunt had two mistakes:

- **Wrong event.** It searched for Sysmon event 12, a key being created or deleted. Writing a value is
  event 13.
- **Search too broad.** `*Run*` also matches `RunTime`, `LastRun` and `TiRunning`.

The attack was in the log all along. Sysmon recorded `EvilApp` as event 13 at 12:39:00, two minutes
before the hunt.

The two alerts below were false for the same reason. They fired at 18:52:09, seven seconds after the
time service touched `RunTime` and 25 seconds **before** `EvilApp` was written again at 18:52:34.

### 3. Port scan

![nmap service scan of the server](evidence/attack-port-scan.png)

### 4. File dropped in a Temp folder

![fakeword.exe copied to the server over SMB](evidence/attack-file-drop.png)
![Hunt for new files in Temp folders](evidence/hunt-file-drop.png)

### Rules and alerts

![Four detection rules enabled](evidence/detection-rules.png)
![Three alerts](evidence/alerts.png)

## Second version of the rules

[`detection-rules.ndjson`](detection-rules/detection-rules.ndjson) holds rewritten rules. They were checked with
a script against the server's own Sysmon log from January to March 2026: 34,132 network, file and
registry events. They have **not** been run as live rules.

| Rule | First search | Second version | What the second version matched |
|---|---|---|---|
| Registry - Run Key Modified | 238 events | 3 | Only `EvilApp`, once per attack |
| Malware Dropped in Temp Directory | 300 events | 3 | Only `fakeword.exe`, once per attack |
| SMB Lateral Movement Detected | 151 events | 137 | All from the attack machine |
| Port Scan Activity Detected | Not recorded | 3 | The three scans. Each reached 6 ports, other traffic reached 1 |

Files written over the network appear in Sysmon with the image name `System`. That is what separates
the dropped file from the hundreds of normal files in Temp folders.

## Known problems

- The deleted file in attack 1 left no trace. The Sysmon config asks for deletions in `SharedDocs`,
  but the log contains no deletion events.
- The registry section of the Sysmon config is very broad. It records every path containing `Run` or
  `CurrentVersion`, which made registry events the largest part of the log.
- The rules expect the standard Winlogbeat index template, where paths are stored as keywords.
- The Logstash config that received the events on port 5044 is not included. The original rules could not
  be exported either, so the rules file is the second version, not a copy of the ones in the screenshots.
- One monitored server on a quiet network. Real environments have far more normal SMB traffic.

## Files

```
01-endpoint-threat-hunting/
├── collection/          Sysmon and Winlogbeat settings from the monitored server
├── attack-simulation/   what was run from Kali
├── hunts/               one KQL file per search, first and second versions
├── detection-rules/     second version of the four rules
└── evidence/            screenshots
```
