# MITRE ATT&CK coverage

What was simulated or analysed, how it was looked for, and whether that worked.

## Simulated attacks

| Technique | Simulated with | Looked for in | Result | Module |
|---|---|---|---|---|
| T1021.002 SMB/Windows Admin Shares | smbclient | Sysmon event 3, port 445 | Found, alert fired | [01](../01-endpoint-threat-hunting) |
| T1547.001 Registry Run Keys | impacket | Sysmon event 12 | **Missed**, two false alerts. Corrected search uses event 13 | [01](../01-endpoint-threat-hunting) |
| T1570 Lateral Tool Transfer | smbclient | Sysmon event 11 | Found, no alert captured | [01](../01-endpoint-threat-hunting) |
| T1046 Network Service Discovery | nmap | Sysmon event 3 | Rule enabled, no alert captured | [01](../01-endpoint-threat-hunting) |
| T1110.001 Password Guessing, SSH | Hydra | `auth.log` | Alert fired | [02](../02-centralized-log-alerting) |
| T1110.001 Password Guessing, Remote Desktop | Repeated wrong passwords | Event 4625 | Alert fired | [02](../02-centralized-log-alerting) |
| T1499.002 Service Exhaustion Flood | ApacheBench | Apache access log | Alert fired | [02](../02-centralized-log-alerting) |
| T1136.001 Local Account | PowerShell | Events 4720 and 4732 | Alert fired | [02](../02-centralized-log-alerting) |

## Found in datasets

| Technique | Found by | Module |
|---|---|---|
| T1078 Valid Accounts | Logins more than 100 km from any office | [03](../03-insider-threat-analytics) |
| T1119 Automated Collection | One account requesting 10 or more resources in a minute | [03](../03-insider-threat-analytics) |
| T1110 Brute Force | Logins to accounts of former employees | [03](../03-insider-threat-analytics) |
| T1071.004 DNS, T1572 Protocol Tunneling | Steady one-second heartbeat to a DNS server | [04](../04-dns-tunnel-traffic-analysis) |
| T1204.002 Malicious File | JavaScript that runs when a PDF opens | [05](../05-malicious-pdf-indicators) |
