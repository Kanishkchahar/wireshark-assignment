# Wireshark Assignment – Network Traffic Analysis

For this assignment I was given a packet capture file, `traffic.pcapng`, and asked to answer 20 questions about it. Rather than clicking through the Wireshark GUI, I used `tshark` (Wireshark's command-line tool) so I could run precise filters and get exact counts — but everything below can be reproduced just as easily in the GUI by typing the same filter into the display filter bar.

The capture itself is fairly large — about 26,450 packets spanning roughly 5 minutes and 48 seconds of traffic — and includes a real mix of stuff you'd see on an ordinary corporate LAN: DHCP, ARP, DNS lookups, SMB/NetBIOS chatter, some LDAP, a bunch of TLS, and general web browsing.

---

## E1. How many DHCP messages are there?

Filtering on `dhcp or bootp` gives **5 packets**. That's a pretty small number for a whole capture, which makes sense — DHCP only fires when a device is actually requesting or renewing a lease, not continuously. (Side note: there's also a separate chunk of 39 DHCPv6 packets in here, but those are a different protocol from classic DHCP/BOOTP, so I didn't lump them in.)

```
tshark -r traffic.pcapng -Y "dhcp or bootp" -T fields -e frame.number | wc -l
```

## E2. How many ARP messages?

**680 packets.** Filter: `arp`.

## E3. Which IP address accessed baidu.com?

This one took a bit more digging than I expected. If you just filter on DNS queries containing "baidu," you'll see *two* IPs asking for baidu.com subdomains — `10.103.0.20` and `10.103.51.159`. At first glance either could be "the answer."

But looking closer, `10.103.0.20` is also carrying on a whole LDAP conversation, which is a strong hint it's the domain controller / internal DNS server for the network, not someone's workstation. When I checked which IP actually opened HTTP connections and TLS sessions to baidu's servers (using the `http.host` field and the TLS SNI field), only one IP shows up as the client:

**10.103.51.159**

```
tshark -r traffic.pcapng -Y "http.host contains \"baidu\"" -T fields -e ip.src -e http.host
tshark -r traffic.pcapng -Y "tls.handshake.extensions_server_name contains \"baidu\"" -T fields -e ip.src -e tls.handshake.extensions_server_name
```

## E4. How many packets did 10.103.0.20 send?

**469 packets**, filtering on `ip.src==10.103.0.20`.

## E5. How many UDP packets?

**9,102 packets**. Filter: `udp`.

## E6. How many SMB packets?

**518 packets**. Filter: `smb`.

## E7. How many packets were sent to 10.103.0.20?

**547 packets**, using `ip.dst==10.103.0.20` (i.e., packets where that address is the destination).

## E8. If you isolate just IPv4 traffic, how many packets is that?

**24,906 packets**. Filter: `ip`. (Everything else in the capture is ARP, IPv6, or Layer 2 stuff like STP/CDP.)

## E9. Look at the last SMB packet — what's the source IP?

Sorting SMB traffic by frame number and grabbing the last one, it's frame #26452 — a "SAM LOGON request from client" broadcast out to 10.103.255.255. The source is **10.103.50.202**.

## E10. What's the MAC address for 151.139.128.14?

**00:1c:7f:6c:96:3f**. Worth flagging: 151.139.128.14 is an external, internet-hosted address, so this MAC isn't actually that server's NIC — it's the MAC of whatever sits on the edge of the local network (the gateway/firewall) that all outbound traffic passes through on its way out.

## E11 & E12. Packet 416 — protocol and destination?

Jumping straight to frame 416: it's a **DNS** packet, headed to **10.103.0.20** (the internal DNS server we identified back in E3).

## E13 & E14. First HTTP packet — source IP and source port?

The first packet tagged as HTTP in the capture is frame #19007, an OCSP certificate-check request (`GET http://ocsp.comodoca.com/...`) heading out to 151.139.128.14. Its source is **10.103.51.159**, from **port 64079**.

## E15. How long is the capture?

**348.11 seconds** (348.109916s to be exact) — a bit under 6 minutes, per `capinfos`.

## E16. How many NBNS packets?

**963 packets**. Filter: `nbns`. NBNS (NetBIOS Name Service) shows up a lot here, which fits with the overall Windows-domain flavor of this network (SMB, LDAP, NBNS all point to a Windows environment).

## E17. How many TCP packets have source port 443?

**7,275 packets**.

## E18. How many TCP packets were sent to destination port 443?

**5,966 packets**. Interesting that this doesn't match E17 exactly — that's normal, since it just reflects the mix of client-initiated vs. server-response packets captured at this particular point on the network.

## E19. How many packets were sent to 204.79.197.200?

**116 packets**.

## E20. What's the MAC address for 204.79.197.200, and who makes it?

Same story as E10: **00:1c:7f:6c:96:3f**, the local gateway's MAC rather than the remote server's, since 204.79.197.200 is also an external address. Looking up the OUI (`00:1C:7F`), it's registered to **Check Point Software Technologies** — so the network's edge device is most likely a Check Point firewall/security gateway.

---

## Quick Reference Table

| # | Question | Answer |
|---|---|---|
| E1 | DHCP messages | 5 |
| E2 | ARP messages | 680 |
| E3 | IP that accessed baidu.com | 10.103.51.159 |
| E4 | Packets sent by 10.103.0.20 | 469 |
| E5 | UDP packets | 9,102 |
| E6 | SMB packets | 518 |
| E7 | Packets sent to 10.103.0.20 | 547 |
| E8 | IPv4 packets | 24,906 |
| E9 | Source IP of last SMB packet | 10.103.50.202 |
| E10 | MAC of 151.139.128.14 | 00:1c:7f:6c:96:3f |
| E11 | Protocol of packet 416 | DNS |
| E12 | Destination IP of packet 416 | 10.103.0.20 |
| E13 | Source IP of first HTTP packet | 10.103.51.159 |
| E14 | Source port of first HTTP packet | 64079 |
| E15 | Capture duration | 348.11 seconds |
| E16 | NBNS packets | 963 |
| E17 | TCP packets, src port 443 | 7,275 |
| E18 | TCP packets, dst port 443 | 5,966 |
| E19 | Packets sent to 204.79.197.200 | 116 |
| E20 | MAC of 204.79.197.200 / vendor | 00:1c:7f:6c:96:3f / Check Point Software Technologies |

---

*All figures above were generated with `tshark -r traffic.pcapng ...` using the display filters shown inline. Anyone re-running these against the same capture file should get identical numbers.*
