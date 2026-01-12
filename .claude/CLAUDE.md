# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Xray transparent proxy configurations using VLESS + XHTTP + Reality protocol. Configurations are **deployed to remote servers, not this local environment**.

## Architecture

- **Server**: VPS running Xray as the exit node
- **Client**: Local machine running transparent proxy (TPROXY) that intercepts all traffic

### Traffic Flow

1. Device sets gateway to the client machine
2. Client intercepts all traffic via nftables TPROXY
3. Xray forwards to VPS via VLESS+XHTTP+Reality
4. VPS forwards to the internet

### Configuration Files

| Location | Role | Description |
|----------|------|-------------|
| `/server/config.json` | VPS entry point | VLESS+XHTTP+Reality inbound on port 443 |
| `/client/tproxy/config.json` | Transparent proxy | dokodemo-door TPROXY (12345), DNS (53) |
| `/client/tproxy/xray.nft` | nftables rules | TPROXY packet interception |
| `/client/tproxy/tproxy-routing.service` | systemd service | Policy routing setup |
| `/client/tproxy/99-tproxy.conf` | sysctl config | Kernel networking parameters |

### Protocols Used

- **VLESS + XHTTP + Reality**: Camouflages traffic as microsoft.com HTTPS API requests
- **XHTTP Transport**: Traffic appears as multiple short-lived HTTPS API requests instead of one persistent tunnel
- **Path**: `/api/v1` (must match on server and client)

## Important Notes

- All placeholder values (YOUR_UUID, YOUR_VPS_IP, etc.) must be replaced with actual values before deployment
- Generate keys using `xray x25519` command
- Generate UUID using `xray uuid` command
