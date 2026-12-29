# Network traffic analysis with Wireshark

I used TShark, the command-line companion to Wireshark, to answer **20 questions** about a supplied packet capture. The capture covers 26,456 packets in 5 minutes and 48 seconds.

[Read the analysis and filters](ANSWERS.md) · [View the capture file](traffic.pcapng)

## Which client visited a site?

Two hosts appeared in the DNS queries for the same domain. To work out which one opened a connection, I compared the DNS results with the source addresses in HTTP requests and TLS handshakes. Only one host appeared as the client in those connections. [Question 3](ANSWERS.md#e3-which-ip-address-accessed-baiducom) shows the evidence.

## Check the counts

From the repository directory, run the following commands with TShark installed. Each matching packet produces one frame number.

```sh
tshark -r traffic.pcapng -Y "dhcp or bootp" -T fields -e frame.number | wc -l
tshark -r traffic.pcapng -Y "arp" -T fields -e frame.number | wc -l
```

| Display filter | Packets | What I counted |
| --- | ---: | --- |
| `dhcp or bootp` | 5 | DHCP and BOOTP messages, excluding DHCPv6 |
| `arp` | 680 | Address resolution traffic |

In Wireshark, open `traffic.pcapng`, apply the same display filters, and compare the displayed packet count with the table.

The [full analysis](ANSWERS.md) also covers SMB, TCP and UDP, frame timing, and MAC address identification.
