# 通过命令获取 IP 参考

本文档提供在不同操作系统中通过命令行获取 IP 地址的方法，适用于 D-NET 配置和网络调试场景。

## 脚本类型说明

- **Windows**：使用 PowerShell 脚本
- **Linux / MacOS**：使用 Bash 脚本

---

## Linux 系统

### 获取指定网卡的 IPv6 地址

获取网卡 `eth1` 的 IPv6 地址：

```bash
ip -6 addr show eth1
```

**获取指定网卡的所有 IPv6 地址（仅地址部分）：**

```bash
ip -6 addr show eth1 | grep inet6 | awk '{print $2}' | cut -d'/' -f1
```

### 获取指定网卡的 IPv4 地址

获取网卡 `eth0` 的 IPv4 地址：

```bash
ip -4 addr show eth0 | grep inet | awk '{print $2}' | cut -d'/' -f1
```

### 获取纯公网 IPv6 地址

过滤掉本地回环地址（`::1`）和链路本地地址（`fe80::`）：

```bash
ip -6 addr | grep inet6 | awk -F '[ \t]+|/' '$3 == "::1" { next;} $3 ~ /^fe80::/ { next;} /inet6/ {print $3}'
```

**简化版（推荐）：**

```bash
ip -6 addr show scope global | grep inet6 | awk '{print $2}' | cut -d'/' -f1
```

### 获取默认网关的 IPv6 地址

```bash
ip -6 route | grep default | awk '{print $3}'
```

### 获取局域网中其他设备的 IPv6 地址

适用于支持 EUI-64 的设备（IPv6 后半部分包含 `ff:fe`）：

```bash
ip -6 route | awk '{print $1}' | awk '/240:?/' | awk -F::/ '{print $1 ":suffix_of_other_mac"}'
```

**说明：** 将 `suffix_of_other_mac` 替换为目标设备 MAC 地址的 EUI-64 后缀。

### 获取所有网卡名称

```bash
ip link show | grep -E '^[0-9]+:' | awk -F': ' '{print $2}'
```

或使用：

```bash
ls /sys/class/net
```

---

## MacOS 系统

### 获取指定网卡的 IPv6 地址

获取网卡 `en0` 的 IPv6 地址：

```bash
ifconfig en0 | grep inet6 | awk '{print $2}'
```

### 获取指定网卡的 IPv4 地址

获取网卡 `en0` 的 IPv4 地址：

```bash
ifconfig en0 | grep "inet " | grep -v 127.0.0.1 | awk '{print $2}'
```

### 获取纯公网 IPv6 地址

过滤掉本地回环地址和链路本地地址：

```bash
ifconfig | grep inet6 | awk -F '[ \t]+|/' '$3 == "::1" { next;} $3 ~ /^fe80::/ { next;} /inet6/ {print $3}'
```

**简化版（推荐）：**

```bash
ifconfig | grep inet6 | grep -v "fe80::" | grep -v "::1" | awk '{print $2}' | cut -d'%' -f1
```

### 获取默认网关

```bash
netstat -nr | grep default | grep -v "::" | awk '{print $2}' | head -1
```

### 获取所有网卡名称

```bash
ifconfig -l
```

或查看详细信息：

```bash
networksetup -listallhardwareports
```

---

## Windows 系统

### 获取所有 IPv6 地址

```powershell
ipconfig | findstr IPv6
```

**仅获取公网 IPv6 地址（排除临时地址和链路本地）：**

```powershell
Get-NetIPAddress -AddressFamily IPv6 -PrefixOrigin RouterAdvertisement | Where-Object { $_.IPAddress -notlike "fe80::*" } | Select-Object -ExpandProperty IPAddress
```

### 获取所有 IPv4 地址

```powershell
ipconfig | findstr IPv4
```

**使用 PowerShell 获取：**

```powershell
Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.IPAddress -ne "127.0.0.1" } | Select-Object -ExpandProperty IPAddress
```

### 获取指定网卡的 IP 地址

**列出所有网卡：**

```powershell
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status
```

**获取指定网卡的 IPv6 地址：**

```powershell
Get-NetIPAddress -InterfaceAlias "以太网" -AddressFamily IPv6 | Select-Object -ExpandProperty IPAddress
```

**获取指定网卡的 IPv4 地址：**

```powershell
Get-NetIPAddress -InterfaceAlias "以太网" -AddressFamily IPv4 | Select-Object -ExpandProperty IPAddress
```

> **提示**：将 `以太网` 替换为实际的网卡名称，如 `Wi-Fi`、`Ethernet` 等。

### 获取默认网关

```powershell
ipconfig | findstr 默认网关
```

或使用：

```powershell
Get-NetRoute -DestinationPrefix "0.0.0.0/0" | Select-Object -ExpandProperty NextHop
```

### 获取局域网中其他设备的 IPv6 地址

适用于支持 EUI-64 的设备：

```powershell
Get-NetRoute -AddressFamily IPv6 | Where-Object { $_.DestinationPrefix.StartsWith("240") -and $_.DestinationPrefix.endsWith("/64") } | ForEach-Object { ($_.DestinationPrefix -split '::/')[0] + ":suffix_of_other_mac" }
```

