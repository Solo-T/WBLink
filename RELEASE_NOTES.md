[中文教程](https://github.com/Solo-T/WBLink/blob/main/GUIDE.md) · [English guide](https://github.com/Solo-T/WBLink/blob/main/GUIDE.en.md)

- [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.3/WBLink-1.7.3-Windows-x64-Setup.exe) · 46.67 MiB · [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.3/SHA256SUMS.txt)
  - SHA-256 `0daba14e27c18319c5884d3d8a6da198ce1c10f13f4b0d52866a6536009b5ec9`

## Windows x64 正式版

**1.7.3 支持 CC Switch 4.0.61。** 改进连续派发子任务、重复图片换序和只读 MCP 授权。已有用户可在 **设置 → 检查更新** 升级。

- 仅提供内含 Python 和 Node.js 的 Setup。首次接入需要联网，请先安装 Codex 桌面端。新装目标为 CC Switch 4.0.61、CodeBuddy Code 2.191.6 和 Codex CLI 0.180.0。
- 跟随账号目录识别模型增删，已下架的模型需重新选择。跨供应商派发缺少可读正文时返回 422，可从 WBLink 父窗口派发或使用可选的本机派发工具。
- 修复跨轮重复图片的编号和隔离任务的 PowerShell 执行。高推理多图任务首次进展等待延至至少 90 秒，仍受总时限约束。三谦只读派发可单独登录授权。
- 并发槽位托管和后台省流拦截默认关闭。后台请求可能消耗积分，取消后的费用可能未知。排队超时可能返回 503。计费状态不明时不会自动重发。

**安装前请核对 SHA-256。** 安装包未做 Authenticode 签名，SmartScreen 可能提示“未知发布者”。更新清单单独签名。部分引擎曾标记旧预览包，本版文件不同，尚无本版 VirusTotal 结论。遇到告警或哈希不符请停止安装，保留防护。

## Windows x64 stable

**1.7.3 supports CC Switch 4.0.61.** Improvements cover consecutive subagent waves, reordered images and read-only MCP access. Existing users can check for updates in Settings.

- Setup includes Python and Node.js. Install Codex Desktop first. Initial setup requires internet access. New setups target CC Switch 4.0.61, CodeBuddy Code 2.191.6 and Codex CLI 0.180.0.
- Availability follows the account catalog. Removed models require explicit reselection. A cross-provider task without readable input returns 422. Start in a WBLink parent window or use the optional local dispatcher.
- Fixes cover repeated images in new orders and PowerShell execution in isolated tasks. High-effort multi-image requests get at least 90 seconds for initial progress within the overall deadline. Read-only ThreeQian dispatch supports separate OAuth login.
- Managed Codex slots and background sample blocking are off by default. Background calls may use credits. Cancellation costs may be unknown. Queue timeouts can return 503. WBLink does not resubmit when billing is uncertain.

**Verify SHA-256 before installing.** Setup has no Authenticode signature. SmartScreen may show “Unknown publisher”. The update manifest is signed separately. Some scanners flagged an earlier preview. This build has a different hash and no verified VirusTotal result. Stop on a security alert or hash mismatch. Keep protection enabled.
