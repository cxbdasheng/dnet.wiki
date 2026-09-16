## 常见问题

### D-NET

#### 1. 忘记 Web 界面密码怎么办？

```bash
# 二进制方式：默认配置；自定义路径时追加 -c /实际/配置路径
./dnet -resetPassword '替换为你的新密码'

# Docker 方式
docker exec dnet /app/dnet -resetPassword '替换为你的新密码' && docker restart dnet
```

自定义配置或服务运行账号与当前账号不同时，必须指定实际配置路径。重置后重启原服务并重新登录；完整步骤见 [配置文件与备份恢复](D‐NET-使用指南#配置文件与备份恢复)。

#### 2. Web 界面无法访问怎么办？
- 确认服务是否正常运行：Linux/systemd 使用 `systemctl status dnet`，Windows 使用 `sc.exe query dnet`，Docker 使用 `docker ps -a --filter name=dnet`；其他系统使用对应服务管理器。`dnet -s status` 未实现。
- 确认访问地址和端口是否正确，默认为 `http://localhost:9877`
- 检查防火墙是否放行了对应端口
- 查看日志排查报错原因

#### 3. 如何查看运行日志？

```bash
# 二进制服务方式（系统日志）
# macOS
log show --predicate 'process == "dnet"' --last 1h

# Linux (systemd)
journalctl -u dnet -f

# Docker
docker logs -f dnet
```

#### 4. 配置文件在哪里？

默认文件为**运行用户主目录**下的 `.dnet_config.yaml`，并非程序目录下的 `config.yaml`。Linux root 通常为 `/root/.dnet_config.yaml`；Docker 挂载 `/opt/dnet:/root` 时对应宿主机 `/opt/dnet/.dnet_config.yaml`。`-c` 可指定其他路径；重置密码、迁移和备份时必须使用同一份配置。详见 [配置文件与备份恢复](D‐NET-使用指南#配置文件与备份恢复)。

#### 5. 同步间隔设置多少合适？

参考[最佳实践 - 同步间隔和缓存参数](最佳实践#同步间隔和缓存参数)。一般家庭宽带建议 `120`～`300` 秒，IP 变化不频繁时可设置 `600` 秒。

---

### DCDN

#### 1. 如何获取云厂商的 AccessKey？
- **阿里云**：访问 [RAM 访问控制](https://ram.console.aliyun.com/manage/ak) 创建 AccessKey
- **百度智能云**：访问 [安全认证](https://console.bce.baidu.com/iam/?_=1651763238057#/iam/accesslist) 创建 AccessKey
- **腾讯云**：访问 [API 密钥管理](https://console.cloud.tencent.com/cam/capi) 创建 SecretId 和 SecretKey
- **Cloudflare**：登录后进入 My Profile → API Tokens → Create Token，选择 **Edit zone DNS** 模板

#### 2. 端口配置有什么限制？
- **阿里云 ESA**：不支持自定义端口
- **阿里云 CDN/DCDN**：不支持自定义 HTTPS 端口
- **腾讯云 CDN 协议跟随**：不允许自定义端口号

#### 3. 支持多少个源站？
- **阿里云 ESA**：最多 1 个源站
- **阿里云 CDN**：最多 20 个源站
- **阿里云 DCDN**：最多 20 个源站
- **百度智能云 CDN/DRCDN**：最多 10 个源站
- **腾讯云 EdgeOne**：最多 1 个源站
- **腾讯云 CDN**：最多 5 个源站

#### 4. CNAME 获取失败怎么办？
- 检查域名是否已在云厂商控制台完成归属权验证，参考[域名归属验证](域名归属验证)
- 检查 AccessKey 是否正确且具有 CDN 管理权限
- 查看 D-NET 日志获取详细错误信息
- 等待几分钟后刷新页面重试

#### 5. 配置完成后使用加速域名无法访问？
- 确认 DNS 已将加速域名解析为 CDN 分配的 CNAME 值
- 确认源站 IP 本身可以直接访问（绕过 CDN 测试）
- 检查回源端口和协议是否与服务实际监听的一致
- 检查服务器或路由器防火墙是否放行了对应端口
- 部分 CDN 审核需要一定时间，新建域名等待 5～10 分钟后重试

#### 6. 源站 IP 已更新但 CDN 仍然回源到旧 IP？
- CDN 节点有缓存，源站 IP 更新后通常需要几分钟生效
- 检查 D-NET 日志确认更新是否成功
- 在云厂商控制台手动刷新源站配置验证

---

### DDNS

#### 1. 如何获取云厂商的 AccessKey？
- **阿里云**：访问 [RAM 访问控制](https://ram.console.aliyun.com/manage/ak) 创建 AccessKey
- **腾讯云**：访问 [API 密钥管理](https://console.cloud.tencent.com/cam/capi) 创建 SecretId 和 SecretKey
- **华为云**：访问 [我的凭证](https://console.huaweicloud.com/iam/?region=cn-north-4#/mine/apiCredential) 创建 AccessKey
- **百度智能云**：访问 [安全认证](https://console.bce.baidu.com/iam/?_=1651763238057#/iam/accesslist) 创建 AccessKey
- **Cloudflare**：登录后进入 My Profile → API Tokens → Create Token，选择 **Edit zone DNS** 模板，填入 AccessKey 字段，AccessSecret 留空

#### 2. DNS 记录更新了但域名解析没有变化？
- DNS 解析受 TTL 缓存影响，需等待上一次 TTL 到期后才生效
- 可以用 `nslookup` 或 `dig` 查询具体 DNS 服务器验证记录是否已更新
- 检查 D-NET 日志确认是否真的触发了更新

#### 3. 获取不到 IPv6 地址？
- 确认系统网卡已分配公网 IPv6（使用 `ip -6 addr` 或 `ifconfig` 查看）
- Linux 下读取宿主机网卡可使用 **Host 网络模式**；bridge 模式只能读取容器网卡。URL 获取需要容器本身具备 IPv6 出网能力，获取的地址也必须能用于目标服务回源
- 如果网卡有多个 IPv6 地址，使用正则表达式筛选目标地址，参考 [DDNS 使用指南 - IP 来源类型](DDNS-使用指南#ip-来源类型)

#### 4. 获取不到公网 IPv4 地址？
- 家庭宽带通常路由器拨号，服务器网卡上是内网 IP，需使用 **URL 获取**方式（如 `https://4.ipw.cn`）
- 检查 URL 可达性：`curl https://4.ipw.cn`

#### 5. CNAME 记录配置后其他记录消失了？
- 这是预期行为。CNAME 与 A/AAAA/TXT 记录在同一子域名下互斥，添加 CNAME 时 D-NET 会自动删除冲突记录，反之亦然。详见 [DDNS 使用指南](DDNS-使用指南#添加-dns-记录)。

#### 6. 记录更新频率太高，想减少 API 调用？
- 动态记录在 IP 未变时会跳过部分更新，但仍有周期强制比对；静态记录和各服务商查询行为不同，不能据此保证每轮完全没有 API 请求
- 可适当增大同步间隔 `-f`（如 `300` 秒）
- 增大 `-ddnsCacheTimes` 减少强制同步频率


### DPF

#### DPF 能代替内网穿透吗？

DPF 支持 TCP / UDP 端口转发，需要客户端能访问入口、D-NET 能访问目标。它不提供 NAT 打洞或中转服务器；具体网络条件、Docker 端口映射和排障步骤见 [DPF 使用指南](DPF-使用指南)。

#### UDP 转发已监听，但收不到响应？

确认规则选择 UDP、防火墙和 Docker 映射放行的是 UDP，并使用实际应用请求测试。例如 DNS 转发使用 `dig @入口IP -p 监听端口 example.com A +notcp +ignore`。「测试目标」不提供通用 UDP 可达性判断；结合会话数、上传 / 下载流量和 DPF 日志排查。仅上传增加不代表目标已响应。

#### UDP 空闲超时填 0 为什么仍会回收？

UDP 的 0 表示使用默认 **60 秒**会话超时；TCP 的 0 才表示不限。后续数据报会重新建立会话。修改目标、白名单、超时或会话数限制也会清理现有 UDP 会话，详见 [DPF 使用指南](DPF-使用指南#udp-会话与回包)。


### DWS 与 DSSL

#### DWS 和 DPF 如何选择？

按域名提供 HTTP / HTTPS 代理、跳转或在线测速用 DWS；通用 TCP / UDP 转发用 DPF。DWS 可以引用 DSSL 证书终止 TLS；DPF 对 TCP HTTPS 原样透传，证书由目标服务提供。

#### DSSL 已申请证书，为什么管理界面仍是 HTTP？

DSSL 证书供 DWS 引用。管理后台与 DWS 入口独立，需要在 DWS 配置中开启 HTTPS 并选择证书。详见 [模块与端口安排](D‐NET-使用指南#模块与端口安排)。

#### 证书申请或续期失败怎么办？

查看 DSSL 列表错误和日志。HTTP / TLS-ALPN 分别检查公网 80 / 443 的验证链路；DNS 验证检查密钥、区域权限和 TXT 传播。失败会保留旧证书；修复后可手动申请。详见 [DSSL 常见问题](DSSL-使用指南#常见问题)。

#### DWS 返回 404、502 或 429？

404 检查请求 Host 与配置域名；502 检查目标连通性及上游 HTTPS 证书；429 检查认证尝试频率或测速名额。详见 [DWS 排障](DWS-使用指南#验证访问与排障)。

#### 开启 Webhook 后会通知证书到期或代理故障吗？

Webhook 自动通知来自 DDNS / DCDN 同步，尚不覆盖 DSSL 续期和 DWS / DPF 运行故障。请查看相应模块状态和日志，见 [Webhook 触发时机](WebHook-配置指南#触发时机)。
