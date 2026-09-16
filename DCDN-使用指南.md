D-NET DCDN（Dynamic CDN）是一个自动化 CDN 源站管理模块，专为动态 IP 环境设计。

DCDN（Dynamic CDN）**通过定期检测 IP 地址变化，自动更新 CDN 回源配置**，确保 CDN 节点始终指向最新 IP 地址。

同时利用 CDN 边缘节点的双栈能力，**让原本仅支持单一协议的源站实现 IPv4/IPv6 双协议访问**，特别适合 **家庭宽带等动态 IPv6/IPv4 环境下对外提供服务**。

## 配置流程
使用 D-NET DCDN 功能主要分为以下 **五个步骤**：

```mermaid
graph LR
    A[云厂商创建站点] --> B[域名归属权验证]
    B --> C[D-NET 参数配置]
    C --> D[DNS CNAME 解析]
    D --> E[域名访问测试]
```

## 详细图文教程

如果你是第一次使用，建议先查看对应云厂商的详细图文教程：

| 云厂商 | 产品 | 教程链接 |
|--------|------|---------|
| 阿里云 | CDN / DCDN | [查看教程](https://aio.it927.com/remote/ipv6-ipv4/) |
| 阿里云 | ESA | [查看教程](https://aio.it927.com/remote/esa/) |
| 百度云 | CDN / DRCDN | [查看教程](https://aio.it927.com/remote/ipv6-ipv4/) |
| 腾讯云 | CDN / EdgeOne | [查看教程](https://aio.it927.com/synology/remote-access/#ipv6-cdn) |

> 💡 **提示**：图文教程包含详细的截图和步骤说明，适合初次接触 CDN 配置的用户。

---

## 云厂商创建站点
### 阿里云
#### CDN
1. 登录 [CDN控制台](https://cdn.console.aliyun.com/)，在左侧导航栏，单击 **域名管理**;
2. 单击 **添加域名**，配置完 **加速域名** 后，即可看到 **域名归属权验证**;
3. 按照需求选择验证，建议选择 **DNS 解析验证**；
4. 验证完，进入下一步 [D-NET DCDN 配置](#d-net-dcdn-配置)。

#### DCDN
1. 登录 [DCDN控制台](https://dcdn.console.aliyun.com/)，在左侧导航栏，单击 **域名管理**;
2. 单击 **添加域名**，填写 **加速域名** 即可看到 **域名归属权验证**;
3. 完成 **域名归属权验证**，建议选择 **DNS 解析验证**；
4. 验证完，进入下一步 [D-NET DCDN 配置](#d-net-dcdn-配置)。

#### ESA
1. 在 ESA 控制台，选择 [站点管理](https://esa.console.aliyun.com/siteManage/list)，单击 **新增站点**；
2. 在 **输入站点** 页面输入待接入站点的根域名（例如example.com），单击 **下一步**;
3. 在 **选择区域和接入方式** 页面，根据需要选择加速区域和接入方式，单击 **下一步**;
4. 在 **选择套餐类型** 页面，可以通过 **新购套餐** 和绑定 **已购套餐** 两种方式选择合适的套餐，按照控制台指引完成套餐订购;
5. 在左侧导航栏选择 **站点概况**，验证域名归属权；
6. 验证完，进入下一步 [D-NET DCDN 配置](#d-net-dcdn-配置)。

### 百度云
#### CDN
1. 登录 [百度智能云 CDN 控制台](https://console.bce.baidu.com/cdn#/cdn/list)，在左侧导航栏，单击 **域名管理**；
2. 单击 **添加域名**，填写 **加速域名** 和 **源站配置**；
3. 完成 **域名归属权验证**，建议选择 **DNS 解析验证**；
4. 验证完，进入下一步 [D-NET DCDN 配置](#d-net-dcdn-配置)。

#### DRCDN（动态加速）
1. 登录 [百度智能云 CDN 控制台](https://console.bce.baidu.com/cdn#/cdn/list)，在左侧导航栏，单击 **域名管理**；
2. 单击 **添加域名**，在 **加速类型** 中选择 **动态加速**；
3. 填写 **加速域名** 和 **源站配置**，完成 **域名归属权验证**；
4. 验证完，进入下一步 [D-NET DCDN 配置](#d-net-dcdn-配置)。

### 腾讯云
#### EdgeOne
1. 登录 [EdgeOne 控制台](https://console.cloud.tencent.com/edgeone)，单击 **新建站点**；
2. 在 **站点信息** 页面，输入站点的根域名（例如 example.com），选择站点加速区域，单击 **下一步**；
3. 在 **选择套餐** 页面，根据需要选择合适的套餐类型，单击 **立即购买** 或 **免费试用**；
4. 完成站点创建后，按照控制台提示完成 **域名归属权验证**，建议选择 **DNS 解析验证**；
5. 在站点概览页面，找到需要加速的子域名（例如 cdn.example.com），单击 **接入加速域名**；
6. 验证完，进入下一步 [D-NET DCDN 配置](#d-net-dcdn-配置)。

#### CDN
1. 登录 [腾讯云 CDN 控制台](https://console.cloud.tencent.com/cdn)，在左侧导航栏，单击 **域名管理**；
2. 单击 **添加域名**，填写 **加速域名** 和 **源站配置**；
3. 完成 **域名归属权验证**，建议选择 **DNS 解析验证**；
4. 验证完，进入下一步 [D-NET DCDN 配置](#d-net-dcdn-配置)。

> **注意**：腾讯云 CDN 使用协议跟随（AUTO）时，不允许自定义端口号，系统将使用默认端口（HTTP: 80，HTTPS: 443）。

## D-NET DCDN 配置
### 基本配置
1. 访问 D-NET 管理界面，进入 **DCDN 配置** 页面；
2. 填写以下信息：
   - **域名**：需要加速的完整域名（如 cdn.example.com）
   - **CDN 服务商**：选择阿里云、百度智能云、腾讯云、Cloudflare、又拍云或自定义回调
   - **AccessKey ID / SecretId**：云厂商的访问密钥 ID
   - **AccessKey Secret / SecretKey**：云厂商的访问密钥
   - **类型**：根据云厂商选择对应的 CDN 类型（CDN/DCDN/ESA/EdgeOne/DRCDN）

> 若选择 **自定义回调**，无需云厂商密钥，配置方式见下方 [自定义回调（Callback）](#自定义回调callback)。

Cloudflare 和又拍云将 API Token 填入 AccessKey，AccessSecret 留空；其他厂商按所选产品填写密钥。

### 又拍云 Token 获取

又拍云使用 API Token，填入 AccessKey，AccessSecret 留空。界面提供「获取 Token」弹窗，可填写又拍云用户名和密码申请 Token，再复制到配置中并提交；获取 Token 本身不会保存 DCDN 配置。

内置获取接口申请的权限范围为 `global`，不是仅限单个域名。通过可信的管理入口使用该功能，并妥善保管返回的 Token；已有可用 Token 时可直接填写。认证失败时检查 Token 是否有效及是否具备目标服务权限。

### 源站配置
1. **源站类型**：支持域名、静态 IP（IPv4/IPv6）、动态 IP（接口/网卡/命令获取）
2. **源站值**：根据源站类型填写对应的值
3. **优先级**：主站或备站
4. **权重**：1-100 之间的数字，用于负载均衡
5. **协议**：HTTP、HTTPS 或协议跟随（AUTO）
6. **端口**：HTTP 端口和 HTTPS 端口（部分云厂商和类型有限制）

填写完成后开启 DCDN 全局开关并提交，在日志中确认同步结果。

### DNS 解析配置
配置保存成功后，D-NET 会自动获取 CDN 的 `CNAME` 记录值，请将此 CNAME 记录添加到您的 DNS 解析中：

1. 登录您的域名 DNS 解析服务商（如阿里云 DNS、DNSPod、Cloudflare 等）；
2. 添加一条 CNAME 记录：
   - **记录类型**：CNAME
   - **主机记录**：加速域名的前缀（如 cdn）
   - **记录值**：D-NET 显示的 CNAME 值
   - **TTL**：建议设置为 600 秒
3. 等待 DNS 解析生效（通常需要 10 分钟到 1 小时）。

---

## 自定义回调（Callback）

当内置的 CDN 服务商无法满足需求时（如自建 CDN、负载均衡、内部调度接口），可选择 **自定义回调**：源站 IP 发生变化（或计数器归零触发强制同步）时，D-NET 会把当前源站列表推送到你配置的 URL。

> **与云厂商模式的区别：** 自定义回调不会调用云商 API，也不产生 CNAME，因此无需执行上方的 [DNS 解析配置](#dns-解析配置) 步骤；如何使用推送到的源站数据完全由你的接口决定。

### 配置字段

| 字段 | 说明 |
|------|------|
| CDN 服务商 | 选择 **自定义回调** |
| 回调 URL | 请求地址（必填），支持变量替换 |
| 请求内容 RequestBody | 请求体（可选），支持变量替换 |
| 源站配置 | 与其他服务商一致，支持域名 / 静态 IP / 动态 IP（接口/网卡/命令） |

- **RequestBody 为空** → 发送 **GET** 请求（变量通常放在 URL 中）
- **RequestBody 不为空** → 发送 **POST** 请求；若内容为合法 JSON，`Content-Type` 自动设为 `application/json`，否则为 `application/x-www-form-urlencoded`

请求返回 **2xx** 状态码视为成功，其余视为失败（启用 Webhook 后按模块的失败计数规则通知，见 [触发时机](WebHook-配置指南#触发时机)）。

回调是执行自定义同步的接口，Webhook 是同步结果通知，两者分别配置。回调端应允许重复提交同一值；返回 2xx 仅表示 HTTP 请求成功，D-NET 不解析业务错误码。模板采用直接文本替换，含引号、换行等特殊字符时需自行保证最终请求有效。

### 支持的变量

| 变量 | 说明 | 示例值 |
|------|------|--------|
| `#{domain}` | 加速域名 | `cdn.example.com` |
| `#{ips}` | 逗号分隔的源站地址 | `1.2.3.4,5.6.7.8` |
| `#{sources}` | 源站 JSON 数组（含完整元数据） | 见下方 |

`#{sources}` 展开示例（动态源站会先解析出实际 IP 再填充 `addr`）：

```json
[
  {"addr":"1.2.3.4","priority":"1","weight":"10","port":"80","https_port":"443","protocol":"http"},
  {"addr":"5.6.7.8","priority":"2","weight":"20","port":"80","https_port":"443","protocol":"https"}
]
```

### 配置示例

**GET（变量放 URL）：**
```
https://lb.lan/api/origins?domain=#{domain}&ips=#{ips}
```
RequestBody 留空。

**POST（JSON Body）：**
- URL：`https://api.example.com/cdn/sync`
- RequestBody（`#{sources}` 会被替换为 JSON 数组，故此处不加引号）：
  ```jsonc
  {
    "domain": "#{domain}",
    "sources": #{sources}
  }
  ```
