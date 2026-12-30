# Queries

Run in Kibana Discover in ES|QL mode, on the index built by [`packets.conf`](../pipeline/packets.conf).

## 1. Overview of the four captures

```esql
FROM dns-tunnel-packets
| STATS packets = COUNT(*),
        doh_requests = COUNT(*) WHERE doh_request,
        minutes = ROUND(MAX(time) / 60, 1)
  BY label, capture
| SORT label, capture
```

## 2. Tunnel heartbeat

A tunnel client asks for new data about once a second, all the time. A browser sends many requests at
once and then goes quiet. This finds minutes with requests in at least 30 different seconds and no
more than 3 requests per active second.

```esql
FROM dns-tunnel-packets
| WHERE doh_request
| EVAL minute = FLOOR(time / 60), second = FLOOR(time)
| STATS requests = COUNT(*), active_seconds = COUNT_DISTINCT(second)
  BY label, capture, source, destination, minute
| EVAL per_second = ROUND(TO_DOUBLE(requests) / active_seconds, 1)
| WHERE active_seconds >= 30 AND per_second <= 3
| SORT capture, minute
```

## 3. How often the rule fires

```esql
FROM dns-tunnel-packets
| WHERE doh_request
| EVAL minute = FLOOR(time / 60), second = FLOOR(time)
| STATS requests = COUNT(*), active_seconds = COUNT_DISTINCT(second) BY label, capture, minute
| EVAL per_second = TO_DOUBLE(requests) / active_seconds
| STATS minutes_with_doh = COUNT(*),
        flagged = COUNT(*) WHERE active_seconds >= 30 AND per_second <= 3,
        median_active_seconds = MEDIAN(active_seconds),
        median_per_second = ROUND(MEDIAN(per_second), 1)
  BY label, capture
| SORT label, capture
```

## 4. Why small packets are not a useful sign

```esql
FROM dns-tunnel-packets
| STATS packets = COUNT(*), small = COUNT(*) WHERE length <= 64, smallest = MIN(length)
  BY label, capture
| EVAL small_percent = ROUND(100.0 * small / packets, 1)
| SORT label, capture
```
