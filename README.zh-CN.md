# ThingsPanel 阿里云短信

[English](README.md) · [社区版](https://github.com/ThingsPanel/thingspanel-backend-community)

插件 1.0.2 用于中国大陆模板短信，配合社区版 v1.4.4 自动查询送达结果。

## 平台管理员

1. 打开资源中心 → 插件 → 消息通知 → 阿里云短信，安装或升级，再给租户授权。
2. 在配置渠道中填写地域、已审核签名、访问密钥及模板白名单，例如 `["SMS_100001"]`。请替换为自己审核通过的模板代码。使用独立 RAM 账号，授予 `dysms:SendSms` 和 `dysms:QuerySendDetails`。密钥仅保存在平台配置中。
3. 校验、保存并启用渠道。实际发送可能产生费用。校验配置不会验证运营商送达情况。

## 租户管理员

在通知中心新建策略，选择短信渠道、手机号和已批准的供应商模板。参数名必须匹配阿里云模板，例如 `{"event":"subject"}` 将告警标题填入 event。国内短信无需语言字段。策略发布后，在设备告警规则中选择该策略并配置触发和恢复条件。

在发送记录中展开投递明细查看状态。服务商受理后，系统依据原渠道版本、手机号、发送日期和 BizId 自动查询。[送达状态查询说明](https://help.aliyun.com/zh/sms/developer-reference/api-dysmsapi-2017-05-25-querysenddetails)。查询不会重复发送。长期等待时检查查询权限、渠道状态及授权。已送达不代表已读。默认流程无需单独配置 MNS。

## 本地开发

Go 1.23 及以上版本。执行 `go test ./...`、`go vet ./...` 和 `go build ./cmd/plugin`。测试使用本地模拟服务。安装器只加载通过签名校验的发布包。

代码遵循 [Apache-2.0](LICENSE)。
