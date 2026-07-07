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

安装后 D-NET 会作为系统服务在后台运行，开机自动启动。浏览器访问 `http://localhost:9877` 进行配置。

**安装时指定参数：**

```bash
# 自定义同步间隔为 2 分钟，使用自定义配置路径
sudo ./dnet -s install -f 120 -c /opt/dnet/config.yaml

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

> **注意：** Host 网络模式仅 Linux 支持，可读取宿主机网卡的 IPv6 地址。端口映射模式下网卡获取 IPv6 不可用，请改用 URL 获取。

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
| 启动服务 | `sudo ./dnet -s start` | `.\dnet.exe -s start` |
| 停止服务 | `sudo ./dnet -s stop` | `.\dnet.exe -s stop` |
| 重启服务 | `sudo ./dnet -s restart` | `.\dnet.exe -s restart` |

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
| `-dcdnCacheTimes` | IP 不变时每隔 N 次强制同步一次 CDN，默认 `5` | `-dcdnCacheTimes 10` |
| `-ddnsCacheTimes` | IP 不变时每隔 N 次强制同步一次 DNS，默认 `5` | `-ddnsCacheTimes 10` |
| `-noweb` | 不启动 Web 界面，适合纯命令行环境           | `-noweb` |
| `-dns` | 自定义 DNS 服务器，用于解析云厂商 API 域名    | `-dns 8.8.8.8` |
| `-skipVerify` | 跳过 HTTPS 证书验证                 | `-skipVerify` |
| `-resetPassword` | 重置 Web 界面登录密码                 | `-resetPassword newpass` |
| `-u` | 升级 D-NET 到最新版本                | `-u` |
| `-v` | 查看当前版本号                       | `-v` |

---

## 升级

**二进制方式：**

```bash
sudo ./dnet -u
```

**Docker 方式：**

```bash
docker pull cxbdasheng/dnet:latest
docker stop dnet && docker rm dnet
# 重新执行 docker run 命令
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