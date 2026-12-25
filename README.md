# 企微 hook（wxwork_hook）

基于 [WindySha/wxwork-hook](https://github.com/WindySha/wxwork-hook)   

## 🙏 致谢

- **[WindySha/wxwork-hook](https://github.com/WindySha/wxwork-hook)** —— 本项目的基石。从注入器、HTTP 控制接口、消息回调，到 MinHook 封装、特征码扫描、`offsets.json` 版本化偏移表，再到完整的中文文档（`PROTOCOL.md` / `RE_FINDINGS.md` / `OFFSET_DISCOVERY.md` / `RUNTIME_TEST_RUNBOOK.md`），全部来自这个优秀的开源项目。感谢作者的净室实现与持续研究，让后来者不必从零啃二进制。
- 上游所依赖的开源库：[cpp-httplib](https://github.com/yhirose/cpp-httplib)、[nlohmann/json](https://github.com/nlohmann/json)、[MinHook](https://github.com/TsudaKageyu/minhook)。

如果这个 README 或本项目对你有帮助，请先给上游 wxwork-hook 点个 Star。

---

## ⚠️ 免责声明

- 本项目仅用于**互操作性研究、企业内部自动化与个人学习**，请在你有权操作的账号与设备上使用。
- 请遵守企业微信的服务条款及所在地法律法规；**禁止**用于垃圾信息群发、骚扰、诈骗或任何未授权用途。
- 使用本项目产生的一切后果由使用者自行承担，作者不对任何直接或间接损失负责。
