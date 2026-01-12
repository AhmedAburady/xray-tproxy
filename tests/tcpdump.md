# tcpdump Commands for Debugging

Capture traffic on the transparent proxy client for debugging and analysis.

---

## Verify What ISP Sees (Outbound to VPS)

**Capture only traffic going to VPS (what ISP sees):**
```bash
tcpdump -i eth0 host YOUR_VPS_IP -w /tmp/outbound.pcap
```

This shows the encrypted VLESS+Reality tunnel. You should see:
- SNI: `www.facebook.com` (Reality camouflage)
- NOT the real destinations

---

## Basic Captures (Local Traffic Before Encryption)

**Capture all traffic from a specific device:**
```bash
tcpdump -i eth0 host DEVICE_IP -w /tmp/device.pcap
```

**Capture only traffic hitting tproxy port (12345):**
```bash
tcpdump -i eth0 port 12345 -w /tmp/tproxy.pcap
```

**Capture DNS queries (port 53):**
```bash
tcpdump -i eth0 port 53 -w /tmp/dns.pcap
```

**Capture from specific device, show live output (no file):**
```bash
tcpdump -i eth0 host DEVICE_IP -n -v
```

**Capture HTTP/HTTPS from a device:**
```bash
tcpdump -i eth0 host DEVICE_IP and port 443 -w /tmp/https.pcap
```

**Capture everything except SSH (so you don't capture your own session):**
```bash
tcpdump -i eth0 not port 22 -w /tmp/all.pcap
```

---

## Useful Flags

| Flag | Meaning |
|------|---------|
| `-i eth0` | Interface to capture on |
| `-w file.pcap` | Write to file (for Wireshark) |
| `-n` | Don't resolve hostnames |
| `-v` / `-vv` | Verbose output |
| `-c 100` | Stop after 100 packets |
| `-s 0` | Capture full packets (no truncation) |

---

## Copy pcap to Local Machine

```bash
scp root@CLIENT_IP:/tmp/device.pcap .
```

Then open in Wireshark for analysis.
