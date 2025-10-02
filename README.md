# Lab 2 – Networking & Packet Capture

**Resolved IP (from dig):**
185.27.134.119

**Active Interface:**
wlan0

**Notes
- Captured traffic to streamhive.42web.io (185.27.134.119) using tcpdump:
  `sudo tcpdump -i wlan0 host 185.27.134.119 -w lab2_streamhive.pcap`
- Generated traffic using: `curl -vk https://streamhive.42web.io/`
- Examined capture in Wireshark. Used display filters: `tcp`, `ip.addr == 185.27.134.119`, `tls`, `tls.handshake.type == 1`, `tls.handshake.type == 11`, `tcp.flags.syn == 1 && tcp.flags.ack == 0`.
- Noted TCP 3-way handshake and TLS 1.3 handshake (ClientHello, ServerHello, Certificate).
- curl reported TLSv1.3 connection and a certificate verify warning: “unable to get local issuer certificate (20)”.

