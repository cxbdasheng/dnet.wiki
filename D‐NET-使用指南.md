## 命令参数
| 参数                | 说明            | 示例                        |
|-------------------|---------------|---------------------------|
| `-l`              | 监听地址          | `-l :9877`                |
| `-f`              | 同步间隔时间（秒）     | `-f 600`                  |
| `-u`              | 升级当前 D-NET 版本 | `-u`                      |
| `-v`              | 查看当前 D-NET 版本 | `-v`                      |
| `-dcdnCacheTimes` | 每隔 N 次强制同步一次 CDN 记录 | `-dcdnCacheTimes 10`      |
| `-ddnsCacheTimes` | 每隔 N 次强制同步一次 DNS 记录 | `-ddnsCacheTimes 10`      |
| `-c`              | 自定义配置文件路径     | `-c /path/to/config.yaml` |
| `-noweb`          | 不启动 Web 服务    | `-noweb`                  |
| `-skipVerify`     | 跳过 HTTPS 证书验证 | `-skipVerify`             |
| `-dns`            | 自定义 DNS 服务器   | `-dns 8.8.8.8`            |
| `-resetPassword`  | 重置密码          | `-resetPassword newpass`  |

## Webhook 通知
支持 Webhook, 更新成功或不成功时, 会回调填写的 URL，支持的变量：

|  变量名   | 说明  | 举例值       |
|  ----  |----|-----------|
| #{serviceType}  | 服务类型 | DCDN、DDNS |
| #{serviceName}  | 服务名称 |      www.example.com     |
| #{serviceStatus}  | 更新结果 |     未改变、失败、成功      |

### 请求方式

- 如果 RequestBody 为空，则发送 GET 请求
- 如果 RequestBody 不为空，则发送 POST 请求

