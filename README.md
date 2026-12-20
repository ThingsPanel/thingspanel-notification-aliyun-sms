# ThingsPanel Alibaba Cloud SMS

[中文使用指南](README.zh-CN.md) · [ThingsPanel Community](https://github.com/ThingsPanel/thingspanel-backend-community)

Version 1.0.2 sends domestic Chinese SMS messages through Alibaba Cloud Dysmsapi and checks delivery automatically with ThingsPanel Community v1.4.4. This standalone Go module includes the HTTP adapter, its SDK snapshot and offline tests.

## Install and configure

1. As a platform administrator, open Resource Center → Plugins → Notifications → Alibaba Cloud SMS. Install or upgrade the plugin, grant access to the tenant and configure its channel.
2. Use a dedicated RAM identity with `dysms:SendSms` and `dysms:QuerySendDetails`. Enter the region, AccessKey ID and secret, an approved sign name and the allowed template codes, for example `["SMS_100001"]`. Replace the example with a template approved for your account. Keep credentials out of source control.
3. As a tenant administrator, create a notification policy with a domestic mobile number, select a provider template and map its parameter names to event variables. For example, `{"event":"subject"}` maps the template variable named event to the event subject. Check provider content and length limits. Publish the policy and select it on an alarm rule. Configure a recovery condition for recovery messages.
4. In Notification Center → Sending records, inspect individual deliveries. Live sends may incur charges. The [SendSms](https://help.aliyun.com/zh/sms/developer-reference/api-dysmsapi-2017-05-25-sendsms) response indicates acceptance. A matching final [QuerySendDetails](https://help.aliyun.com/zh/sms/developer-reference/api-dysmsapi-2017-05-25-querysenddetails) result indicates delivery or failure. Delivery does not establish that the recipient read the message.

Core schedules read-only checks using the original account version, phone number, date and BizId. Missing or inconclusive results never cause another SMS send. Check query permissions and channel authorization if reports stay pending. The optional MNS worker is separate and is not needed in this configuration.

## Build and test

Use Go 1.23 or later. Tests use local fixtures. The installer distributes signed releases and does not accept an arbitrary locally built executable.

```sh
go test ./...
go vet ./...
go build ./cmd/plugin
```

Licensed under Apache-2.0. See [LICENSE](LICENSE).
