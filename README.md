**简体中文** · [English](README.en.md)　|　[使用教程](GUIDE.md) · [常见问题](FAQ.md) · [更新日志](CHANGELOG.md) · [Releases](https://github.com/Solo-T/WBLink/releases)

<img src="assets/WBLink.png" width="64" alt="">

# WBLink

**把 Codex 额度留给最重要的任务。** 在同一个项目里，用原模型审架构，切到 CodeBuddy 补测试、查日志，改完再切回来复核。你决定何时切换，原默认供应商可以保留。

**[正式预览版 · v1.7.0-preview](https://github.com/Solo-T/WBLink/releases/tag/v1.7.0-preview)** · Windows x64 · [稳定版 1.6.9](https://github.com/Solo-T/WBLink/releases/tag/v1.6.9)

本预览版需手动安装，应用内显示 1.7.0。更新器只提示更高版本，若后续正式版同为 1.7.0，请手动安装正式包。

<details>
<summary>下载、SmartScreen 提示与文件校验</summary>

两个 EXE 均未做 Authenticode 签名，Windows SmartScreen 可能提示风险。运行前请核实来源，逐字比对 [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/SHA256SUMS.txt) 中的完整 SHA-256。若不一致，请勿运行。VirusTotal 链接仅按哈希查询，尚未核实扫描结果。

| 安装包 | SHA-256 | VirusTotal |
|---|---|---|
| [Online.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/WBLink-1.7.0-Windows-x64-Online.exe) · 0.92 MiB | `a1c4383354c0376f4aeca225ca7d3cf3116e276fa9fb7886fc64ef64e23c5ff6` | [按哈希查询](https://www.virustotal.com/gui/file/a1c4383354c0376f4aeca225ca7d3cf3116e276fa9fb7886fc64ef64e23c5ff6/detection) |
| [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/WBLink-1.7.0-Windows-x64-Setup.exe) · 46.56 MiB | `4574ece648d6636bc1968e95df1777f66892b350a48e89e6bda5b64f916078d2` | [按哈希查询](https://www.virustotal.com/gui/file/4574ece648d6636bc1968e95df1777f66892b350a48e89e6bda5b64f916078d2/detection) |

</details>

macOS 计划中。无需手填 API Key 或配置数据库。

![在同一项目中按任务切换模型的示意图](assets/workflow.png)

## 三步上手

1. 先登录 Codex。选一个安装包，Online 联网准备运行库，Setup 内含运行库。
2. 在 WBLink 首页准备 CC Switch，登录 CodeBuddy。首次聚合如需确认，保留原默认供应商。
3. 重启 Codex，在模型选择器里选择带 **（WBLink）** 的模型。先用不含项目数据的小任务试一下。

## 按任务选线路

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

可在设置中撤销接入。升级前请阅读[校验与回退操作](GUIDE.md)。
