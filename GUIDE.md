**简体中文** · [English](GUIDE.en.md)　|　[首页](README.md) · [常见问题](FAQ.md) · [更新日志](CHANGELOG.md) · [Releases](https://github.com/Solo-T/WBLink/releases)

# WBLink 1.7.0 · Windows 使用教程

**[正式预览版 · v1.7.0-preview](https://github.com/Solo-T/WBLink/releases/tag/v1.7.0-preview)** · Windows x64 · [稳定版 1.6.9](https://github.com/Solo-T/WBLink/releases/tag/v1.6.9)

本预览版需手动安装，应用内显示 1.7.0。更新器只提示更高版本，若后续正式版同为 1.7.0，请手动安装正式包。

两个 EXE 均未做 Authenticode 签名，Windows SmartScreen 可能提示风险。运行前请核实来源，逐字比对 [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/SHA256SUMS.txt) 中的完整 SHA-256。若不一致，请勿运行。VirusTotal 链接仅按哈希查询，尚未核实扫描结果。

| 安装包 | SHA-256 | VirusTotal |
|---|---|---|
| [Online.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/WBLink-1.7.0-Windows-x64-Online.exe) · 0.92 MiB | `a1c4383354c0376f4aeca225ca7d3cf3116e276fa9fb7886fc64ef64e23c5ff6` | [按哈希查询](https://www.virustotal.com/gui/file/a1c4383354c0376f4aeca225ca7d3cf3116e276fa9fb7886fc64ef64e23c5ff6/detection) |
| [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/WBLink-1.7.0-Windows-x64-Setup.exe) · 46.56 MiB | `4574ece648d6636bc1968e95df1777f66892b350a48e89e6bda5b64f916078d2` | [按哈希查询](https://www.virustotal.com/gui/file/4574ece648d6636bc1968e95df1777f66892b350a48e89e6bda5b64f916078d2/detection) |

## 安装前

请先在 Windows x64 上登录 Codex，确认能看到原来的模型，并准备有 CodeBuddy Code CLI 权限的账号。已有 CC Switch 的用户可以保留配置。本次验收使用 CC Switch 4.0.60 和 CodeBuddy Code CLI 2.191.3。

从上表下载一个安装包和同版 `SHA256SUMS.txt`。网络稳定选 **Online**（约 0.92 MiB），下载运行环境困难选 **Setup**（约 46.56 MiB，内含 Python 与 Node.js）。两者首次登录和使用模型均需联网。在下载目录打开 PowerShell，执行下方命令。逐字核对相应文件的哈希，不一致时不要打开。

```powershell
Get-FileHash .\WBLink-1.7.0-Windows-x64-*.exe -Algorithm SHA256
```

## 首次接入

1. **启动 WBLink。** 按首页提示准备运行组件。若缺少 CC Switch，完成安装向导并启动一次。点 **登录 CodeBuddy**，在官方窗口授权。检测到目录后核对可用模型。
2. **确认聚合。** 若首页已显示同步数量，直接继续。如提示等待首次确认，打开 CC Switch 的 **Codex → 聚合**，将 WBLink 加入列表，切换到聚合模式并保留原默认供应商。原来使用官方账号时保留 OpenAI Official。
3. **保存工作并重启 Codex。** 选择带 **（WBLink）** 的模型。先发一条无敏感数据的短题，检查 WBLink 用量页中的模型与结果。首次测试也可能消耗积分。

## 日常使用

- **模型** 中点刷新查看本机目录。升级会保留已有选择。希望使用本版推荐时，点 **恢复默认**，核对勾选后点 **同步到 CC Switch**。有提示时重启 Codex。
- **用量** 显示本地记录。一次对话可包含多次工具续答，按上游回执核对积分。长任务建议先检查工具返回和变更，再批准下一步。
- **设置** 可切换语言、浅深色及检查更新。关闭窗口留在托盘，点击托盘图标可还原。真正停止服务请使用退出命令。

| 选择 | 线路 | 1.7.0 实测 |
|---|---|---|
| 默认推荐 | GPT-6.2 Sol、Claude Sonnet 5.5 | 各 15 次提交，十步工具、非零退出识别、三轮多图、取消重建、手动压缩均通过 |
| 高成本手选 | GPT-6.3 Astra | 同组检查通过，测试账号倍率 4.34×，超长会话尚未专项复验 |
| 限定场景 | MiniMax M3.1 Flash | 文件、单图和压缩通过，仅验单图 |
| 留意耗时 | Claude Haiku 5.5、GLM-5.4 | Haiku 三轮图序通过，第三轮五次响应合计约 118 秒。GLM 仅验单图，压缩约 60 秒 |
| 暂不推荐 | Claude Opus 5.5 | 十步之后又请求一次命令，被拒绝。第三轮终答未完成，未测压缩，最长单笔约 94 秒 |
| 暂不推荐 | GPT-6 Luna、GLM-5.3 Flash IOA、DeepSeek V4.1 Flash | Luna 未复读且单图失败。GLM 第二轮换序失败。DeepSeek 跨会话第三轮未复读，重复图顺序未通过 |

**其他线路**　Echo 自动选择模型，已移出列表。Kimi K2.8 Preview 暂不推荐，默认排除，仍可手选。模型页红字提示跨轮标识可能漂移，非零退出码未真机复验。GLM-5.3-IOA 曾因 `invalid_args` 停测，修复后暂未复验。其余旧线含 GPT-6.2 Astra，1.7.0 暂未复验，优先推荐核心线路。

### 数据与费用

`Codex → CC Switch → 本机 WBLink → CodeBuddy Code CLI（ACP）→ 官方服务`

WBLink 最多同时运行两个 ACP 工作进程。项目方不设中转服务器。所选上下文、工具结果和图片会发给官方服务，请先确认有权发送。官方 CLI 管理登录，可能在本机缓存图片。WBLink 用本地 `usage.jsonl` 记录用量。取消请求的费用可能未知，实际扣费请核对官方账单。

独立闭源工具，与各平台无官方隶属关系。第三方许可见安装目录的 `Licenses` 和运行库许可文件。

## 撤销接入与回退

先备份模型选择和用量，切回原供应商，等任务结束。点 **设置 → 撤销接入**，确认其他聚合成员仍在，再点 **退出 WBLink**。如需降级，从 Releases 下载并核对旧版安装包，运行后核对版本、默认供应商与模型列表。不要删除 CC Switch 数据库。