**说明：** 将 `suffix_of_other_mac` 替换为目标设备 MAC 地址的 EUI-64 后缀。

---

## 常见使用场景

### 场景 1：D-NET 配置回源 IP

**需求**：获取本机的公网 IPv6 地址用于 CDN 回源配置。

**Linux：**
```bash
ip -6 addr show scope global | grep inet6 | awk '{print $2}' | cut -d'/' -f1 | head -1
```

**MacOS：**
```bash
ifconfig | grep inet6 | grep -v "fe80::" | grep -v "::1" | awk '{print $2}' | cut -d'%' -f1 | head -1
```

**Windows：**
```powershell
Get-NetIPAddress -AddressFamily IPv6 -PrefixOrigin RouterAdvertisement | Where-Object { $_.IPAddress -notlike "fe80::*" } | Select-Object -First 1 -ExpandProperty IPAddress
```

### 场景 2：检查 IP 地址是否变化

定期执行命令并比对结果，可用于验证 D-NET 的 IP 监听功能。

**Linux/MacOS（保存到文件并比对）：**
```bash
# 保存当前 IP
ip -6 addr show scope global | grep inet6 | awk '{print $2}' | cut -d'/' -f1 > /tmp/current_ip.txt

# 稍后比对
if diff /tmp/current_ip.txt <(ip -6 addr show scope global | grep inet6 | awk '{print $2}' | cut -d'/' -f1) > /dev/null; then
    echo "IP 未变化"
else
    echo "IP 已变化"
fi
```

### 场景 3：获取局域网内 NAS 的 IPv6 地址

如果 NAS 支持 EUI-64，可以通过路由表和 MAC 地址计算其 IPv6 地址。

**步骤：**
1. 获取 NAS 的 MAC 地址（如 `aa:bb:cc:dd:ee:ff`）
2. 转换为 EUI-64 格式（如 `a8bb:ccff:fedd:eeff`）
3. 使用上述命令获取前缀并拼接

---

## 地址类型说明

### IPv6 地址类型

| 地址前缀 | 类型 | 说明 | 是否公网可访问 |
|---------|------|------|---------------|
| `::1` | 本地回环 | 类似 IPv4 的 `127.0.0.1` | ❌ 否 |
| `fe80::` | 链路本地 | 仅在本地链路有效 | ❌ 否 |
| `fc00::` - `fdff::` | 唯一本地 | 类似 IPv4 的私有地址 | ❌ 否 |
| `2000::` - `3fff::` | 全球单播 | 公网 IPv6 地址 | ✅ 是 |
| `240x::` | 动态前缀 | 运营商分配的动态前缀 | ✅ 是 |

### IPv4 地址类型

| 地址范围 | 类型 | 说明 |
|---------|------|------|
| `127.0.0.0/8` | 本地回环 | 本机通信 |
| `10.0.0.0/8` | 私有地址 | 局域网内部 |
| `172.16.0.0/12` | 私有地址 | 局域网内部 |
| `192.168.0.0/16` | 私有地址 | 局域网内部 |
| 其他 | 公网地址 | 互联网可访问 |

---

## 注意事项

1. **网卡名称**
   - Linux 常见：`eth0`、`eth1`、`ens33`、`wlan0`
   - MacOS 常见：`en0`、`en1`
   - Windows 常见：`以太网`、`Wi-Fi`、`Ethernet`

2. **权限要求**
   - Linux/MacOS：部分命令可能需要 `sudo` 权限
   - Windows：PowerShell 命令建议以管理员身份运行

3. **IPv6 临时地址**
   - 某些系统会生成临时 IPv6 地址用于隐私保护
   - 如需使用稳定地址，请在系统中禁用隐私扩展

4. **动态 IP 变化**
   - 家庭宽带 IPv6 地址通常会定期变化
   - D-NET 会自动监听并更新 CDN 配置

5. **EUI-64 地址格式**
   - MAC 地址：`aa:bb:cc:dd:ee:ff`
   - EUI-64：`aabb:ccff:fedd:eeff`（在第 7 位翻转，插入 `ff:fe`）

---

## 相关文档

- **[DCDN 使用指南](DCDN-使用指南)** - 了解如何配置 D-NET DCDN
- **[FAQ](FAQ)** - 常见问题解答

---

## 快速命令参考

### 一键获取公网 IPv6（推荐）

**Linux：**
```bash
ip -6 addr show scope global | grep inet6 | awk '{print $2}' | cut -d'/' -f1
```

**MacOS：**
```bash
ifconfig | grep inet6 | grep -v "fe80::" | grep -v "::1" | awk '{print $2}' | cut -d'%' -f1
```

**Windows：**
```powershell
Get-NetIPAddress -AddressFamily IPv6 -PrefixOrigin RouterAdvertisement | Where-Object { $_.IPAddress -notlike "fe80::*" } | Select-Object -ExpandProperty IPAddress
```

### 一键获取公网 IPv4

**Linux：**
```bash
curl -4 ifconfig.me
```

**MacOS：**
```bash
curl -4 ifconfig.me
```

**Windows：**
```powershell
(Invoke-WebRequest -Uri "https://api.ipify.org" -UseBasicParsing).Content
```