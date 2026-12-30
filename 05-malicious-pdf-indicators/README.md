# 05 · Malicious PDF Indicators

**Finds which features of a PDF file point to malware, using 8,026 labelled files in Elasticsearch.**

Each file is described by its structure, for example the number of pages, scripts and automatic
actions. No PDF is opened or run.

## What it found

| Sign | Malicious files (3,558) | Clean files (4,468) | Useful? |
|---|---|---|---|
| **JavaScript that runs when the file opens** | 40.3% | 0.2% (8 files) | **Strongest sign** |
| Contains JavaScript | 64.3% | 6.8% | Yes |
| Structure could not be read | 43.1% | 0.8% | Yes |
| Header is not a valid PDF header | 20.5% | 0.7% | Yes |
| XFA form | 7.0% | 2 files | Yes, but rare |
| Embedded file | 10.4% | 8.3% | No |
| Additional actions | 4.6% | 5.1% | No |
| Form fields | 16.6% | 41.2% | No, more common in clean files |

Malicious files are also smaller and simpler: a median of 13 KB, 9 objects and 1 page, against 76 KB, 47
objects and 2 pages.

**A simple triage rule catches 81.7% of the malicious files and wrongly flags 2.1% of the clean ones.** It
flags a file when it contains JavaScript and has at most one page, when its structure cannot be read, or
when its header is not valid.

Closest MITRE ATT&CK technique: T1204.002 User Execution: Malicious File.

## How it works

```mermaid
flowchart LR
  C[Feature table<br/>CSV] --> L[Logstash<br/>clean and type]
  L --> E[(pdf-features)]
  E --> Q[ES&#124;QL queries]
```

All queries are in [`detections.md`](queries/detections.md).

## First charts

These come from the first import, before the numbers were cleaned.

![PDF header versions by class](evidence/pdf-header-by-class.png)

A valid file starts with `%PDF-` and a version number. The value `a` in the malicious column is not a
PDF version: 482 malicious files have it instead of a readable header.

![JBIG2 image counts by class](evidence/jbig2-values-by-class.png)

The tallest bar is `-1`, which means "could not be read" and is not a count. The legend also shows a third
class called `Class`: the CSV header row, imported as if it were a PDF.

## Problems solved

| Symptom | Cause | Fix |
|---|---|---|
| 8,027 records for 8,026 files | `skip_header` only skips a row identical to the configured column names, and those used `_` where the file has spaces | Drop the header row explicitly |
| Kibana could only count, not average | Numbers were stored as text | Set the field types before importing |
| `-1` pulled the averages down | The extractor writes `-1` when it cannot read a value | Remove it and set `extraction_failed` |

## Known problems

- 224 malicious files contain values such as `1(1)`, which the import treats as unreadable. This makes
  the JavaScript count too low (2,289, where the source has 2,340) and the unreadable count too high.
  In this format the number in brackets marks a disguised name, so it could be a useful sign by itself.
  No clean file has one.
- The rule was built and tested on the same files. Its results on new files are unknown.
- "Could not be read" depends on the extraction tool. Another tool would fail on different files.

## Feature dictionary

Meanings are based on the column names and the PDF format. A count is the number of times the keyword
appears in the file.

| Field | Meaning |
|---|---|
| `file_hash` | Identifies the file, used as the record ID |
| `class` | Malicious or Benign |
| `pdf_size_kb`, `metadata_size` | Size of the file and of its metadata |
| `pages`, `page_no` | Number of pages, and count of the page keyword |
| `title_characters` | Length of the document title |
| `text`, `images` | Whether text was found, and number of images |
| `header` | First characters of the file, normally `%PDF-` and a version |
| `obj`, `endobj` | Objects opened and closed |
| `stream`, `endstream` | Data blocks opened and closed |
| `objstm` | Object streams, which can hide other objects inside compressed data |
| `xref`, `xref_length`, `startxref`, `trailer` | Parts of the table that tells a reader where each object is |
| `js`, `javascript` | JavaScript keywords |
| `open_action` | Something runs when the file opens |
| `aa` | Additional actions, run by events such as turning a page |
| `launch` | Tries to start a program or open a file |
| `embedded_files`, `embedded_file` | Number of attached files, and count of the keyword |
| `acroform`, `xfa` | The two kinds of PDF form |
| `richmedia` | Embedded media such as Flash |
| `jbig2decode` | JBIG2 image compression, abused by past exploits |
| `is_encrypted`, `encrypt` | Whether the file is encrypted, and count of the keyword |
| `colors` | Count of the color keyword |
| `extraction_failed` | Added by the import: at least one value could not be read |
| `header_valid` | Added by the import: the header starts with `%PDF-` and a version number |

## Run it

1. Put the feature table in the path named in [`pdf-features.conf`](pipeline/pdf-features.conf).
2. Run [`1-mapping.console`](pipeline/1-mapping.console) in Kibana Dev Tools.
3. Run Logstash with `pdf-features.conf` as its own pipeline.
4. Use the queries in [`detections.md`](queries/detections.md).

Tested on Elasticsearch, Logstash and Kibana 8.19. Data: see [data sources](../docs/data-sources.md).
