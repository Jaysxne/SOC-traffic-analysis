# YYYY-MM-DD: Exercise name

**Source:** [malware-traffic-analysis.net exercise](https://www.malware-traffic-analysis.net/YYYY/MM/DD/index.html)
**Date analyzed:** YYYY-MM-DD
**Verdict:** True positive / False positive
**Severity:** Low / Medium / High / Critical
**Malware family:** Name (or "Unknown")

## Executive summary

Two or three sentences for the customer, no jargon. What happened, which machine and user were affected, and how serious it is.

> Example: On Dec 5, a Windows workstation used by jsmith was infected with an information stealer after the user downloaded a fake software installer. The malware sent data to an attacker-controlled server. Credentials stored in the browser on that machine should be treated as stolen.

## Scenario

What the exercise gave you: the network range, domain name, and the question you were asked to answer.

## Affected host

| Field | Value |
| --- | --- |
| IP address | 10.0.0[.]101 |
| MAC address | 00:11:22:33:44:55 |
| Hostname | DESKTOP-XXXX |
| User account | jsmith |

How I found each one: filter or protocol used (for example DHCP for hostname and MAC, Kerberos for the user account).

## Timeline (UTC)

| Time | Event | Evidence |
| --- | --- | --- |
| 14:02:11 | User visits compromised site | HTTP GET to hxxp://example[.]com |
| 14:02:45 | Payload downloaded | 200 OK, `application/zip`, 2.1 MB |
| 14:03:10 | First C2 check-in | TLS to 203.0.113[.]10:443 |

## Analysis

Walk through the investigation in the order you did it. Include the Wireshark filters and a screenshot for each key finding.

### 1. Finding the infected host

```
dhcp or nbns
```

![DHCP request](../screenshots/YYYY-MM-DD-dhcp.png)

### 2. Initial infection

```
http.request or tls.handshake.type == 1
```

### 3. Command-and-control traffic

What made it suspicious: unusual port, beaconing interval, self-signed certificate, odd User-Agent, etc.

## MITRE ATT&CK mapping

| Tactic | Technique | Evidence |
| --- | --- | --- |
| Initial Access | T1189 Drive-by Compromise | Redirect from compromised site |
| Command and Control | T1071.001 Web Protocols | HTTPS beaconing every 60 s |
| Exfiltration | T1041 Exfiltration Over C2 Channel | Large POST to C2 |

## Indicators of compromise

All defanged.

| Type | Value | Notes |
| --- | --- | --- |
| Domain | bad-domain[.]com | Payload host |
| IP | 203.0.113[.]10 | C2 server |
| URL | hxxps://bad-domain[.]com/download.zip | Initial download |
| SHA256 | `abc123...` | Downloaded payload ([VirusTotal](https://www.virustotal.com)) |

## Recommended actions

1. Isolate the host from the network.
2. Reset passwords for the affected user, including any saved in the browser.
3. Block the IOCs above at the firewall and web proxy.
4. Reimage the machine.
5. Search other hosts for connections to the same IOCs.

## What I learned

One or two lines on a new filter, technique or mistake you'll avoid next time. This is the part interviewers like to ask about.
