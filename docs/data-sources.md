# Data sources

No raw data is committed to this repository. The table shows where each dataset comes from.

| Module | Data | Source |
|---|---|---|
| [01](../01-endpoint-threat-hunting) | Sysmon events from the monitored Windows host | Generated for this project |
| [02](../02-centralized-log-alerting) | `auth.log`, Apache access log, Windows Security log | Generated for this project |
| [03](../03-insider-threat-analytics) | 333,952 access events, 100 employees, 80 resources, 4 offices | Sample dataset, original source and terms unknown |
| [04](../04-dns-tunnel-traffic-analysis) | 759,154 packets from four captures | [CIRA-CIC-DoHBrw-2020](https://www.unb.ca/cic/datasets/dohbrw-2020.html), Canadian Institute for Cybersecurity, University of New Brunswick |
| [05](../05-malicious-pdf-indicators) | Features of 8,026 PDF files | The columns match [CIC-Evasive-PDFMal2022](https://www.unb.ca/cic/datasets/pdfmal-2022.html), and so does the number of benign files (4,468) |
| [06](../06-attack-technique-explorer) | 14,133 attack scenarios | [Cybersecurity Attack and Defence Dataset](https://www.kaggle.com/datasets/tannubarot/cybersecurity-attack-and-defence-dataset), Kaggle |

To repeat an import, download the data from its source, name the files as the Logstash config
expects, and follow the steps in the module README.
