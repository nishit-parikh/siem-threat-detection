# 04 · DNS Tunnel Traffic Analysis

**Separates DNS tunnels from normal browsing when both are encrypted and use the same public DNS
servers.**

The data is 759,154 packets from four captures of DNS over HTTPS: two of normal browsing, and two of
tunnels made with dnscat2 and iodine. The content is encrypted, so only packet sizes, timing and
addresses are visible.

## What it found

**A tunnel has a steady heartbeat. A browser does not.** A tunnel client asks for new data about once a
second, all the time. A browser sends many requests at once and then goes quiet.

The rule flags a minute when requests appear in at least 30 different seconds, with no more than 3
requests per active second:

| Capture | Type | Packets | Minutes with DNS over HTTPS | Minutes flagged |
|---|---|---|---|---|
| Browsing through Google DNS | Normal | 356,797 | 718 | **0** |
| Browsing through Cloudflare DNS | Normal | 396,365 | 23 | **0** |
| iodine | Tunnel | 5,418 | 11 | **10** |
| dnscat2 | Tunnel | 574 | 3 | **1** |

Both tunnels were caught, with no false alarm in 741 minutes of normal traffic.

**Small packets are not a useful sign.** They look like one at first, because dnscat2 has the highest
share. But iodine has none at all, and normal browsing sits in between:

| Capture | Packets of 64 bytes or less |
|---|---|
| dnscat2 | 57.5% |
| Cloudflare browsing | 28.8% |
| Google browsing | 8.9% |
| iodine | 0% |

Closest MITRE ATT&CK techniques: T1071.004 DNS, T1572 Protocol Tunneling.

## How it works

```mermaid
flowchart LR
  W[Wireshark<br/>CSV export] --> L[Logstash<br/>label from file name]
  L --> E[(dns-tunnel-packets)]
  E --> Q[ES&#124;QL queries]
```

The capture name and the label come from the file name, so packets from one capture cannot be stored
under another. All queries are in [`detections.md`](queries/detections.md).

## The first attempt was wrong

These charts come from the first version, which had one Logstash config per capture. Logstash merges
all files in `conf.d` into one pipeline, so **every packet went to every index**. The "Google" index
also held Cloudflare and tunnel traffic, and the comparison between normal and malicious traffic meant
nothing.

![First dashboard, packet sizes by protocol](evidence/first-dashboard-packet-sizes.png)
![First dashboard, most frequent source addresses](evidence/first-dashboard-top-sources.png)

The second chart gives it away. The two busiest addresses, 192.168.20.111 and 192.168.20.191, belong to
two different captures.

Another lesson: three of the four source files were deleted by Logstash. In `read` mode it removes a
file when it finishes, unless `file_completed_action` is set to `log`. The rows were recovered from
Elasticsearch, which still held every original line.

## Known problems

- dnscat2 was caught only in its first minute. It then went silent for over six minutes, and a silent
  tunnel gives this rule nothing to find.
- The limits were chosen on the same four captures they were tested on. Two tunnels are too few to say
  how the rule would do elsewhere.
- Other software that checks in every second could also be flagged.
- The rule only looks at three DNS server addresses. A tunnel through another server would be missed.

## Run it

1. Export the captures from Wireshark as CSV and name them as listed in
   [`packets.conf`](pipeline/packets.conf).
2. Run [`1-mapping.console`](pipeline/1-mapping.console) in Kibana Dev Tools.
3. Run Logstash with `packets.conf` as its own pipeline.
4. Use the queries in [`detections.md`](queries/detections.md).

Tested on Elasticsearch, Logstash and Kibana 8.19. Data: [CIRA-CIC-DoHBrw-2020](../docs/data-sources.md).
