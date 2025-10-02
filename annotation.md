| # | Packet # | Time | Src IP:Port | Dst IP:Port | Proto | Flags/TLS Type | Seq/Ack | Length | Note |
|---|----------|------|-------------|-------------|-------|----------------|---------|--------|------|
| 1 | 22       | 2025-10-02 19:29:29.134800 | 192.168.59.249:46778 | 185.27.134.119:443 | TCP | SYN | Seq=0 / Ack=0 | 74 | Client SYN — start TCP handshake (client → server) |
| 2 | 24       | 2025-10-02 19:29:29.433929 | 185.27.134.119:443 | 192.168.59.249:46778 | TCP | SYN, ACK | Seq=0 / Ack=1 | 74 | Server SYN/ACK — server responds to SYN |
| 3 | <ACK_PACKET#> | <time> | 192.168.59.249:46778 | 185.27.134.119:443 | TCP | ACK | Seq=1 / Ack=1 | 66 | Client ACK — completes 3-way handshake (replace with actual packet #) |
| 4 | <CH_PACKET#> | <time> | 192.168.59.249:46778 | 185.27.134.119:443 | TLS | ClientHello (type 1) | — | 1368 | ClientHello: SNI=streamhive.42web.io; lists cipher suites & extensions |
| 5 | <SH_PACKET#> | <time> | 185.27.134.119:443 | 192.168.59.249:46778 | TLS | ServerHello (type 2) | — | 1368 | ServerHello: chosen TLS 1.3 ciphersuite and key share |
| 6 | <CERT_PACKET#> | <time> | 185.27.134.119:443 | 192.168.59.249:46778 | TLS | Certificate (type 11) | — | <len> | Server certificate (subject CN=42web.io). Replace with actual packet # and length |

