## 常见问题
### D-NET

### DCDN
#### 1. 如何获取云厂商的 AccessKey？
- **阿里云**：访问 [RAM 访问控制](https://ram.console.aliyun.com/manage/ak) 创建 AccessKey
- **百度智能云**：访问 [安全认证](https://console.bce.baidu.com/iam/?_=1651763238057#/iam/accesslist) 创建 AccessKey
- **腾讯云**：访问 [API 密钥管理](https://console.dnspod.cn/account/token/apikey) 创建 SecretId 和 SecretKey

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
- 检查域名是否已在云厂商控制台完成归属权验证
- 检查 AccessKey 是否正确且具有 CDN 管理权限
- 查看 D-NET 日志获取详细错误信息
- 等待几分钟后刷新页面重试

#### 5. 配置完成后使用加速域名无法访问
- 检查本身 IP 地址（回源 IP）能否访问
- 检查是否路由器是否开启了防火墙
- 检查端口是否设置正确
- 检查回源协议是否设置正确

### DDNS