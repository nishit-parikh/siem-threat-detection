# 02 · Centralized Log Alerting

**Linux and Windows logs collected in Splunk, with four simulated attacks and an alert for each.**

## Results

All four alerts fired.

| # | Attack | ATT&CK | Log | Alert condition | Triggered |
|---|---|---|---|---|---|
| 1 | SSH password guessing with Hydra, 26 tries | T1110.001 | `auth.log` | More than 5 results in 1 minute, real time | 3 times |
| 2 | HTTP flood with ApacheBench | T1499.002 | Apache access log | More than 10 results, scheduled | 6 times |
| 3 | Wrong passwords over Remote Desktop | T1110.001 | Windows Security, event 4625 | More than 1 result in 1 minute, real time | 5 times |
| 4 | New account `backdoor_admin` added to Administrators | T1136.001 | Windows Security, events 4720 and 4732 | Any result, scheduled | Once |

The searches are in [`searches.spl`](splunk/searches.spl) and the attacks in
[`attack-simulation`](attack-simulation).

## Evidence

### 1. SSH password guessing

![Hydra run against the SSH service](evidence/attack-ssh-brute-force.png)
![25 authentication failures in Splunk](evidence/events-ssh-brute-force.png)
![Alert trigger history](evidence/alert-ssh-brute-force.png)

### 2. HTTP flood

![ApacheBench run against the web server](evidence/attack-http-flood.png)
![300 requests in Splunk](evidence/events-http-flood.png)
![Alert trigger history](evidence/alert-http-flood.png)

### 3. Failed Remote Desktop logons

![43 failed logons in Splunk](evidence/events-rdp-failed-logons.png)
![Alert trigger history](evidence/alert-rdp-failed-logons.png)

### 4. New administrator account

![Account creation and group change in Splunk](evidence/events-new-admin-account.png)
![Alert trigger history](evidence/alert-new-admin-account.png)

## Known problems

These alerts prove that the logs arrive and the attacks are visible. They would need tuning before
daily use:

- **They count results, not attackers.** Five users who each mistype a password look the same as one
  attacker who fails five times. Counting per source address would fix this.
- **The Remote Desktop alert is too sensitive.** Two wrong passwords in a minute are enough.
- **The flood alert repeats.** It fired once a minute for six minutes, and its limit of 10 requests is
  within normal browsing.
- **The new account alert fired at 21:41:00**, before the events in the screenshot at 21:41:56. It was
  triggered by an earlier run of the same test.
- **The two systems show different times.** The Windows server's clock is three hours
  behind the time Splunk shows for the same event.

- **Two Splunk config files are not included.** `inputs.conf` and `savedsearches.conf` were not exported. The
  alert settings in the table above come from the alert pages in the screenshots.

## Files

```
02-centralized-log-alerting/
├── attack-simulation/    the four attacks
├── splunk/searches.spl   the four searches behind the alerts
└── evidence/             attacks, events and alerts
```
