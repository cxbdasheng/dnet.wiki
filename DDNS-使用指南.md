D-NET DDNS（Dynamic DNS）是一个自动化 DNS 解析管理模块，专为动态 IP 环境设计。

DDNS **通过定期检测 IP 地址变化，自动更新 DNS 解析记录**，确保域名始终指向最新的 IP 地址。

支持 A、AAAA、CNAME、TXT 多种记录类型，IPv4/IPv6 双栈，适合**家庭宽带等动态 IP 环境下对外提供服务**，也可配合 DCDN 功能，通过 CNAME 记录指向 CDN 域名实现加速接入。

## 支持的 DNS 服务商

| 服务商 | service 值 | AccessKey | AccessSecret |
|--------|-----------|-----------|--------------|
| 阿里云 DNS | `alidns` | AccessKey ID | AccessKey Secret |
| 腾讯云 DNSPod | `tencent` | SecretId | SecretKey |
| DNSPod | `dnspod` | Token ID | Token |
| 华为云 DNS | `huawei` | AccessKey ID | Secret Access Key |
| 百度智能云 DNS | `baiducloud` | AccessKey ID | Secret Access Key |
| Cloudflare | `cloudflare` | API Token | 不需要 |
| NameSilo | `namesilo` | 不需要 | API Key |
| Porkbun | `porkbun` | API Key | Secret API Key |
| GoDaddy | `godaddy` | API Key | API Secret |
| 自定义回调 | `callback` | 回调 URL | 请求内容 RequestBody（可选） |

