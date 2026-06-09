# Komari Agent — Fix Version

> Fork of [komari-monitor/komari-agent](https://github.com/komari-monitor/komari-agent) — `install.sh` preserved as-is for reference.

## Overview

This repository contains the archived `install.sh` from the original Komari Agent project, kept unmodified for reference and reproducibility.

Komari Agent is a server monitoring agent that reports system metrics (CPU, memory, disk, network, GPU) to a remote panel via WebSocket. It supports:

- Real-time system monitoring
- Web SSH / remote terminal access
- Auto-update mechanism
- Cross-platform (Linux, macOS, FreeBSD, Windows)
- Multi-init support (systemd, OpenRC, procd, launchd, upstart)

---

## 🚀 Quick Copy

> **⚠️ Configure these before running:**
> - `-e` → your panel WebSocket endpoint
> - `--auto-discovery` → your auto-discovery key (generated in panel settings)

```bash
bash <(curl -sL https://raw.githubusercontent.com/komari-monitor/komari-agent/refs/heads/main/install.sh) \
  -e https://your.domain.com \
  --auto-discovery yourdiscoverykey \
  --disable-web-ssh \
  --disable-auto-update \
  --interval 5 \
  --max-retries 5 \
  --reconnect-interval 10 \
  --info-report-interval 15 \
  --install-version 1.2.0 \
  --month-rotate 1
```

---

## `install.sh` Parameters

The `install.sh` script handles downloading, installing, and configuring the agent as a system service.

| Flag | Default | Description |
|------|---------|-------------|
| `--install-dir <path>` | `/opt/komari` (Linux) / `/usr/local/komari` (macOS) | Installation directory for the agent binary |
| `--install-service-name <name>` | `komari-agent` | Custom systemd/init service name |
| `--install-ghproxy <url>` | _(none — direct)_ | GitHub release download proxy URL (e.g. `https://ghproxy.com`) |
| `--install-version <ver>` | `latest` | Specific agent version tag to install (e.g. `1.2.12`) |

**Any other arguments** are passed through to the `komari-agent` binary directly (see Agent Parameters below).

### Example

```bash
# Install version 1.2.11 with custom directory and proxy
curl -fsSL https://raw.githubusercontent.com/deedeenoone/komari-agent-fix-version/main/install.sh \
  | bash -s -- \
    --install-dir /opt/my-agent \
    --install-service-name my-agent \
    --install-version 1.2.11 \
    --install-ghproxy https://ghproxy.com \
    --endpoint wss://panel.example.com \
    --token my-secret-token
```

---

## Agent Runtime Parameters

These are flags accepted by the `komari-agent` binary itself (defined in `cmd/flags/flag.go` and `cmd/root.go`).

### Required Flags

| Flag | Env Variable | Description |
|------|-------------|-------------|
| `-t`, `--token <str>` | `AGENT_TOKEN` | **API token** for authenticating with the panel |
| `-e`, `--endpoint <str>` | `AGENT_ENDPOINT` | **WebSocket endpoint** URL of the monitoring panel |

### Connection & Retry

| Flag | Env Variable | Default | Description |
|------|-------------|---------|-------------|
| `-i`, `--interval <float>` | `AGENT_INTERVAL` | `1.0` | Data collection interval in seconds |
| `-r`, `--max-retries <int>` | `AGENT_MAX_RETRIES` | `3` | Maximum connection retry count |
| `-c`, `--reconnect-interval <int>` | `AGENT_RECONNECT_INTERVAL` | `5` | Reconnect interval in seconds |
| `--info-report-interval <int>` | `AGENT_INFO_REPORT_INTERVAL` | `5` | Basic info report interval in minutes |
| `--protocol-version <int>` | `AGENT_PROTOCOL_VERSION` | `2` | Report protocol version (`1` or `2`) |
| `--disable-compression` | `AGENT_DISABLE_COMPRESSION` | `false` | Disable v2 gzip/permessage-deflate compression |
| `-u`, `--ignore-unsafe-cert` | `AGENT_IGNORE_UNSAFE_CERT` | `false` | Skip TLS certificate validation |

### Network Interface Filtering

| Flag | Env Variable | Default | Description |
|------|-------------|---------|-------------|
| `--include-nics <str>` | `AGENT_INCLUDE_NICS` | _(all)_ | Comma-separated list of NICs to monitor (supports wildcard) |
| `--exclude-nics <str>` | `AGENT_EXCLUDE_NICS` | _(none)_ | Comma-separated list of NICs to exclude (supports wildcard) |
| `--get-ip-addr-from-nic` | `AGENT_GET_IP_ADDR_FROM_NIC` | `false` | Derive IP address from the monitored network interface |

### Disk & Mountpoint

| Flag | Env Variable | Default | Description |
|------|-------------|---------|-------------|
| `--include-mountpoint <str>` | `AGENT_INCLUDE_MOUNTPOINTS` | _(all)_ | Semicolon-separated mount points to monitor for disk stats |

### Network Traffic Statistics

| Flag | Env Variable | Default | Description |
|------|-------------|---------|-------------|
| `--month-rotate <int>` | `AGENT_MONTH_ROTATE` | `0` | Day of month for traffic counter reset (`0` = disabled) |

### Memory Reporting

| Flag | Env Variable | Default | Description |
|------|-------------|---------|-------------|
| `--memory-include-cache` | `AGENT_MEMORY_INCLUDE_CACHE` | `false` | Include cache/buffer in memory usage report |
| `--memory-exclude-bcf` | `AGENT_MEMORY_REPORT_RAW_USED` | `false` | Use `Used = Total - Free - Buffers - Cached` calculation |

### Custom IP / DNS

| Flag | Env Variable | Default | Description |
|------|-------------|---------|-------------|
| `--custom-ipv4 <addr>` | `AGENT_CUSTOM_IPV4` | _(auto)_ | Override reported IPv4 address |
| `--custom-ipv6 <addr>` | `AGENT_CUSTOM_IPV6` | _(auto)_ | Override reported IPv6 address |
| `--custom-dns <server>` | `AGENT_CUSTOM_DNS` | _(system)_ | Custom DNS server (e.g. `8.8.8.8`, `114.114.114.114`) |

### GPU Monitoring

| Flag | Env Variable | Default | Description |
|------|-------------|---------|-------------|
| `--gpu` | `AGENT_ENABLE_GPU` | `false` | Enable detailed GPU monitoring (usage, memory, multi-GPU) |

### Web SSH & Features

| Flag | Env Variable | Default | Description |
|------|-------------|---------|-------------|
| `--disable-web-ssh` | `AGENT_DISABLE_WEB_SSH` | `false` | Disable remote control (Web SSH & RCE) |
| `--disable-auto-update` | `AGENT_DISABLE_AUTO_UPDATE` | `false` | Disable automatic agent updates |

### Auto-Discovery

| Flag | Env Variable | Default | Description |
|------|-------------|---------|-------------|
| `--auto-discovery <key>` | `AGENT_AUTO_DISCOVERY_KEY` | _(none)_ | Auto-discovery key for panel registration |

### Cloudflare Access

| Flag | Env Variable | Default | Description |
|------|-------------|---------|-------------|
| `--cf-access-client-id <str>` | `AGENT_CF_ACCESS_CLIENT_ID` | _(none)_ | Cloudflare Access Client ID |
| `--cf-access-client-secret <str>` | `AGENT_CF_ACCESS_CLIENT_SECRET` | _(none)_ | Cloudflare Access Client Secret |

### Configuration File

| Flag | Env Variable | Default | Description |
|------|-------------|---------|-------------|
| `--config <path>` | `AGENT_CONFIG_FILE` | _(none)_ | Path to JSON configuration file |

### Container / Misc

| Flag | Env Variable | Default | Description |
|------|-------------|---------|-------------|
| _(flag not exposed)_ | `HOST_PROC` | _(none)_ | Mount point for host `/proc` in container environments |

### Deprecated Flags

| Flag | Status | Replacement |
|------|--------|-------------|
| `--autoUpdate` | Deprecated since v0.0.9 | `--disable-auto-update` |
| `--memory-mode-available` | Deprecated since v1.0.70 | `--memory-include-cache` |

---

## Configuration via Environment Variables

Every parameter can also be set via environment variables (see table above). Environment variables take precedence over flag defaults but are overridden by JSON config file values if `--config` is used.

```bash
export AGENT_TOKEN="my-token"
export AGENT_ENDPOINT="wss://panel.example.com"
export AGENT_INTERVAL=2.0
export AGENT_INCLUDE_NICS="eth0,eth1"
export AGENT_MONTH_ROTATE=1
./komari-agent
```

## Configuration via JSON File

```json
{
  "token": "my-token",
  "endpoint": "wss://panel.example.com",
  "interval": 2.0,
  "include_nics": "eth0,eth1",
  "month_rotate": 1,
  "disable_web_ssh": true,
  "enable_gpu": true
}
```

```bash
./komari-agent --config /path/to/config.json
```

---

## Supported Init Systems

The `install.sh` auto-detects the init system and configures the agent as a service:

| Init System | Platforms | Config File |
|-------------|-----------|-------------|
| **systemd** | Debian, Ubuntu, CentOS, Arch, etc. | `/etc/systemd/system/<name>.service` |
| **OpenRC** | Alpine Linux | `/etc/init.d/<name>` |
| **procd** | OpenWrt, LEDE | `/etc/init.d/<name>` |
| **launchd** | macOS | `/Library/LaunchDaemons/com.komari.<name>.plist` (system) / `~/Library/LaunchAgents/...` (user) |
| **upstart** | Older Ubuntu (< 15.04) | `/etc/init/<name>.conf` |
| **SysV init** | Legacy Linux | `/etc/init.d/<name>` |

---

## Supported Architectures

| Architecture | `uname -m` | OS Support |
|-------------|------------|------------|
| amd64 | `x86_64` | linux, darwin, freebsd, windows |
| arm64 | `aarch64` / `arm64` | linux, darwin, freebsd, windows |
| 386 | `i386` / `i686` | linux, freebsd, windows |
| arm | `armv7*` / `armv6*` | linux, freebsd |

---

## Quick Start

### 1-Click Install (default)

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/deedeenoone/komari-agent-fix-version/main/install.sh) -t YOUR_TOKEN -e wss://YOUR_PANEL/ws
```

### Install with custom settings

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/deedeenoone/komari-agent-fix-version/main/install.sh) \
  --install-dir /opt/komari \
  --install-service-name komari \
  --install-version 1.2.11 \
  --install-ghproxy https://ghproxy.com \
  -t YOUR_TOKEN \
  -e wss://YOUR_PANEL/ws \
  --interval 5 \
  --disable-web-ssh
```

### Install on macOS

```bash
bash <(curl -fsSL ...) -t TOKEN -e wss://panel/ws
```

Installs to `/usr/local/komari` by default (or `~/.komari` if `/usr/local` is not writable).

---
