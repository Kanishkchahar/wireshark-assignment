# Wireshark Assignment

**Name:** _[Your Name Here]_
**Batch:** _[Your Batch Here]_

## Overview
This repository contains my solution to the Wireshark network traffic analysis assignment. The task involved analyzing a provided PCAP capture (`traffic.pcapng`) using Wireshark/tshark to answer 20 questions covering DHCP, ARP, DNS, TCP/UDP, SMB, HTTP, and MAC address/vendor identification.

## Contents
- [`ANSWERS.md`](./ANSWERS.md) — All 20 question answers, with the exact Wireshark/tshark filter used to derive each one.
- `traffic.pcapng` — The original capture file analyzed (add if permitted by your instructor; otherwise omit and reference the provided file).

## Tools Used
- Wireshark / tshark (command-line packet analysis)

## How to Reproduce
Each answer in `ANSWERS.md` includes the exact `tshark` display filter command used, e.g.:
```bash
tshark -r traffic.pcapng -Y "arp" -T fields -e frame.number | wc -l
```
Install Wireshark/tshark and run the same commands against the capture file to verify results.