申请通配符证书时，请在 DSSL 配置 DNS 验证。各服务商所需凭据见 [DSSL 使用指南](DSSL-使用指南#acme-自动申请)。

> **Cloudflare 获取 API Token：** 登录 Cloudflare → 右上角头像 → My Profile → API Tokens → Create Token，选择 **Edit zone DNS** 模板，范围选择对应域名即可。

> **GoDaddy 获取 API 密钥：** 登录 [GoDaddy Developer](https://developer.godaddy.com/keys) 创建 Production 环境的 API Key / Secret。

> **自定义回调（Callback）：** 不对接具体 DNS 服务商，而是在记录值变化时向你指定的 URL 发起 HTTP 请求，适合对接自建 DNS、路由器或内部接口，详见下方 [自定义回调（Callback）](#自定义回调callback)。

---

## 配置流程

```mermaid
graph LR
    A[获取云厂商 API 密钥] --> B[D-NET DDNS 配置]
    B --> C[添加域名和记录]
    C --> D[验证解析生效]
```

---

## D-NET DDNS 配置

### 基本配置

1. 访问 D-NET 管理界面，进入 **DDNS 配置** 页面；
2. 填写以下信息：

| 字段 | 说明 | 示例                  |
|------|------|---------------------|
| 域名 | 需要动态解析的完整域名（含子域名） | `ddns.example.com`  |
| 服务商 | 选择 DNS 服务商 | 阿里云                 |
| AccessKey | 云厂商访问密钥 ID | —                   |
| AccessSecret | 云厂商访问密钥（Cloudflare 不填） | —                   |
| TTL | 解析记录的缓存时间 | `600`（秒）、`10m`、`1h` |

### 添加 DNS 记录

每个域名下可添加多条记录，每条记录配置如下：

| 字段 | 说明 |
|------|------|
| 记录类型 | A、AAAA、CNAME、TXT |
| IP 来源 | 见下方 [IP 来源类型](#ip-来源类型) |
| 值 | 根据 IP 来源填写对应内容 |
| 正则（可选） | 仅网卡获取 IPv6 时使用，用于筛选特定地址 |

> **子域名配置：** 在上方「域名」字段填写完整域名，例如 `home.example.com`。记录的「值」填写 IP、探测 URL、网卡名、命令或记录内容，不填写主机名 `home`。同一配置组的记录共用该完整域名；另一个子域名应另建配置组。

完成后开启 DDNS 全局开关并提交。提交会触发一次同步；启动等待网络期间提交的配置在首次同步时处理。在日志中确认成功后，可用 `dig home.example.com A` 或 `dig home.example.com AAAA` 检查解析。

> **⚠️ CNAME 互斥限制：** CNAME 记录不能与同一子域名下的其他记录类型（A、AAAA、TXT 等）共存。当某个子域名被配置为 CNAME 时，D-NET 会自动删除该子域名下已存在的其他类型记录；反之，若该子域名已有 CNAME 记录，切换为其他类型时也会先删除 CNAME。请确认后再操作，**被删除的记录无法恢复**。

---

## IP 来源类型

### IPv4

| 来源类型 | 说明 | 值填写示例 |
|---------|------|-----------|
| 静态 IPv4 | 固定 IP 地址，不自动更新 | `1.2.3.4` |
| URL 获取 | 通过外部接口获取公网 IP | `https://api4.ipify.org` |
| 网卡获取 | 读取本机指定网卡的 IP | `eth0`、`en0` |
| 命令获取 | 执行自定义命令并解析输出 | `curl -s https://api4.ipify.org` |

### IPv6

| 来源类型 | 说明 | 值填写示例 |
|---------|------|-----------|
| 静态 IPv6 | 固定 IPv6 地址 | `2001:db8::1` |
| URL 获取 | 通过外部接口获取公网 IPv6 | `https://api6.ipify.org` |
| 网卡获取 | 读取本机指定网卡的 IPv6（支持正则筛选） | `eth0` |
| 命令获取 | 执行自定义命令并解析输出 | 见[通过命令获取 IP 参考](通过命令获取-IP-参考) |

> **网卡获取 IPv6 的正则筛选：** 一块网卡通常会有多个 IPv6 地址（临时地址、链路本地地址等），可以通过正则表达式精确匹配所需地址。例如 `^2409` 匹配以 `2409` 开头的 IPv6 地址；请按本机实际地址选择前缀。

---

## CNAME 配合 DCDN 使用

如果已配置 DCDN，可以在 DDNS 中添加一条 CNAME 记录，将域名指向 CDN 的 CNAME 地址，实现通过简单域名接入 CDN 加速：

1. **记录类型**：CNAME
2. **IP 来源**：静态
3. **值**：填写 CDN 分配的 CNAME 地址（如 `xxx.example.com.w.kunluncan.com`）

---

## 自定义回调（Callback）

当内置的 DNS 服务商无法满足需求时（如自建 DNS、软路由、内部 API），可选择 **自定义回调**：记录值发生变化（或计数器归零触发强制同步）时，D-NET 会向你配置的 URL 发起一次 HTTP 请求。

### 配置字段

| 字段 | 说明 |
|------|------|
| 服务商 | 选择 **自定义回调** |
| 回调 URL | 请求地址（必填），支持变量替换 |
| 请求内容 RequestBody | 请求体（可选），支持变量替换 |

- **RequestBody 为空** → 发送 **GET** 请求（变量通常放在 URL 中）
- **RequestBody 不为空** → 发送 **POST** 请求；若内容为合法 JSON，`Content-Type` 自动设为 `application/json`，否则为 `application/x-www-form-urlencoded`

请求返回 **2xx** 状态码视为成功，其余视为失败（启用 Webhook 后按模块的失败计数规则通知，见 [触发时机](WebHook-配置指南#触发时机)）。

回调是执行自定义同步的接口，Webhook 是同步结果通知，两者分别配置。回调端应允许重复提交同一值；返回 2xx 仅表示 HTTP 请求成功，D-NET 不解析业务错误码。模板采用直接文本替换，含引号、换行等特殊字符时需自行保证最终请求有效。

### 支持的变量

| 变量 | 说明 | 示例值 |
|------|------|--------|
| `#{ip}` | 本次记录的新值（IP / CNAME / TXT 内容） | `1.2.3.4` |
| `#{value}` | 同 `#{ip}` 的别名 | `1.2.3.4` |
| `#{domain}` | 完整域名 | `ddns.example.com` |
| `#{recordType}` | 记录类型 | `A`、`AAAA`、`CNAME`、`TXT` |
| `#{ttl}` | 配置的 TTL 值 | `600` |

> **说明：** 每条记录各自独立触发一次回调；`#{ip}` 对动态类型会先解析出实际 IP 再填充。

### 配置示例

**GET（变量放 URL）：**
```
https://router.lan/api/ddns?domain=#{domain}&type=#{recordType}&ip=#{ip}
```
RequestBody 留空。

**POST（JSON Body）：**
- URL：`https://api.example.com/dns/update`
- RequestBody：
  ```json
  {
    "domain": "#{domain}",
    "type": "#{recordType}",
    "value": "#{ip}",
    "ttl": "#{ttl}"
  }
  ```

---

## TTL 说明

TTL 支持多种格式：

| 格式 | 含义 | 示例 |
|------|------|------|
| 纯数字 | 秒数 | `600` |
| 带 `m` 后缀 | 分钟 | `10m` |
| 带 `h` 后缀 | 小时 | `1h` |

各服务商 TTL 限制：

| 服务商 | 最小 TTL | 默认值 | 备注 |
|--------|---------|--------|------|
| 阿里云 | — | 600 秒 | — |
| 腾讯云 | — | 600 秒 | — |
| 华为云 | 300 秒 | — | 低于 300 秒将自动调整 |
| 百度智能云 | 60 秒 | — | 最大 86400 秒 |
| Cloudflare | 60 秒 | — | 填 `1` 表示 Auto TTL |
| GoDaddy | 600 秒 | 600 秒 | 低于 600 秒将自动调整 |
