# ﹒⟡﹒ Wireshark Lab ﹒⟡﹒

This lab demonstrates how I used **Wireshark** to capture and analyze network traffic.  
Traffic was filtered by protocols like HTTP, DNS, and TCP to study patterns and packet details.

## ﹒⟡﹒ Captures ﹒⟡﹒

### Ꜣ Full Network Capture
<p align="center">
  <img src="Screenshots/capture-overview.png" width="600">
</p>
- ♡ Shows the raw network traffic captured during the lab session.

### Ꜣ HTTP Traffic
<p align="center">
  <img src="Screenshots/http-filter.png" width="600">
</p>
- ♡ Filtered for HTTP packets to observe web requests and responses.

### Ꜣ DNS Queries
<p align="center">
  <img src="Screenshots/dns-filter.png" width="600">
</p>
- ♡ Shows DNS request and response packets from my machine.

### Ꜣ TCP Handshake Packets
<p align="center">
  <img src="Screenshots/tcp-handshake.png" width="600">
</p>
- ♡ Highlights the TCP 3-way handshake packets between client and server.

---

## ﹒⟡﹒ Packet Analysis ﹒⟡﹒

### Ꜣ Packet Details: HTTP Request
<p align="center">
  <img src="Screenshots/http-packet-details.png" width="600">
</p>
- ♡ Expanded packet details showing source/destination IP, protocol, and payload.

### Ꜣ Packet Details: DNS Response
<p align="center">
  <img src="Screenshots/dns-packet-details.png" width="600">
</p>
- ♡ Shows DNS response packets, including queried domain names and resolved IPs.

### Ꜣ Packet Details: TCP SYN/ACK
<p align="center">
  <img src="Screenshots/tcp-syn-ack.png" width="600">
</p>
- ♡ Demonstrates TCP handshake process and flags used in connection setup.

---

## ﹒⟡﹒ Files Included ﹒⟡﹒
- `Capture.pcapng` — Original Wireshark capture file for hands-on exploration.  
- `Analysis.txt` — Exported packet dissections with filtered protocols.  
- `Screenshots/` — Visual representation of captures and analysis.  
