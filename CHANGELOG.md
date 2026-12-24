**简体中文** · [English](CHANGELOG.en.md)　|　[首页](README.md) · [使用教程](GUIDE.md) · [常见问题](FAQ.md) · [Releases](https://github.com/Solo-T/WBLink/releases)

# WBLink 更新日志

## [1.7.3](https://github.com/Solo-T/WBLink/releases/tag/v1.7.3) · Windows x64

- 仅提供内含 Python 和 Node.js 的 Setup。首次接入需要联网，请先安装 Codex 桌面端。新装目标为 CC Switch 4.0.61、CodeBuddy Code 2.191.6 和 Codex CLI 0.180.0。
- 跟随账号目录识别模型增删，已下架的模型需重新选择。跨供应商派发缺少可读正文时返回 422，可从 WBLink 父窗口派发或使用可选的本机派发工具。
- 修复跨轮重复图片的编号和隔离任务的 PowerShell 执行。高推理多图任务首次进展等待延至至少 90 秒，仍受总时限约束。三谦只读派发可单独登录授权。
- 并发槽位托管和后台省流拦截默认关闭。后台请求可能消耗积分，取消后的费用可能未知。排队超时可能返回 503。计费状态不明时不会自动重发。

## [1.7.2](https://github.com/Solo-T/WBLink/releases/tag/v1.7.2) · Windows x64

**在模型页搜 `6.3` 就能找到 GPT-6.3 Astra。** 新安装默认勾选并置顶 GPT-6.2 Sol、Claude Sonnet 5.5、GPT-6.3 Astra 和 Claude Haiku 5.5。可按名称或模型 ID 搜索，搜索时保留其他勾选。若未列出，请确认 CodeBuddy 登录账号有该模型权限，再点 **刷新**。

升级会保留原有选择。想切换到这四条，请在 **模型 → 恢复默认** 后核对勾选，点击 **同步到 CC Switch**，再按提示重启 Codex。实际可选项取决于账号目录和线路状态。Astra 倍率较高，Haiku 处理多张图片时请核对顺序。

默认选择依据 1.7.1 四条线路的真机结果。1.7.2 验证了搜索、勾选、同步和升级回滚，未重新调用模型。

## [1.7.1](https://github.com/Solo-T/WBLink/releases/tag/v1.7.1) · Windows x64

新增四路并发和长等待进度事件。改进工具续答、手动压缩与同一轮失败后的重复提交保护。隔离测试验证了 3 个目标模型的子代理调度和只读 MCP，业务工具权限仍需自行确认。

在本次验证的 Codex 0.179.0 子代理选择器中，最多显示 16 项。保留前 9 个官方模型后，已勾选且可用的 WBLink 线路按以下顺序优先显示。排序不会替你启用模型。

1. GPT-6.2 Sol
2. Claude Sonnet 5.5
3. GPT-6.3 Astra
4. Claude Haiku 5.5
5. MiniMax M3.1 Flash
6. GLM-5.4
7. GPT-6.2 Astra

其余已同步模型仍可按完整 ID 调用。测试目录的第 17 位通过了 `codex -m "ccs-wblink/claude-sonnet-4.6"`。请先确认本机有该 ID。

本机 HTTP 分段复测，每组每版 2,900 次。对比 1.7.0，内存组总 P99 从 23.35 降至 23.09 ms，落盘组从 31.69 降至 21.48 ms。内存组建连 P99 增加 1.28 ms，解析、派发和写回均改善。此前一次总 P99 回退 1.23 ms，按建连调度取证单独豁免。数据不含云端推理。

日常优先 **GPT-6.2 Sol、Claude Sonnet 5.5**。GPT-6.3 Astra 成本较高。Claude Haiku 5.5 首次换序识图出错，独立复核通过，建议人工核对顺序。MiniMax M3.1 Flash 此前仅验单图，GLM-5.4 压缩曾偏慢。Opus 5.5、Luna、GLM-5.3 Flash 和 DeepSeek V4.1 Flash 暂不推荐。Kimi K2.8 Preview 跨轮标识可能漂移，非零退出码未真机复验。Echo 已移除。其他线路未完成本版全套验证。

## 1.7.0 · 正式预览版

**[正式预览版 · v1.7.0-preview](https://github.com/Solo-T/WBLink/releases/tag/v1.7.0-preview)** · Windows x64 · [当时的稳定版 1.6.9](https://github.com/Solo-T/WBLink/releases/tag/v1.6.9)

本预览版需手动安装，应用内显示 1.7.0。更新器只提示更高版本，若后续正式版同为 1.7.0，请手动安装正式包。

<details>
<summary>下载、SmartScreen 提示与文件校验</summary>

两个 EXE 均未做 Authenticode 签名，Windows SmartScreen 可能提示风险。运行前请核实来源，逐字比对 [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/SHA256SUMS.txt) 中的完整 SHA-256。若不一致，请勿运行。VirusTotal 链接仅按哈希查询，尚未核实扫描结果。

| 安装包 | SHA-256 | VirusTotal |
|---|---|---|
| [Online.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/WBLink-1.7.0-Windows-x64-Online.exe) · 0.92 MiB | `a1c4383354c0376f4aeca225ca7d3cf3116e276fa9fb7886fc64ef64e23c5ff6` | [按哈希查询](https://www.virustotal.com/gui/file/a1c4383354c0376f4aeca225ca7d3cf3116e276fa9fb7886fc64ef64e23c5ff6/detection) |
| [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/WBLink-1.7.0-Windows-x64-Setup.exe) · 46.56 MiB | `4574ece648d6636bc1968e95df1777f66892b350a48e89e6bda5b64f916078d2` | [按哈希查询](https://www.virustotal.com/gui/file/4574ece648d6636bc1968e95df1777f66892b350a48e89e6bda5b64f916078d2/detection) |

</details>

- 使用官方 CLI 的 ACP 入口，识别附加工具目录、嵌套命名空间和工具结果关联。压缩时禁用工具执行，无法恢复上下文时明确要求补全历史。
- 同一轮已派发失败的请求拦截重入。取消时通知 CLI 并回收对应工作进程，成功前核验响应模型。
- 根据账号本地目录选择模型。两批核心验收覆盖十条线路，六条完成各自项目，覆盖范围不同。验收使用真实桌面内核、合成文件与图片，未覆盖全部图形界面操作。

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

回退步骤见[使用教程](GUIDE.md)。以下旧版记录仅适用于当时版本。

## [1.6.9](https://github.com/Solo-T/WBLink/releases/tag/v1.6.9) · 子智能体与工具调用

- 改进 Codex v2 子任务的首发、追加和结果回传。请从 WBLink 模型发起。若发起方没有提供可读正文，WBLink 会在调用 CodeBuddy 前停止。
- 修复单次只读目录查询可能被重复执行的问题。优化多轮工具调用与图片传输，补充缓存读写统计。切换模型可能触发额外的上下文压缩，失败请求也可能计费。
- 当前默认推荐 8 条线路，升级保留原有选择。模型页可查看分项实测和已知问题。原始音视频直传仍不可用，媒体生成工具可能单独收费。

**升级**　等当前任务结束，在 **设置 → 检查更新** 下载并重启 WBLink。核对模型选择，同步到 CC Switch，保存工作后完全退出并重开 Codex。

## [1.6.8](https://github.com/Solo-T/WBLink/releases/tag/v1.6.8) · CodeBuddy 媒体工具与线路验收

- 支持生图、改图、文生视频和单图生成短视频。每次由 WBLink 弹窗确认，生成可能另行计费。[媒体教程](GUIDE.md#media)
- 增加媒体请求跨重连、跨模型防重，优化多轮工具调用和图片传输。
- 18 条推荐加入 Hy4 和 Claude Opus 5.5。两条 Gemini 线路经 CLI 直传音视频未通过，保留手选并标明问题。升级保留已有勾选。

## [1.6.7](https://github.com/Solo-T/WBLink/releases/tag/v1.6.7) · 线路压测与模型推荐

- 适配 CC Switch 4.0.60 与 Codex 0.179 的工具调用和多轮结果传递。首次辅助安装会校验 4.0.60 官方 MSI，已有安装保持不变。
- 模型页新增 **推荐 · 压测通过** 标记。18 条推荐线路通过连续十次工具调用、图片输入、96 轮合成历史与本地音视频工具联测。已知问题用红字提示。测试有明确范围，实际速度、模型和费用取决于账号、网络与上游服务。
- 升级保留原有勾选。要使用新推荐，在 **模型 → 恢复默认 → 同步到 CC Switch** 后按提示重启 Codex。升级 WBLink 请在任务结束后使用 **设置 → 检查更新**。

## [1.6.6](https://github.com/Solo-T/WBLink/releases/tag/v1.6.6) · Astra 多轮工具调用与重试提示

- 改善 Astra 连续调用工具后的回复。WBLink 会把能准确识别的历史调用还原为工具名和参数，减少模型照抄内部调用格式的机会。
- 当 Codex 自动重试时，WBLink 会拦截命中的重复请求，并保留首次失败的原因，例如工具未声明或参数格式错误。正常的工具续轮仍可能分别计费。
- 在 1.6.5 中等待任务结束，再打开 **设置 → 检查更新 → 下载更新 → 重启更新**。无需重新配置 CC Switch。

## [1.6.5](https://github.com/Solo-T/WBLink/releases/tag/v1.6.5) · 托盘窗口还原

- 修复最小化后单击托盘图标或双击桌面快捷方式仍看不到面板的问题。点 × 继续隐藏到托盘。
- 旧版无法打开时，等任务完成，右键托盘退出，再运行新安装器。可正常打开时，用 **设置 → 检查更新 → 下载更新 → 重启更新**。

## [1.6.4](https://github.com/Solo-T/WBLink/releases/tag/v1.6.4) · 强退恢复

- 在任务管理器结束窗口进程后，后台会等正在进行的任务完成再释放端口。
- 安装器能识别标准安装的 1.6.3 遗留服务，核对归属后请求正常退出。

## [1.6.3](https://github.com/Solo-T/WBLink/releases/tag/v1.6.3) · 模型目录和外观

- 重启更新时，新窗口会等待旧窗口退出。Codex 中的模型名统一保留一个 `（WBLink）` 后缀。
- 模型页采用 CodeBuddy CLI 最近写入本机的完整目录，沿用其名称与顺序。**模型 → 刷新** 重读目录。同步前请核对不可用的线路。
- 新增独立的 W 图标。**设置 → 外观** 可选浅色或深色，默认浅色，重开后保留选择。

## [1.6.2](https://github.com/Solo-T/WBLink/releases/tag/v1.6.2) · 首页状态

- 修复 CC Switch 重新排版配置引起的误报，聚合完成后刷新首页。重开 Codex 后清除过期的重启提示。

## [1.6.1](https://github.com/Solo-T/WBLink/releases/tag/v1.6.1) · 界面语言

- **设置 → 语言** 支持跟随系统、简体中文和 English。跟随系统时，中文 Windows 使用简体中文，其他系统语言使用英语。切换立即生效并保存在本机，不改变模型或会话。

## [1.6.0](https://github.com/Solo-T/WBLink/releases/tag/v1.6.0) · Windows 预发布版

- 提供 Windows 托盘窗口、CC Switch 接入、模型勾选和本机用量统计。
