# WBLink v1.7.0-preview · 正式预览版 / Pre-release

**Windows x64** · [中文教程](https://github.com/Solo-T/WBLink/blob/v1.7.0-preview/GUIDE.md) · [English guide](https://github.com/Solo-T/WBLink/blob/v1.7.0-preview/GUIDE.en.md) · [稳定版 / Stable 1.6.9](https://github.com/Solo-T/WBLink/releases/tag/v1.6.9)

在同一个 Codex 项目中，保留原默认供应商，按任务切换带 **（WBLink）** 的 CodeBuddy 模型。首次使用请先登录 Codex，运行一个安装包，按首页提示完成 CC Switch 聚合和 CodeBuddy 登录。升级保留已有勾选，若需采用本版默认线路，请在模型页点 **恢复默认** 并同步到 CC Switch。

**手动安装。** 本次仅通过 GitHub Pre-release 提供，稳定通道仍为 1.6.9。应用内版本为 1.7.0，若未来正式版同号，请手动安装正式包。

## 版本变化与选型

- 使用官方 CodeBuddy Code CLI 的 ACP 通道，支持附加工具目录、嵌套工具和跨轮结果关联。压缩回合禁用工具，无法安全恢复历史时提示补全。
- 同一轮派发失败后拦截重复提交，取消时通知 CLI 并回收工作进程。成功前核验响应模型。多次正常工具续答仍可能分别计费。
- 两批共测十条线路。六条完成各自测试，覆盖范围有差别。使用隔离的 Codex 桌面内核、CC Switch 4.0.60 和合成样本，未覆盖全部 GUI 操作、超长会话或最终账单。

| 选择 | 线路 | 1.7.0 实测 |
|---|---|---|
| 默认推荐 | GPT-6.2 Sol、Claude Sonnet 5.5 | 各 15 次提交，十步工具、非零退出识别、三轮多图、取消重建、手动压缩均通过 |
| 高成本手选 | GPT-6.3 Astra | 同组检查通过，测试账号倍率 4.34×，超长会话尚未专项复验 |
| 限定场景 | MiniMax M3.1 Flash | 文件、单图和压缩通过，仅验单图 |
| 留意耗时 | Claude Haiku 5.5、GLM-5.4 | Haiku 三轮图序通过，第三轮五次响应合计约 118 秒。GLM 仅验单图，压缩约 60 秒 |
| 暂不推荐 | Claude Opus 5.5 | 十步之后又请求一次命令，被拒绝。第三轮终答未完成，未测压缩，最长单笔约 94 秒 |
| 暂不推荐 | GPT-6 Luna、GLM-5.3 Flash IOA、DeepSeek V4.1 Flash | Luna 未复读且单图失败。GLM 第二轮换序失败。DeepSeek 跨会话第三轮未复读，重复图顺序未通过 |

**其他线路**　Echo 自动选择模型，已移出列表。Kimi K2.8 Preview 暂不推荐，默认排除，仍可手选。模型页红字提示跨轮标识可能漂移，非零退出码未真机复验。GLM-5.3-IOA 曾因 `invalid_args` 停测，修复后暂未复验。其余旧线含 GPT-6.2 Astra，1.7.0 暂未复验，优先推荐核心线路。

## English

Use CodeBuddy models marked **(WBLink)** in your existing Codex project while keeping your default provider. Sign in to Codex, run one installer and follow the home screen to set up CC Switch aggregation and sign in to CodeBuddy. Upgrades keep saved choices. To adopt the new defaults, choose **Models → Reset → Sync to CC Switch**.

**Manual installation only.** The stable channel stays on 1.6.9. This preview reports 1.7.0 in the app. If the final release uses the same version, install it manually.

- The official CodeBuddy Code CLI handles ACP requests. Additional tools, nested namespaces and results across turns are supported. Compaction disables tools and asks for full history if context cannot be recovered safely.
- WBLink checks response identity and blocks resubmission of failed dispatches within a turn. Cancellation signals the CLI and retires the worker. Legitimate tool continuations may incur separate charges.
- Six of ten routes completed their assigned checks across two batches. Coverage varied. Tests used an isolated Codex desktop engine, CC Switch 4.0.60 and synthetic samples. Full GUI workflows, extended sessions and final billing remain outside these results.

| Choice | Routes | 1.7.0 observations |
|---|---|---|
| Recommended defaults | GPT-6.2 Sol, Claude Sonnet 5.5 | 15 submissions each. Passed ten tool actions, nonzero exit detection, three image rounds, cancellation, worker restart and manual compaction |
| Higher cost | GPT-6.3 Astra | Passed the same checks at 4.34× on the test account. Extended sessions need a separate test |
| Limited coverage | MiniMax M3.1 Flash | Passed file work, single-image input and compaction. No multi-image test |
| Allow extra time | Claude Haiku 5.5, GLM-5.4 | Haiku passed image ordering. Five responses on turn three took about 118 s combined. GLM had single-image coverage and took about 60 s to compact |
| Not recommended | Claude Opus 5.5 | An extra command after ten actions was denied. Final response incomplete, compaction untested. Slowest request around 94 s |
| Not recommended | GPT-6 Luna, GLM-5.3 Flash IOA, DeepSeek V4.1 Flash | Luna missed a reread and a single image. GLM failed the second round reversal. DeepSeek missed the reread and repeated-image order on turn three across sessions |

**Other routes**　Echo auto-selects models and has been removed. Kimi K2.8 Preview is not recommended and remains opt-in with a red warning about unreliable ID recall across turns. Nonzero exit handling has not been retested live on Kimi. GLM-5.3-IOA stopped on `invalid_args` before the validation update and has not been retested since. Other older routes, including GPT-6.2 Astra, have not been revalidated for 1.7.0. Start with the recommended defaults.

## 下载与校验 / Downloads and verification

**Online** 联网下载 Python 和 Node.js。**Setup** 内含这两个运行库。两者使用模型均需联网。Setup 已在隔离配置中完成从 1.6.5 和 1.6.9 的升级及回退。Online 已用本机运行库复核文件清单，尚未完成联网安装验收。

**Online** downloads Python and Node.js. **Setup** includes both. Model access requires a connection. Setup passed isolated upgrades and rollbacks from 1.6.5 and 1.6.9. The Online file manifest was verified with local runtimes. Network installation is still unverified.

| Installer | SHA-256 | VirusTotal |
|---|---|---|
| [Online.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/WBLink-1.7.0-Windows-x64-Online.exe) · 0.92 MiB | `a1c4383354c0376f4aeca225ca7d3cf3116e276fa9fb7886fc64ef64e23c5ff6` | [Look up hash](https://www.virustotal.com/gui/file/a1c4383354c0376f4aeca225ca7d3cf3116e276fa9fb7886fc64ef64e23c5ff6/detection) |
| [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/WBLink-1.7.0-Windows-x64-Setup.exe) · 46.56 MiB | `4574ece648d6636bc1968e95df1777f66892b350a48e89e6bda5b64f916078d2` | [Look up hash](https://www.virustotal.com/gui/file/4574ece648d6636bc1968e95df1777f66892b350a48e89e6bda5b64f916078d2/detection) |

两个 EXE 均未做 Authenticode 签名，Windows SmartScreen 可能提示风险。运行前请核实来源，逐字比对 [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/SHA256SUMS.txt) 中的完整 SHA-256。若不一致，请勿运行。VirusTotal 链接仅按哈希查询，尚未核实扫描结果。

The EXEs are unsigned (no Authenticode). Windows SmartScreen may show a warning. Verify the source and compare the full SHA-256 against [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/SHA256SUMS.txt) before running. Stop if they differ. VirusTotal links look up the file hash. No scan result is claimed.

```powershell
Get-FileHash .\WBLink-1.7.0-Windows-x64-*.exe -Algorithm SHA256
```

**隐私与回退**　所选上下文、工具结果和图片经本机桥接发往官方服务。最多两个 ACP 工作进程。官方 CLI 可能缓存图片，取消请求的费用可能未知。请以官方账单为准。回退前备份选择和用量，切回原供应商，等待任务结束，撤销接入并退出，再核验并运行旧版安装包。

**Privacy and rollback**　Selected context, tool outputs and images go through the local bridge to the official service. Up to two ACP workers run concurrently. The CLI may cache images. Charges after cancellation can be unknown. Check your provider statement. Back up selections and usage, switch providers, finish active work, disconnect and quit WBLink, then verify and run the previous installer.
