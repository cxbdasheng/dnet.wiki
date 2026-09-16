D-NET WebHook 是一个通用的事件回调通知机制，**在更新同步完成后将结果推送到任意支持 HTTP 接收的渠道**（钉钉、飞书、Server酱、Discord 等）。

支持 GET / POST 两种方式，请求体使用变量占位符，发送时由 D-NET 自动替换为当次同步的实际值；适合**获悉 IP 变更、对接告警系统**等场景。当前保存一组全局 Webhook 配置；需要多渠道通知时，可由接收端再分发。

---

## 配置流程

```mermaid
graph LR
    A[选择通知渠道] --> B[获取渠道 Webhook URL]
    B --> C[在 D-NET 配置 URL/RequestBody]
    C --> D[点击 测试 验证连通性]
    D --> E[保存生效]
```

---

## 基础配置

访问 D-NET 管理界面，进入 **Webhook 配置** 页面，填写以下字段：

| 字段 | 说明 | 示例 |
|------|------|------|
| 启用 Webhook | 是否开启通知功能 | 勾选 |
| URL | 渠道提供的 Webhook 地址（支持变量） | `https://oapi.dingtalk.com/robot/send?access_token=xxx` |
| Headers | 额外请求头，**每行一对** `Key: Value` | `Authorization: Bearer your-token` |
| RequestBody | 请求体模板，支持变量替换 | 见下方[通知渠道示例](#通知渠道示例) |

请求方式由 RequestBody 决定：

| RequestBody | 请求方法 | Content-Type |
|-------------|---------|--------------|
| 留空 | `GET` | `application/x-www-form-urlencoded` |
| 合法 JSON | `POST` | `application/json` |
| 其他文本 | `POST` | `application/x-www-form-urlencoded` |

> **测试：** 配置后可点击界面上的「测试 Webhook」按钮，立即发送一条模拟通知验证连通性。

## 触发时机

开启全局 Webhook 后，由 DCDN / DDNS 的同步结果决定是否发送，DPF / DWS 运行故障及 DSSL 申请、续期和到期状态不发送这类同步通知，请查看对应模块状态和日志。

| 情况 | 行为 |
| --- | --- |
| 首次或配置提交后的同步、动态 IP 变化 | 成功结果可触发通知；单纯开始同步或初始化失败不保证通知 |
| 常规轮询未改变 | 不发送 |
| 动态 IP 未变，仅计数器到期的强制同步成功 | 不发送 |
| DCDN 更新失败 | 失败累计到 3 次发送，发送后失败计数清零；成功也清零。IP 获取失败或初始化失败不属于此更新失败计数 |
| DDNS 单条记录更新失败或动态 IP 获取失败 | 达到 3 次后，每次符合条件的失败可继续通知，成功后清零；配置初始化失败不保证计入 |

这里的失败次数不是简单的轮询次数，也不保证只在故障首次出现时告警。DDNS 按配置组汇总需通知的记录，状态可能为「部分失败 (成功: N, 失败: M)」，服务名称附带记录类型。

静态记录不遵循动态 IP 缓存跳过规则，可能重复产生成功通知；请结合服务商实现和日志判断。

---

## 支持的变量

URL 和 RequestBody 中可使用以下占位符，D-NET 会在发送前自动替换：

| 变量名 | 说明 | 示例值 |
|--------|------|--------|
| `#{serviceType}` | 服务类型 | `DCDN`、`DDNS` |
| `#{serviceName}` | 服务名称（域名） | `ddns.example.com` |
| `#{serviceStatus}` | 更新结果 | `成功`、`失败`，DDNS 也可能为部分失败 |
| `#{changeDetail}` | 本次变更明细（旧值→新值，多条以 `; ` 分隔，无变更时为空） | `A: 1.1.1.1 -> 2.2.2.2`；`ipv4url(https://api4.ipify.org): 1.1.1.1 -> 2.2.2.2` |
| `#{timestamp}` | 时间戳 | `20060102150405` |
| `#{datetime}` | 日期时间 | `2006-01-02 15:04:05` |
| `#{hostname}` | 主机名 | `my-host` |

> **模板替换限制：** 当前使用直接文本替换，不自动做 JSON 字符串转义。即使占位符放在引号内，变量包含引号、反斜杠或换行时仍可能使 JSON 无效。测试应覆盖真实服务名称及变更明细，不能仅凭模拟通知成功判断所有内容都可发送。
>
> `Headers` 不做变量替换；当前解析器要求每行只有一个分隔冒号，含额外冒号的值会被忽略。`Content-Type` 最终由替换后的请求体自动决定，手填同名 Header 不会覆盖它。

---

## 通知渠道示例

### 钉钉机器人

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

---

### 飞书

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

---

### Server酱

**接入步骤：**

1. 登录 [Server酱](https://sct.ftqq.com/) 获取 `SendKey`；
2. 在 D-NET 的 URL 字段中填入完整地址（含查询参数），RequestBody 留空（发送 GET 请求）。

**URL：**

```
https://sctapi.ftqq.com/[SendKey].send?title=D-NET通知&desp=#{serviceName} - #{serviceStatus} - #{changeDetail}
```

---

### pushplus 推送加

**接入步骤：**

1. 登录 [pushplus](https://www.pushplus.plus/push1.html) 获取 `token`；
2. URL 填 `https://www.pushplus.plus/send`，RequestBody 填入下方 JSON。

**RequestBody：**

```json
{
  "token": "your token",
  "title": "D-NET 同步通知",
  "content": "#### D-NET 同步通知 \n - 服务类型：#{serviceType} \n - 服务名称：#{serviceName} \n - 更新结果：#{serviceStatus} \n - 变更明细：#{changeDetail} \n - 主机名称：#{hostname} \n - 通知时间：#{datetime} \n"
}
```

---

### Discord

**接入步骤：**

1. 任意 Discord 客户端 → 服务器 → 频道设置 → 整合 → 查看 Webhook → 新 Webhook → 复制 Webhook 网址；
2. 把复制到的网址填入 D-NET 的 URL 字段。

**RequestBody：**

```json
{
  "content": "D-NET 同步通知",
  "embeds": [
    {
      "description": "#### D-NET 同步通知 \n - 服务类型：#{serviceType} \n - 服务名称：#{serviceName} \n - 更新结果：#{serviceStatus} \n - 变更明细：#{changeDetail} \n - 主机名称：#{hostname} \n - 通知时间：#{datetime}",
      "color": 15258703,
      "author": {"name": "D-NET"},
      "footer": {"text": "D-NET #{serviceStatus}"}
    }
  ]
}
```

---

### 微信

通过 [微信 ClawBot 协议](https://www.npmjs.com/package/@tencent-weixin/openclaw-weixin) 推送消息到微信。

**接入步骤：**

1. 通过协议获取 `$your_bot_token` 与 `$your_user_id`，可参考 [weixin-bot-api](https://github.com/hao-ji-xing/openclaw-weixin/blob/main/weixin-bot-api.md)；
2. URL 填 `https://ilinkai.weixin.qq.com/ilink/bot/sendmessage`；
3. 配置 Headers 与 RequestBody。

**Headers：**

```
Content-Type: application/json
AuthorizationType: ilink_bot_token
Authorization: Bearer $your_bot_token
iLink-App-Id: bot
iLink-App-ClientVersion: 131335
```

**RequestBody：**

```json
{
  "msg": {
    "from_user_id": "",
    "to_user_id": "$your_user_id@im.wechat",
    "client_id": "dnet-#{timestamp}",
    "message_type": 2,
    "message_state": 2,
    "item_list": [
      {
        "type": 1,
        "text_item": {
          "text": "📡 D-NET 同步通知\n   服务类型：#{serviceType}\n   服务名称：#{serviceName}\n   更新结果：#{serviceStatus}\n   变更明细：#{changeDetail}\n   主机名称：#{hostname}\n   通知时间：#{datetime}"
        }
      }
    ]
  },
  "base_info": {
    "channel_version": "2.1.7"
  }
}
```
---

## 常见问题

> **Q：保存配置后没收到通知？**
> 1. 检查是否勾选「启用 Webhook」；
> 2. 按上方触发时机确认本轮结果是否需要通知；动态 IP 未变的周期强制同步成功不会发送；
> 3. 进入 **日志** 页面查看 `webhook` 类型日志，定位失败原因。

> **Q：钉钉/飞书提示「关键词不匹配」？**
> 渠道的安全策略要求 RequestBody 中必须出现已配置的自定义关键词，请确认模板中包含关键词（示例中默认使用 `D-NET`）。

> **Q：`#{changeDetail}` 内容为空？**
> 变更明细主要来自动态 IP 探测。静态记录、IP 获取失败等情况可能为空；首次动态探测可能只有新值、没有旧值。IP 未变化的计数器强制同步成功通常不通知，不能用该通知判断计数器是否运行。
