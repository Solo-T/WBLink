[中文教程](https://github.com/Solo-T/WBLink/blob/main/GUIDE.md) · [English guide](https://github.com/Solo-T/WBLink/blob/main/GUIDE.en.md)

**安全提示：两个 EXE 均未做 Authenticode 签名。** Windows SmartScreen 可能显示“未知发布者”或“Windows 已保护你的电脑”。请只从本仓库下载并核对完整 SHA-256。校验不符请停止。更新清单另有数字签名。**VirusTotal 待补扫**，下方链接仅供按哈希查询，尚无已核实的扫描结论。

**Both EXEs are unsigned (no Authenticode).** Windows SmartScreen may show “Unknown publisher” or “Windows protected your PC”. Download only from this repository and compare the full SHA-256. Stop if it differs. The update manifest is signed separately. **VirusTotal scans are pending.** The links below are hash lookups only. No scan result has been verified.

## 1.7.1 中文 · Windows x64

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

- [Online.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.1/WBLink-1.7.1-Windows-x64-Online.exe) · 0.96 MiB · [VirusTotal](https://www.virustotal.com/gui/file/664259982634946df1f31e27940d21f8172cf09d2d07dc7ffd4a5f94490e4f13/detection)
  - SHA-256 `664259982634946df1f31e27940d21f8172cf09d2d07dc7ffd4a5f94490e4f13`
- [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.1/WBLink-1.7.1-Windows-x64-Setup.exe) · 46.60 MiB · [VirusTotal](https://www.virustotal.com/gui/file/9c7ef27efe26380cb1da255315d0420808ab696b9e037569cf27166485c3b75b/detection)
  - SHA-256 `9c7ef27efe26380cb1da255315d0420808ab696b9e037569cf27166485c3b75b`
- [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.1/SHA256SUMS.txt)

Codex → CC Switch → 本机 WBLink → CodeBuddy Code CLI（ACP）→ 官方服务。WBLink 最多并发 4 个 ACP 工作进程。项目方不设中转。所选上下文、图片和工具结果会发往上游，请先确认有权发送。官方 CLI 可能在本机缓存图片。用量页依据本地 `usage.jsonl`，取消费用可能未知，最终以官方账单为准。

备份模型选择和用量，切回原供应商，等任务结束。关闭自动更新，选择 **设置 → 撤销接入**，确认其他聚合成员仍在，再点 **退出 WBLink**。从 Releases 下载并核对原版安装包，运行后检查版本和模型。1.7.0-preview 显示为 1.7.0。不要删除 CC Switch 数据库。

---

## 1.7.1 English · Windows x64

Four concurrent workers and progress events for long waits. Improved tool continuation, manual compaction and duplicate prevention after a failed turn. Isolated tests covered three subagent target models and read-only MCP. Confirm permissions for your own business tools.

The Codex 0.179.0 subagent picker showed up to 16 entries in our tests. With nine official entries first, the next seven slots prioritize the following enabled, available routes. Ordering never enables a model.

1. GPT-6.2 Sol
2. Claude Sonnet 5.5
3. GPT-6.3 Astra
4. Claude Haiku 5.5
5. MiniMax M3.1 Flash
6. GLM-5.4
7. GPT-6.2 Astra

Use a full ID for a synced model outside the list. Entry 17 worked with `codex -m "ccs-wblink/claude-sonnet-4.6"` in our test catalog. Check that the ID exists in yours.

Local HTTP replay used 2,900 requests per version and configuration. Compared with 1.7.0, total P99 fell from 23.35 to 23.09 ms in memory and from 31.69 to 21.48 ms with persistence. In memory, connection P99 rose 1.28 ms while parsing, dispatch and writing improved. A prior 1.23 ms total P99 regression received a limited waiver after tracing connection scheduling. These measurements exclude cloud inference.

Start with **GPT-6.2 Sol or Claude Sonnet 5.5**. GPT-6.3 Astra can cost more. Claude Haiku 5.5 missed a reordered image pair once and passed a fresh run. Check image order yourself. Earlier tests covered only single images on MiniMax M3.1 Flash and saw slow compaction on GLM-5.4. We do not recommend Opus 5.5, Luna, GLM-5.3 Flash or DeepSeek V4.1 Flash. Kimi K2.8 Preview may lose identifiers across turns. Nonzero exits remain unverified on Kimi. Echo has been removed. Other routes lack full validation on this version.

- [Online.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.1/WBLink-1.7.1-Windows-x64-Online.exe) · 0.96 MiB · [VirusTotal](https://www.virustotal.com/gui/file/664259982634946df1f31e27940d21f8172cf09d2d07dc7ffd4a5f94490e4f13/detection)
  - SHA-256 `664259982634946df1f31e27940d21f8172cf09d2d07dc7ffd4a5f94490e4f13`
- [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.1/WBLink-1.7.1-Windows-x64-Setup.exe) · 46.60 MiB · [VirusTotal](https://www.virustotal.com/gui/file/9c7ef27efe26380cb1da255315d0420808ab696b9e037569cf27166485c3b75b/detection)
  - SHA-256 `9c7ef27efe26380cb1da255315d0420808ab696b9e037569cf27166485c3b75b`
- [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.1/SHA256SUMS.txt)

Codex → CC Switch → local WBLink → CodeBuddy Code CLI (ACP) → official service. WBLink supports up to four concurrent ACP workers. The project runs no relay. Selected context, images and tool outputs go upstream. Send only authorized data. The official CLI may cache images locally. Usage comes from local `usage.jsonl`. Cancellation costs can be unknown. Check your provider’s bill.

Back up model selections and usage, switch to the original provider and finish active tasks. Disable automatic updates, undo integration in Settings, check that other members remain and quit WBLink. Verify and run your previous installer from Releases, then check the version and models. The 1.7.0 preview shows 1.7.0. Keep the CC Switch database.
