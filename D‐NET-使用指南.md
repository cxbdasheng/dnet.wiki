## 命令参数
| 参数 | 说明 | 示例                        |
|------|------|---------------------------|
| `-l` | 监听地址 | `-l :9877`                |
| `-f` | 同步间隔时间（秒） | `-f 600`                  |
| `-dcdnCacheTimes` | 间隔 N 次与服务商比对 | `-dcdnCacheTimes 10`      |
| `-c` | 自定义配置文件路径 | `-c /path/to/config.yaml` |
| `-noweb` | 不启动 Web 服务 | `-noweb`                  |
| `-skipVerify` | 跳过 HTTPS 证书验证 | `-skipVerify`             |
| `-dns` | 自定义 DNS 服务器 | `-dns 8.8.8.8`            |
| `-resetPassword` | 重置密码 | `-resetPassword newpass`  |


## Webhook 通知