# SOC-traffic-analysis
Network traffic analysis write-ups from malware-traffic-analysis.net exercises. Each one investigates a real infection pcap in Wireshark, identifies the infected host, user and malware family, and ends with defanged IOCs and a customer-facing summary.


Exercises come from [malware-traffic-analysis.net](https://www.malware-traffic-analysis.net). **Pcaps and malware samples are not included** in this repo. Follow the links to download them from the original site.

## Write-ups

| Date | Exercise | Malware / activity found | Verdict | Write-up |
| --- | --- | --- | --- | --- |
| 2026-12-06 | The Lucky Turkey | TBD | TBD | TBD |
| | | | | |

## Skills practiced

- Wireshark display filters and protocol analysis (HTTP, DNS, TLS, SMB, Kerberos)
- Identifying infected hosts, users and MAC addresses from network traffic
- Tracing infection chains from first contact to command-and-control
- Extracting and defanging indicators of compromise (IOCs)
- Mapping activity to [MITRE ATT&CK](https://attack.mitre.org)
- Writing customer-facing incident summaries

## Tools

Wireshark, tshark, Zeek, VirusTotal, CyberChef

## Repo layout

```
writeups/         one Markdown file per exercise
screenshots/      images referenced in the write-ups
cheatsheet.md     Wireshark filters I use often
```

## Safety note

All indicators are defanged (`hxxp://`, `example[.]com`, `10.0.0[.]5`). Do not visit them.
