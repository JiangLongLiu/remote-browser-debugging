# Remote Browser Debugging

> 宿主机远程调试企业内网虚拟机浏览器方案

## Overview / 项目简介

This project provides a comprehensive solution for debugging browsers (Chrome/Edge) running in a Windows 11 virtual machine from a host machine, specifically designed for enterprise VPN environments where the host is on a home WiFi network and the VM is connected to an enterprise VPN.

本项目提供了一套完整的方案，用于在宿主机上远程调试运行在企业内网 Windows 11虚拟机中的浏览器（Chrome/Edge），特别适用于企业 VPN 环境——宿主机连接家庭 WiFi，虚拟机连接企业内网。

## Problem Statement / 问题背景

| Host Machine | VPN VM |
|---|---|
| • Home WiFi (External Network) | • Enterprise VPN (Internal Network) |
| • External Access | • Chrome/Edge Browser |
| • Needs Browser Debugging | • Internal Web Pages |

**Key Requirements / 关键需求**:
1. Host can access VM browser debugging ports (9222/9223)
2. VM's enterprise VPN access must not be affected
3. Low-latency DOM access for Selenium script development
4. EDR compliance (VPN client with built-in antivirus/firewall)

## Solutions / 方案概览

### 方案对比

| Solution | Latency | VPN Intrusion | Compliance | Status |
|---|---|---|---|---|
| Host-Only Dual NIC | Very Low | None | None | ⚠️ EDR Risk |
| NAT Port Forwarding | Low | Medium | Low | ⚠️ Unstable |
| SSH Reverse Tunnel | Medium | None | None | ✅ Plan B |
| Host-Only + EDR White | Very Low | None | Low | ✅ Recommended |
| VM-Local Development | N/A | None | High | ✅ Preferred |

### 推荐方案

#### ✅ Preferred: VM-Local Development (方案 A)

Move the entire Selenium development environment into the VM, use the host only as a remote terminal (VSCode Remote-SSH / RDP).

**优点**:
- Zero new listening ports, zero Chrome command-line modifications
- Highest compliance, can be explained to IT as "VM internal automation testing"
- No routing tampering, no Kill Switch triggers

**缺点**:
- Development experience changes from "native" to "remote" (10-50ms latency)
- IDE indexing runs in VM, requires sufficient VM resources

#### ⚠️ Alternative: SSH Reverse Tunnel (方案 B)

Chrome only listens on `127.0.0.1:9222`, VM actively initiates SSH reverse tunnel to host's Host-Only IP.

**优点**:
- Good development experience (native host Selenium)
- Only one outbound connection from VM

**缺点**:
- Chrome `--remote-debugging-port` parameter may be flagged by EDR
- Requires SSH configuration

## Quick Start / 快速开始

### Prerequisites / 前置条件

- VMware Workstation Pro 17+ (Free for personal use since 2024-05)
- Windows 11 Virtual Machine
- Enterprise VPN Client (AnyConnect / GlobalProtect / etc.)
- Chrome / Edge Browser

### Step 1: Install VMware Workstation Pro

```powershell
# Download from Broadcom Support Portal
# Register Broadcom account → Search "VMware Workstation Pro 17" → Download
# Install with "Virtual Network Editor" checked
```

### Step 2: Add Host-Only NIC to VM

1. Shutdown VM
2. VM Settings → Network Adapter → Add → **Host-Only**
3. Keep original NIC (NAT/Bridge for VPN)
4. Start VM

### Step 3: Configure Static IP

```powershell
# In VM (Win11)
# Control Panel → Network and Internet → Change adapter options
# Set Host-Only NIC to static: 192.168.56.10 / 255.255.255.0
# Leave Gateway and DNS empty (Critical!)
```

### Step 4: Configure Firewall

```powershell
# In VM (Win11) - PowerShell Admin
New-NetFirewallRule -DisplayName "Allow CDP 9222" `
    -Direction Inbound -Protocol TCP -LocalPort 9222 `
    -RemoteAddress "192.168.56.0/24" -Action Allow

New-NetFirewallRule -DisplayName "Allow CDP 9223" `
    -Direction Inbound -Protocol TCP -LocalPort 9223 `
    -RemoteAddress "192.168.56.0/24" -Action Allow
```

### Step 5: Launch Chrome in Debug Mode

```powershell
# In VM (Win11)
chrome.exe --remote-debugging-address=0.0.0.0 `
    --remote-debugging-port=9222 `
    --user-data-dir=C:\chrome-debug
```

### Step 6: Verify Connection

```powershell
# On Host Machine
curl http://192.168.56.10:9222/json/version
# Should return JSON with Chrome version info
```

### Step 7: Connect Selenium

```python
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

options = Options()
options.debugger_address = "192.168.56.10:9222"

driver = webdriver.Chrome(options=options)
driver.get("https://internal-webpage.company.com")
print(driver.title)
```

## Detailed Documentation / 详细文档

- [方案设计.md](./方案设计.md) - Complete design document with all solutions, risk analysis, and verification checklists

## Verification Checklist / 验证清单

Run these checks before deployment:

- [ ] VM `ipconfig` shows both NICs (VPN IP + 192.168.56.10)
- [ ] VM can access enterprise internal web pages (VPN unaffected)
- [ ] Host can `ping 192.168.56.10`
- [ ] VM `netstat -ano | findstr 9222` shows LISTENING
- [ ] Host browser can access `http://192.168.56.10:9222/json/version`
- [ ] Host Selenium script can control VM browser
- [ ] Disconnect/reconnect VPN doesn't affect Host-Only link
- [ ] Internal network machine cannot access `VM-VPN-IP:9222` (Security check)

## Risk Mitigation / 风险应对

### EDR Detection Risks

If your enterprise VPN includes EDR (Endpoint Detection & Response):

1. **Check compliance policy** first
2. **Ask IT department** for EDR whitelist (chrome.exe --remote-debugging-*)
3. **Use Plan A** (VM-local development) if EDR is strict
4. **Test small-scale** for 1 day before full deployment

### VPN Kill Switch

If VPN blocks all non-VPN traffic:

```powershell
# Add static route priority (in VM)
route add 192.168.56.0 mask 255.255.255.0 192.168.56.1 metric 1 -p
```

## Platform Selection / 平台选型

| Platform | Recommendation | Reason |
|---|---|---|
| VMware Workstation Pro | ✅ **Preferred** | Best EDR compatibility, Hyper-V coexistence, free since 2024 |
| VirtualBox | ⚠️ Alternative | Only if VMware is prohibited or GPL required |
| PVE | ❌ Not for laptops | Requires dedicated always-on hardware |

## Security Notes / 安全注意事项

- **Never** disable enterprise VPN or antivirus software
- **Never** export internal cookies to host browser
- **Never** expose debugging ports to enterprise network
- **Always** restrict firewall rules to Host-Only subnet (192.168.56.0/24)
- **Always** verify with IT department before deployment

## Feedback / 反馈

- Open a PR if you have improvements
- Visit [JiangLongLiu](https://github.com/JiangLongLiu) for more projects

## License / 许可证

MIT License
