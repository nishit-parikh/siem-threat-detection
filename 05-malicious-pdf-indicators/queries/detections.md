# Queries

Run in Kibana Discover in ES|QL mode, on the index built by [`pdf-features.conf`](../pipeline/pdf-features.conf).

## 1. How common each indicator is

```esql
FROM pdf-features
| STATS files = COUNT(*),
        has_javascript = COUNT(*) WHERE js > 0 OR javascript > 0,
        runs_on_open = COUNT(*) WHERE open_action > 0,
        unreadable = COUNT(*) WHERE extraction_failed,
        bad_header = COUNT(*) WHERE NOT header_valid,
        has_xfa = COUNT(*) WHERE xfa > 0,
        extra_actions = COUNT(*) WHERE aa > 0,
        embedded = COUNT(*) WHERE embedded_file > 0 OR embedded_files > 0,
        has_form = COUNT(*) WHERE acroform > 0
  BY class
```

## 2. JavaScript that starts when the file opens

The strongest single sign.

```esql
FROM pdf-features
| WHERE (js > 0 OR javascript > 0) AND open_action > 0
| STATS files = COUNT(*) BY class
```

## 3. Combined triage rule

Flags a file when any of these is true: it contains JavaScript and has at most one page, its
structure cannot be read, or its header is not valid.

```esql
FROM pdf-features
| EVAL script = COALESCE(js, 0) > 0 OR COALESCE(javascript, 0) > 0
| EVAL suspicious = (script AND COALESCE(pages, 0) <= 1) OR extraction_failed OR NOT header_valid
| STATS files = COUNT(*), flagged = COUNT(*) WHERE suspicious BY class
| EVAL flagged_percent = ROUND(100.0 * flagged / files, 1)
```

## 4. Typical size and structure

```esql
FROM pdf-features
| STATS median_size_kb = MEDIAN(pdf_size_kb), median_objects = MEDIAN(obj),
        median_streams = MEDIAN(stream), median_pages = MEDIAN(pages)
  BY class
```
