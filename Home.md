# APIBalance Wiki

安卓端多服务商 AI API 余额与套餐配额查询工具的长期参考资料。这里只放**不随版本变化**的内容——文档站会随版本更新，Wiki 记录的是底层事实。

## 快速入口

| 想去哪 | 地址 |
|---|---|
| 使用文档（安装、报错、权限） | <https://rxhrxh520.github.io/APIBalance/> |
| 下载最新 APK | <https://github.com/RXHrxh520/APIBalance/releases/latest> |
| 反馈问题 | <https://github.com/RXHrxh520/APIBalance/issues> |
| 版本公告与交流 | <https://github.com/RXHrxh520/APIBalance/discussions> |
| 交流群 | QQ 235492286 |

## Wiki 页面

- **[服务商支持矩阵](服务商支持矩阵)** —— 8 家服务商分别能查到什么、用哪种 Key
- **[版本与下载说明](版本与下载说明)** —— 版本命名、签名、架构差异、如何验证安装包
- **[常见问题索引](常见问题索引)** —— 按现象找对应文档页
- **[开发与贡献约定](开发与贡献约定)** —— 提交规范、版权头、多语言要求
- **[发布流程](发布流程)** —— 从改版本号到发 Release 的固定顺序

## 这个项目是什么

一个只查余额的本地工具：把 DeepSeek、Kimi、智谱 GLM、Anthropic、火山方舟、Kimi Code、GLM Coding、Codex 的余额与套餐剩余放进一个界面。

- 密钥经 Android Keystore + AES/GCM 加密，只存本机；
- 请求只发往各家官方 API，无中转服务器；
- 不做请求转发、不做代理池、不碰对话内容；
- AGPL-3.0，永久免费开源。
