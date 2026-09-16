## 安装部署

### 方式一：二进制文件（推荐）

从 [Releases](https://github.com/cxbdasheng/dnet/releases) 页面下载对应系统和架构的版本并解压。

**安装为系统服务：**

```bash
# macOS / Linux
sudo ./dnet -s install

# Windows（管理员权限运行）
.\dnet.exe -s install
```

安装后 D-NET 会作为系统服务在后台运行，开机自动启动。浏览器访问 `http://localhost:9877` 进行配置；从其他设备访问时，将 `localhost` 换为部署设备的局域网地址。默认监听 `:9877`，可用 `-l 127.0.0.1:9877` 限制为本机访问。

首次使用没有默认账号密码，在启动后 **30 分钟内**按登录页提示设置用户名和密码；超时需重启。首次设置被识别为本地地址访问时，会默认开启「禁止公网访问」，可在系统设置中调整。连续登录失败 5 次会锁定登录 30 分钟。

Web 界面先启动，随后检查 DNS 解析能力，最长等待 60 秒；超时后仍继续启动同步任务。首次同步不必再额外等待一个 `-f` 周期。

**安装时指定参数：**

```bash
# 使用固定的配置路径；目录需事先存在且运行用户可写
sudo ./dnet -s install -c /opt/dnet/config.yaml

# 自定义监听端口
sudo ./dnet -s install -l :8080
```

---

### 方式二：Docker

**Linux（推荐 Host 模式）：**

```bash
docker run -d --name dnet \
  --net=host \
  -v /opt/dnet:/root \
  --restart=always \
  cxbdasheng/dnet:latest
```

**macOS / Windows（端口映射）：**

```bash
docker run -d --name dnet \
  -p 9877:9877 \
  -v /opt/dnet:/root \
  --restart=always \
  cxbdasheng/dnet:latest
```

> **注意：** Linux 使用 host 网络可读取宿主机网卡。bridge 模式读取的是容器网卡，URL 获取 IPv6 也要求容器具备 IPv6 出网能力。若使用 DPF，bridge 模式还需按协议映射转发端口，例如 `-p 8443:8443/tcp` 或 `-p 5353:5353/udp`；同一端口同时提供 TCP / UDP 时需分别映射，详见 [DPF Docker 部署](DPF-使用指南#docker-部署)。

**传入启动参数：**

```bash
docker run -d --name dnet \
  --net=host \
  -v /opt/dnet:/root \
  --restart=always \
  cxbdasheng/dnet:latest \
  -f 120 -ddnsCacheTimes 10
```

---

### 方式三：从源码构建

当前源码要求 Go 1.26.6 或更高版本。先获取项目源码并进入项目目录；`make build` 需要 Make，跨平台构建命令需要另行安装 GoReleaser。

```bash
make build                              # 构建当前平台
goreleaser build --snapshot --clean     # 构建所有平台
go run main.go                          # 直接运行（不安装服务）
```

---

## 服务管理

| 操作 | macOS / Linux | Windows（管理员） |
|------|--------------|----------------|
| 安装服务 | `sudo ./dnet -s install` | `.\dnet.exe -s install` |
| 卸载服务 | `sudo ./dnet -s uninstall` | `.\dnet.exe -s uninstall` |
| 重启服务 | `sudo ./dnet -s restart` | `.\dnet.exe -s restart` |

`-s` 当前仅实现 `install`、`uninstall`、`restart`；不要使用 `-s start`、`-s stop` 或 `-s status`。单独启停或查询状态请用系统服务管理器：

```bash
# Linux / systemd
sudo systemctl start dnet
sudo systemctl stop dnet
systemctl status dnet

# Windows（管理员）
sc.exe start dnet
sc.exe stop dnet
sc.exe query dnet
```

macOS 使用 launchd 管理安装的服务，重启可继续使用 `sudo ./dnet -s restart`。

**Docker 常用命令：**

```bash
# 查看运行日志
docker logs -f dnet

# 重启容器
docker restart dnet

# 停止并删除容器
docker stop dnet && docker rm dnet
```

---

## 命令参数

| 参数 | 说明                            | 示例 |
|------|-------------------------------|------|
| `-l` | Web 界面监听地址，默认 `:9877`         | `-l :8080` |
| `-f` | IP 检测与同步间隔（秒），默认 `300`        | `-f 120` |
| `-c` | 自定义配置文件路径                     | `-c /opt/dnet/config.yaml` |
| `-dcdnCacheTimes` | 动态源站强制同步计数，默认 `5` | `-dcdnCacheTimes 10` |
| `-ddnsCacheTimes` | 动态记录强制同步计数，默认 `5`（具体轮次见同步频率设置） | `-ddnsCacheTimes 10` |
| `-noweb` | 不启动 Web 界面，适合纯命令行环境           | `-noweb` |
| `-dns` | 自定义 DNS 服务器，用于解析云厂商 API 域名    | `-dns 8.8.8.8` |
| `-skipVerify` | 业务 HTTPS 请求跳过证书验证（默认关闭；自动更新不受影响）                 | `-skipVerify` |
| `-resetPassword` | 重置 Web 界面登录密码                 | `-resetPassword newpass` |
| `-u` | 升级 D-NET 到最新版本                | `-u` |
| `-v` | 查看当前版本号                       | `-v` |

---

显式传入 `-f`、`-dcdnCacheTimes`、`-ddnsCacheTimes` 会锁定该运行进程的对应设置。当前 `-s install` 生成的服务启动参数**不保留这三个参数**，因此安装服务后请在 Web「系统设置」中保存同步参数；直接运行与 Docker 可以通过启动参数锁定。细节见 [同步频率设置](同步频率设置)。

`-skipVerify` 影响云厂商 API、Webhook 和公网 IP 探测等业务请求；自动更新、DWS 的 HTTPS 上游连接始终严格校验证书。仅在明确需要的受控环境临时启用。

## 配置文件与备份恢复

默认配置路径为运行用户主目录下的 `.dnet_config.yaml`：

| 部署方式 | 默认位置 |
| --- | --- |
| Linux / macOS | `~/.dnet_config.yaml`，由实际运行用户决定；root 通常为 `/root/.dnet_config.yaml`（Linux）或 `/var/root/.dnet_config.yaml`（macOS） |
| Windows | 运行账号用户目录下的 `.dnet_config.yaml`；服务账号可能与当前登录账号不同 |
| Docker，挂载 `/opt/dnet:/root` | 容器 `/root/.dnet_config.yaml`，宿主机 `/opt/dnet/.dnet_config.yaml` |
| 显式指定 `-c` | 使用该参数指定的文件 |

系统服务建议安装时用 `-c` 指定绝对路径，避免账号或工作目录变化造成误读。

1. 升级或迁移前停止 D-NET，备份实际配置文件，并记录启动参数、挂载目录和端口映射。配置含云厂商密钥、Webhook 凭据、证书私钥及 ACME 账户材料，备份应限制读取权限；本地路径证书还需备份证书链及私钥文件，单独复制 YAML 不包含这些外部文件。
2. 在目标设备放置配置，确保运行用户可读写，使用相同的 `-c` 或 Docker 挂载启动。
3. 恢复后检查网卡名称、IP 获取命令、DPF / DWS 监听地址与目标地址、DSSL 外部文件路径与 DWS 证书引用，这些可能随设备变化；再验证同步日志和实际访问。

重置密码时指定同一份配置，新密码至少 6 字节：

```bash
# 自定义配置路径示例
sudo ./dnet -c /opt/dnet/config.yaml -resetPassword '替换为你的新密码'
sudo ./dnet -s restart

# 默认 Docker 挂载配置
docker exec dnet /app/dnet -resetPassword '替换为你的新密码'
docker restart dnet
```

## 反向代理与访问限制

默认使用 TCP 连接来源判断客户端 IP，不信任客户端自带的 `X-Forwarded-For` / `X-Real-IP`。反向代理部署时，在 **D-NET 进程的环境变量**中设置 `DNET_TRUSTED_PROXIES`，多个代理 IP 或 CIDR 用逗号分隔。

```bash
# 代理与 D-NET 在同一宿主机的前台运行示例
DNET_TRUSTED_PROXIES=127.0.0.1,::1 ./dnet -l 127.0.0.1:9877
```

系统服务需将环境变量配置到服务管理器，Docker 则通过 `-e DNET_TRUSTED_PROXIES=实际代理地址` 传入后重建容器。仅填写实际代理地址。代理应覆盖 `X-Real-IP`，或在 `X-Forwarded-For` 末尾追加真实连接来源；程序从右向左检查转发链，取第一个不受信任的地址作为客户端 IP。

开启「禁止公网访问」时，被识别为公网的客户端会被拒绝；可信代理缺少有效客户端信息也无法通过检查。该设置控制管理界面，DPF 的访问来源由其规则白名单单独控制，DWS 使用自身的访问认证。`DNET_TRUSTED_PROXIES` 仅影响管理界面的客户端 IP 判断，不改变 DWS 的转发头、认证限流或测速名额计算。

## 升级

**二进制方式：**

```bash
sudo ./dnet -u
```

命令会下载发布包并验证 `checksums.txt` 中的校验和，成功后仍需重启运行中的程序或服务才能使用新版本。系统服务可执行 `sudo ./dnet -s restart`，再通过 `./dnet -v` 和 Web 界面核对版本；前台运行需停止旧进程后重新启动。

**Docker 方式：**

```bash
docker pull cxbdasheng/dnet:latest
docker stop dnet && docker rm dnet
# 重新执行原 docker run 命令，保留挂载、端口映射、环境变量和启动参数
```

---

## Webhook 通知

IP 变化更新成功，或连续多次更新失败时，D-NET 会向配置的 URL 发送通知。

**支持的变量：**

| 变量名  | 说明  | 示例值                 |
|---|---|---------------------|
| `#{serviceType}` | 服务类型 | `DCDN`、`DDNS` |
| `#{serviceName}` | 服务名称（域名） | `ddns.example.com` |
| `#{serviceStatus}` | 更新结果 | `成功`、`失败`、`未改变` |
| `#{changeDetail}` | 本次变更明细（旧值→新值） | `A: 1.1.1.1 -> 2.2.2.2` |
| `#{timestamp}`  | 时间戳  | 20060102150405      |
| `#{datetime}`  | 日期时间  | 2006-01-02 15:04:05 |
| `#{hostname}`  | 主机名  |                     |

**请求方式：**
- RequestBody 为空 → 发送 **GET** 请求
- RequestBody 不为空 → 发送 **POST** 请求

### 配置示例
#### 钉钉机器人

**接入步骤：**

1. 钉钉群设置 → 智能群助手 → 添加机器人 → 自定义；
2. 安全设置勾选 **自定义关键词**，关键词需包含在 RequestBody 中，如 `D-NET`；
3. 复制钉钉提供的 Webhook 地址，填入 D-NET 的 URL 字段。

**RequestBody：**

```json
{
  "msgtype": "markdown",
  "markdown": {
    "title": "D-NET 同步通知",
    "text": "#### D-NET 同步通知 \n - 服务类型：#{serviceType} \n - 服务名称：#{serviceName} \n - 更新结果：#{serviceStatus} \n - 变更明细：#{changeDetail} \n - 主机名称：#{hostname} \n - 通知时间：#{datetime} \n"
  }
}
```

#### 飞书

**接入步骤：**

1. 飞书电脑端 → 群设置 → 添加机器人 → 自定义机器人；
2. 安全设置只勾选 **自定义关键词**，关键字需包含在 RequestBody 的 content 中，如 `D-NET`；
3. 复制飞书提供的 Webhook 地址，填入 D-NET 的 URL 字段。

**RequestBody：**

```json
{
  "msg_type": "post",
  "content": {
    "post": {
      "zh_cn": {
        "title": "D-NET 同步通知",
        "content": [
          [{"tag": "text", "text": "服务类型：#{serviceType}"}],
          [{"tag": "text", "text": "服务名称：#{serviceName}"}],
          [{"tag": "text", "text": "更新结果：#{serviceStatus}"}],
          [{"tag": "text", "text": "变更明细：#{changeDetail}"}],
          [{"tag": "text", "text": "主机名称：#{hostname}"}],
          [{"tag": "text", "text": "通知时间：#{datetime}"}]
        ]
      }
    }
  }
}
```
> 详细 Webhook 配置参考 [WebHook 配置指南](WebHook-配置指南)。

---

## 模块与端口安排

| 功能 | 监听与网络要求 | 生效方式 |
| --- | --- | --- |
| 管理后台 | 默认 TCP `9877`，用 `-l` 修改 | 启动时绑定；`-noweb` 关闭 |
| DDNS / DCDN | 访问 DNS / CDN API，无独立业务监听端口 | 提交后同步，并按系统设置周期运行 |
| DPF | 每条规则指定 TCP 或 UDP 入口 | 开启全局开关并提交后应用 |
| DWS | 默认示例 TCP `18080`，可自行设置 HTTP / HTTPS | 开启全局开关并提交后应用 |
| DSSL HTTP / TLS-ALPN 验证 | 临时监听默认 TCP `18081`；分别需要公网 TCP `80` / `443` 到达 | 申请期间监听，结束后释放 |
| DSSL DNS 验证 | 访问 CA 和 DNS API，无需开放入站验证端口 | 手动申请或独立续期调度 |

Docker bridge 除管理端口外，还要按需发布 DPF / DWS 入口及 ACME 验证端口。不同模块不要绑定重叠的 TCP 地址与端口；同一数字端口的 TCP 与 UDP 可以分别配置。DSSL 证书不会自动将管理后台改为 HTTPS。

`-noweb` 仅关闭管理界面，已保存的 DPF / DWS 服务和 DSSL 证书维护仍可运行。DPF / DWS 的配置应用以及 DSSL 每 5 分钟的维护检查，不使用 DDNS / DCDN 的 `-f` 同步间隔。

完整配置见 [DPF](DPF-使用指南)、[DWS](DWS-使用指南) 和 [DSSL](DSSL-使用指南)，联合部署见 [最佳实践](最佳实践)。
