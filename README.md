# Xray XHTTP Transparent Proxy

A transparent proxy setup using Xray with VLESS + XHTTP + Reality protocol. This configuration makes your traffic appear as normal HTTPS requests to facebook.com, making it virtually undetectable by deep packet inspection.

## What This Project Does

This project sets up a **transparent proxy gateway** that:
- Intercepts all network traffic from devices on your network
- Encrypts and tunnels it through a VPS using the VLESS protocol
- Camouflages the traffic as legitimate HTTPS requests to facebook.com using REALITY
- Uses XHTTP transport so traffic appears as multiple short-lived API requests instead of a persistent tunnel

**Result**: Your ISP sees encrypted traffic to facebook.com, while the actual destination only sees requests coming from your VPS IP.

## Architecture Overview

```mermaid
flowchart LR
    subgraph home["Your Home Network"]
        device["Device<br/>(Phone/PC/TV)"]
        client["Client Machine<br/>(Transparent Proxy)"]
    end

    subgraph internet["Internet"]
        isp["ISP"]
        vps["VPS Server<br/>(Exit Node)"]
        dest["Destination<br/>(google.com)"]
    end

    device -->|"Gateway set to<br/>client IP"| client
    client -->|"Encrypted VLESS+Reality<br/>(looks like facebook.com)"| isp
    isp -->|"Normal HTTPS traffic"| vps
    vps -->|"Direct connection"| dest
```

## How It Works

```mermaid
sequenceDiagram
    participant D as Device
    participant C as Client (TPROXY)
    participant I as ISP
    participant V as VPS
    participant G as google.com

    D->>C: Request google.com
    Note over C: nftables intercepts packet<br/>Xray encrypts with VLESS+Reality
    C->>I: Encrypted HTTPS to "facebook.com"
    Note over I: Sees normal HTTPS traffic<br/>SNI shows facebook.com
    I->>V: Forward encrypted traffic
    Note over V: Xray decrypts<br/>Creates new connection
    V->>G: Request google.com
    G->>V: Response
    V->>C: Encrypted response
    C->>D: Decrypted response
```

## What Each Party Sees

| Party | What They See |
|-------|---------------|
| Your ISP | Encrypted HTTPS traffic to facebook.com |
| Network observers | Normal TLS 1.3 traffic |
| VPS provider | Connections to various websites |
| Destination website | Requests from your VPS IP |
| Your real IP | Hidden from all destinations |

## Requirements

### Server (VPS)
- Linux VPS with public IP (any provider: Hetzner, DigitalOcean, Vultr, etc.)
- Port 443 open
- Xray installed

### Client (Transparent Proxy Gateway)
- Linux machine on your local network (can be a VM, LXC container, or physical machine)
- Debian 12+ or Ubuntu 22.04+ recommended
- Static IP on your LAN
- Privileged access (for nftables TPROXY)

## Quick Start

### 1. Generate Credentials

On any machine with Xray installed, generate your keys:

```bash
# Generate UUID for authentication
xray uuid
# Example output: a1b2c3d4-e5f6-7890-abcd-ef1234567890

# Generate Reality key pair
xray x25519
# Example output:
# Private key: aBcDeFgHiJkLmNoPqRsTuVwXyZ1234567890ABCDEFG
# Public key: XyZ1234567890ABCDEFGaBcDeFgHiJkLmNoPqRsTuVw
```

Save these values - you'll need them for both server and client configuration.

### 2. Set Up the Server (VPS)

SSH into your VPS and install Xray:

```bash
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install
```

Copy `server/config.json` to `/usr/local/etc/xray/config.json` and replace the placeholders:

| Placeholder | Replace With |
|-------------|--------------|
| `YOUR_UUID` | UUID from step 1 |
| `YOUR_PRIVATE_KEY` | Private key from step 1 |
| `YOUR_SHORT_ID` | Any 1-16 character hex string (e.g., `abcd1234`) |

Start Xray:

```bash
systemctl enable xray
systemctl start xray
```

### 3. Set Up the Client (Transparent Proxy)

#### Option A: Proxmox LXC Container (Recommended)

Create a privileged LXC container:

```bash
pct create 103 local:vztmpl/debian-13-standard_13.0-1_amd64.tar.zst \
  --hostname tproxy \
  --memory 512 \
  --swap 256 \
  --cores 1 \
  --rootfs local-lvm:4 \
  --net0 name=eth0,bridge=vmbr0,ip=YOUR_CLIENT_IP/24,gw=YOUR_GATEWAY_IP \
  --unprivileged 0 \
  --features nesting=1

pct start 103
pct enter 103
```

#### Option B: Any Debian/Ubuntu Machine

Ensure you have root access and a static IP configured.

#### Install Dependencies

```bash
apt update
apt install -y curl nftables

# Install Xray
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install
```

#### Configure Kernel Parameters

Create `/etc/sysctl.d/99-tproxy.conf`:

```bash
cat > /etc/sysctl.d/99-tproxy.conf << 'EOF'
net.ipv4.ip_forward=1
net.ipv4.conf.all.rp_filter=0
net.ipv4.conf.eth0.rp_filter=0
EOF

sysctl -p /etc/sysctl.d/99-tproxy.conf
```

