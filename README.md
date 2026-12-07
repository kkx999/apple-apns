# Apple APNs

## 免责声明

> 本项目仅供个人学习、技术研究及网络配置测试使用，请勿转载、二次分发、公开传播或用于商业用途。
>
> 使用者应遵守所在地适用的法律法规，不得将本项目用于任何违法违规活动。本项目按现状提供，不对使用效果、网络稳定性或兼容性作任何保证。使用者应自行评估风险，并对自身使用行为及其后果负责。
>
> 本项目为独立维护的分流配置，与 Apple 或 Shadowrocket 官方无关。

适用于 Shadowrocket（小火箭）的 Apple Push Notification service（APNs）推送分流模块。用于改善 APNs 网络连接异常导致的后台消息推送问题，例如 Telegram 锁屏时收不到通知。

## 模块地址

```text
https://raw.githubusercontent.com/kkx999/apple-apns/main/Apple-APNs.module
```

## 使用方法

1. 在 Shadowrocket 中进入「配置 → 模块」，点击右上角 +，导入上述地址。
2. 启用 Apple APNs 推送优化模块；如有旧的 APNs 模块，请先关闭，避免重复或冲突。
3. 全局路由选择「配置」，确认 APNs 规则优先于可能冲突的直连或拦截规则。
4. 断开并重新连接网络（例如开关飞行模式），再连接 Shadowrocket。
5. 若系统推送流量未进入隧道，可检查「设置 → 隧道」中的「包括 APNs」以及其所需的「包括所有网络」选项（具体名称取决于版本）。后者会扩大隧道接管范围，请留意局域网和其他应用的连接情况。
6. 锁屏后使用另一设备发送 Telegram 消息，检查通知是否及时到达；同时确认国内应用的推送和正常联网不受异常影响。

## 规则设计

- 仅包含 push.apple.com 域名后缀及 Apple 官方 APNs 文档列出的 5 个 IPv4、4 个 IPv6 网段，共 10 条规则。
- 统一使用 Shadowrocket 的 PROXY 策略，IP 规则带 no-resolve。
- 不使用 akadns.net、apple.com.edgekey.net 等宽泛 CDN 匹配。
- 不引入脚本、MITM、证书、DNS 修改或 FINAL 规则，不引用第三方远程规则。

## 注意事项

- APNs 是系统共享推送服务，无法通过这些规则仅代理 Telegram 的推送。
- 网段规则不限定端口，匹配网段内的其他连接也可能走代理。实际策略还取决于当前配置、模块顺序、隧道设置和节点状态。
- APNs 设备连接主要使用 TCP 5223，必要时使用 TCP 443；代理需支持相应 TCP 连接且不解密 APNs 流量。
- 本模块仅经过静态规则检查，尚未经过 iPhone 实机推送验证，不保证解决所有通知异常。若国内应用推送异常，可禁用本模块、恢复隧道设置并重连网络。
- 远程更新将获取 main 分支中的当前内容；更新前可在仓库查看变更记录。

## 官方参考资料

- [Apple：如果您的 Apple 设备无法收到 Apple 推送通知](https://support.apple.com/zh-cn/102266)
- [Apple：在企业网络中使用 Apple 产品](https://support.apple.com/zh-cn/101555)

本项目为独立维护的分流配置，与 Apple 或 Shadowrocket 官方无关联。
