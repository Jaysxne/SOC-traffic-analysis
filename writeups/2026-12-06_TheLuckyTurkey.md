# 2026-12-06 The Lucky Turkey

**Source:** [malware-traffic-analysis.net exercise](https://www.malware-traffic-analysis.net/2026/11/10/index.html)
**Date analyzed:** 2026-12-06
**Malware family:** NetSupport RAT


## Scenario

Working as an analyst at a security operations center (SOC) for a Thanksgiving-themed gambling company, you see alerts for NetSupport RAT on 93.152.209[.]36:443.  Against all odds, you weren't betting on seeing these alerts. But here we are!

You retrieve a packet capture (pcap) of traffic from the associated Windows host to review the activity and verify the alerts.

The characteristics of this environment are:

**LAN segment range**:  10.11.10[.]0/24   (10.11.10[.]0 through 10.11.10[.]255) \
**Domain**:  theluckyturkey[.]com \
**AD environment name**:  THELUCKYTURKEY \
**Active Directory (AD) domain controller**:  10.11.10[.]10 - LUCKYTURKEY-DC \
**LAN segment gateway**:  10.11.10[.]1 \
**LAN segment broadcast address**:  10.11.10[.]255

## Affected host

| Field | Value |
| --- | --- |
| IP address | 10.11.10[.]147 |
| MAC address | 00:12:f0:e5:17:43 |
| Hostname | DESKTOP-50MVI3L |
| User account | edward.winslow |

## Analysis

Walk through the investigation in the order you did it. Include the Wireshark filters and a screenshot for each key finding.

### 1. Finding the infected host IP / MAC Address 

```
ip.addr == 93.152.209.36
```

![IP Filter](../screenshots/2026-12-06/RAT-Traffic-Origin.png)

### 2. Locating infected hostname

```
dhcp and eth.addr == 00:12:f0:e5:17:43
```

![DHCP Request](../screenshots/2026-12-06/DHCP-Hostname.png)

### 3. Locating User Account

```
kerberos.CNameString
```
![Kerberos Request](../screenshots/2026-12-06/Kerberos_Username.png)



## MITRE ATT&CK mapping

| Tactic | Technique | Evidence |
| --- | --- | --- |
| Command and Control | T1219.002 Remote Access Tools: Remote Desktop Software | NetSupport Manager UserAgent |
| Command and Control | T1071.001 Web Protocols | HTTP beaconing every 60s |


## Indicators of compromise

All defanged.

| Type | Value | Notes |
| --- | --- | --- |
| IP/Port | 93.152.209[.]36:443 | C2 server |
| URL | hxxp://93.152.209[.]36/fakeurl.htm | NetSupport Manager POST Location |
| User-Agent | NetSupport Manager/1.3 | Beacon UserAgent

## Recommended actions

1. Isolate the host from the network.
2. Block 93.152.209[.]36 at the firewal and block HTTP POSTs to /fakeurl.htm
3. Reset password for edward.winslow
4. Search the firewall, proxy, and DNS logs for any other host communicating across the C2 channels
5. Reimage the machine, NetSupport RAT may set itself to start with Windows.

## What I learned

- Timestamp deltas are useful in identifying beaconing intervals, however to better mask beaconing traffic, attackers may use random intervals.

- While obtaining the username through Kerberos traffic, I did a deeper dive into the kerberos login flow/traffic. Kerberos logins make their own short lived TCP connection from a seemingly arbitrary login port. The client usually attempts a first request without proof of the password. The Domain Controller responds with "preauth required". The client then follows up with another reqquest with an encrypted timestamp. This second request/response carries the username. I originally made the mistake of trying to follow the 2 request flow by tracking the source port of the first request across the second but the client utilizes a different source port for the second encrypted request. 