#### Configure nftables

Create the nftables rules directory and file:

```bash
mkdir -p /etc/nftables.d
```

Copy `client/tproxy/xray.nft` to `/etc/nftables.d/xray.nft`.

Add the include to `/etc/nftables.conf`:

```bash
echo 'include "/etc/nftables.d/xray.nft"' >> /etc/nftables.conf
```

#### Configure Xray

Copy `client/tproxy/config.json` to `/usr/local/etc/xray/config.json` and replace the placeholders:

| Placeholder | Replace With |
|-------------|--------------|
| `YOUR_CLIENT_IP` | IP address of this client machine |
| `YOUR_VPS_IP` | Public IP of your VPS |
| `YOUR_UUID` | Same UUID as server |
| `YOUR_PUBLIC_KEY` | Public key from step 1 |
| `YOUR_SHORT_ID` | Same short ID as server |

#### Set Up Policy Routing

Copy `client/tproxy/tproxy-routing.service` to `/etc/systemd/system/tproxy-routing.service`.

#### Start Services

```bash
systemctl daemon-reload
systemctl enable nftables tproxy-routing xray
systemctl start nftables tproxy-routing xray
```

### 4. Configure Devices

On any device you want to proxy, change the network settings:

| Setting | Value |
|---------|-------|
| Gateway | IP of your client machine |
| DNS | IP of your client machine |

The device doesn't need any proxy configuration - it will think the client machine is just a router.

### 5. Verify It Works

On a proxied device, check your public IP:

```bash
curl https://ipinfo.io
```

You should see your VPS IP, not your home IP.

## Project Structure

```
.
├── server/
│   └── config.json          # VPS Xray configuration
└── client/
    └── tproxy/
        ├── config.json              # Client Xray configuration
        ├── xray.nft                 # nftables TPROXY rules
        ├── tproxy-routing.service   # systemd service for policy routing
        └── 99-tproxy.conf           # sysctl kernel parameters
```

## Configuration Reference

### Server Config (`server/config.json`)

The server listens on port 443 and accepts VLESS connections with Reality TLS:

- **Inbound**: VLESS + XHTTP + Reality on port 443
- **Outbound**: Freedom (direct to internet)
- **Path**: `/api/v1` (must match client)

### Client Config (`client/tproxy/config.json`)

The client intercepts all traffic and forwards it to the server:

- **Inbound 1**: dokodemo-door with TPROXY on port 12345
- **Inbound 2**: DNS forwarder on port 53
- **Outbound**: VLESS + XHTTP + Reality to VPS
- **Routing**: Private IPs go direct, everything else through proxy

### nftables Rules (`client/tproxy/xray.nft`)

The rules intercept traffic and redirect to Xray:

- Skip packets marked 255 (from Xray itself, prevents loops)
- Skip private IP ranges (LAN traffic goes direct)
- Redirect TCP/UDP to port 12345 (Xray)
- Mark redirected packets for policy routing

## Troubleshooting

### Check Xray Status

```bash
systemctl status xray
journalctl -u xray -f
```

### Check nftables Rules

```bash
nft list table ip xray
```

### Check Policy Routing

```bash
ip rule list
# Should show: fwmark 0x1 lookup 100

ip route list table 100
# Should show: local default dev lo
```

### Check Xray is Listening

```bash
ss -tlnp | grep 12345
```

### Test Connectivity

From the client machine:

```bash
curl https://ipinfo.io
```

Should return your VPS IP.

## Understanding TPROXY

TPROXY (Transparent Proxy) intercepts traffic at the network level without requiring clients to configure proxy settings.

```mermaid
flowchart TB
    subgraph client["Client Machine"]
        eth0["eth0 (Network Interface)"]
        nft["nftables<br/>TPROXY Rules"]
        xray["Xray<br/>Port 12345"]
        routing["Policy Routing<br/>Table 100"]
    end

    packet["Incoming Packet<br/>to google.com"] --> eth0
    eth0 --> nft
    nft -->|"Mark packet = 1<br/>TPROXY to :12345"| routing
    routing -->|"fwmark 1 → table 100<br/>local 0.0.0.0/0"| xray
    xray -->|"Mark = 255<br/>(bypasses nftables)"| eth0
    eth0 -->|"To VPS"| out["Internet"]
```

**Why TPROXY instead of NAT?**
- Works with both TCP and UDP
- No connection tracking overhead
- Preserves source IP locally (useful for logging)

## Security Considerations

- Keep your private key secure - never commit it to git
- Use strong, random short IDs
- The server should only be accessible via the configured port
- Consider firewall rules on the VPS to restrict access

## Why XHTTP?

Traditional proxy protocols maintain persistent connections that are easy to detect. XHTTP:

- Makes traffic appear as multiple short-lived HTTPS API requests
- Mimics typical REST API traffic patterns
- Harder to fingerprint and block
- Better performance for bursty traffic patterns

## License

MIT
