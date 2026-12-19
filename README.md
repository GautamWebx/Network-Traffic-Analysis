# Project 01: Network Traffic Analysis (PCAP Investigation)

## 📌 Objective
Investigate a real-world malicious packet capture (`2026-11-10-traffic-analysis-exercise.pcap`) to identify the compromised host and user, isolate suspicious HTTP/C2 traffic, extract payloads, and verify indicators of compromise (IOCs) using threat intelligence.

## 🛠️ Tools Used
* **Packet Analysis:** Wireshark
* **Artifact Hashing & Triage:** Linux CLI (`file`, `sha256sum`)
* **Threat Intelligence:** VirusTotal (Detection & Sandbox Behavior)

## 🔍 Key Wireshark Filters Used
```text
# 1. Identify infected host name
browser.response_computer_name

# 2. Identify compromised AD user account (excluding machine accounts)
kerberos.cname_string == 1 and !(kerberos.CNameString contains "$")

# 3. Hunt for suspicious HTTP requests and payload downloads
http.request
