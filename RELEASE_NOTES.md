[中文教程](https://github.com/Solo-T/WBLink/blob/main/GUIDE.md) · [English guide](https://github.com/Solo-T/WBLink/blob/main/GUIDE.en.md)

**安全提示：两个 EXE 均未做 Authenticode 签名。** Windows SmartScreen 可能显示“未知发布者”或“Windows 已保护你的电脑”。请只从本仓库下载并核对完整 SHA-256。校验不符请停止。更新清单另有数字签名。**VirusTotal 待补扫**，相关链接仅供按哈希查询，尚无已核实的扫描结论。

**Both EXEs are unsigned (no Authenticode).** Windows SmartScreen may show “Unknown publisher” or “Windows protected your PC”. Download only from this repository and compare the full SHA-256. Stop if it differs. The update manifest is signed separately. **VirusTotal scans are pending.** The VirusTotal links are hash lookups only. No scan result has been verified.

## 1.7.2 中文 · Windows x64

**在模型页搜 `6.3` 就能找到 GPT-6.3 Astra。** 新安装默认勾选并置顶 GPT-6.2 Sol、Claude Sonnet 5.5、GPT-6.3 Astra 和 Claude Haiku 5.5。可按名称或模型 ID 搜索，搜索时保留其他勾选。若未列出，请确认 CodeBuddy 登录账号有该模型权限，再点 **刷新**。

升级会保留原有选择。想切换到这四条，请在 **模型 → 恢复默认** 后核对勾选，点击 **同步到 CC Switch**，再按提示重启 Codex。实际可选项取决于账号目录和线路状态。Astra 倍率较高，Haiku 处理多张图片时请核对顺序。

默认选择依据 1.7.1 四条线路的真机结果。1.7.2 验证了搜索、勾选、同步和升级回滚，未重新调用模型。

在 1.7.1 验证的 Codex 0.179.0 子代理选择器中，最多显示 16 项。保留前 9 个官方模型后，已勾选且可用的 WBLink 线路按以下顺序优先显示。排序不会替你启用模型。

1. GPT-6.2 Sol
2. Claude Sonnet 5.5
3. GPT-6.3 Astra
4. Claude Haiku 5.5
5. MiniMax M3.1 Flash
6. GLM-5.4
7. GPT-6.2 Astra

其余已同步模型仍可按完整 ID 调用。测试目录的第 17 位通过了 `codex -m "ccs-wblink/claude-sonnet-4.6"`。请先确认本机有该 ID。

日常优先 **GPT-6.2 Sol、Claude Sonnet 5.5**。GPT-6.3 Astra 成本较高。Claude Haiku 5.5 首次换序识图出错，独立复核通过，建议人工核对顺序。MiniMax M3.1 Flash 此前仅验单图，GLM-5.4 压缩曾偏慢。Opus 5.5、Luna、GLM-5.3 Flash 和 DeepSeek V4.1 Flash 暂不推荐。Kimi K2.8 Preview 跨轮标识可能漂移，非零退出码未真机复验。Echo 已移除。其他线路未完成本版全套验证。

- [Online.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.2/WBLink-1.7.2-Windows-x64-Online.exe) · 0.96 MiB · [VirusTotal](https://www.virustotal.com/gui/file/c26a4756783b4384648093d428cb14caff49df9226855004635a2fd496851638/detection)
  - SHA-256 `c26a4756783b4384648093d428cb14caff49df9226855004635a2fd496851638`
- [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.2/WBLink-1.7.2-Windows-x64-Setup.exe) · 46.60 MiB · [VirusTotal](https://www.virustotal.com/gui/file/1a6a1b152a6f6d3dd099283a5be1605c162932cdb07182207e8cb6023d323a9b/detection)
  - SHA-256 `1a6a1b152a6f6d3dd099283a5be1605c162932cdb07182207e8cb6023d323a9b`
- [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.2/SHA256SUMS.txt)

Codex → CC Switch → 本机 WBLink → CodeBuddy Code CLI（ACP）→ 官方服务。WBLink 最多并发 4 个 ACP 工作进程。项目方不设中转。所选上下文、图片和工具结果会发往上游，请先确认有权发送。官方 CLI 可能在本机缓存图片。用量页依据本地 `usage.jsonl`，取消费用可能未知，最终以官方账单为准。

备份模型选择和用量，切回原供应商，等任务结束。关闭自动更新，选择 **设置 → 撤销接入**，确认其他聚合成员仍在，再点 **退出 WBLink**。从 Releases 下载并核对原版安装包，运行后检查版本和模型。1.7.0-preview 显示为 1.7.0。不要删除 CC Switch 数据库。

---

## 1.7.2 English · Windows x64

**Search for `6.3` in Models to find GPT-6.3 Astra.** New installations select and pin GPT-6.2 Sol, Claude Sonnet 5.5, GPT-6.3 Astra and Claude Haiku 5.5. Search by name or model ID without losing selections outside the results. If Astra is missing, check your CodeBuddy account access and click **Reload**.

Upgrades keep your selection. To switch to these four, choose **Models → Reset**, review the selection, click **Sync to CC Switch** and restart Codex if prompted. Availability depends on your account catalog and route status. Astra has a higher rate. Check image order on Haiku.

The defaults reflect live tests on 1.7.1. Version 1.7.2 was tested offline for search, selection, sync, upgrades and rollback. No new model calls were made.

The Codex 0.179.0 subagent picker showed up to 16 entries in our tests. With nine official entries first, the next seven slots prioritize the following enabled, available routes. Ordering never enables a model.

1. GPT-6.2 Sol
2. Claude Sonnet 5.5
3. GPT-6.3 Astra
4. Claude Haiku 5.5
5. MiniMax M3.1 Flash
6. GLM-5.4
7. GPT-6.2 Astra

Use a full ID for a synced model outside the list. Entry 17 worked with `codex -m "ccs-wblink/claude-sonnet-4.6"` in our test catalog. Check that the ID exists in yours.

Start with **GPT-6.2 Sol or Claude Sonnet 5.5**. GPT-6.3 Astra can cost more. Claude Haiku 5.5 missed a reordered image pair once and passed a fresh run. Check image order yourself. Earlier tests covered only single images on MiniMax M3.1 Flash and saw slow compaction on GLM-5.4. We do not recommend Opus 5.5, Luna, GLM-5.3 Flash or DeepSeek V4.1 Flash. Kimi K2.8 Preview may lose identifiers across turns. Nonzero exits remain unverified on Kimi. Echo has been removed. Other routes lack full validation on this version.

- [Online.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.2/WBLink-1.7.2-Windows-x64-Online.exe) · 0.96 MiB · [VirusTotal](https://www.virustotal.com/gui/file/c26a4756783b4384648093d428cb14caff49df9226855004635a2fd496851638/detection)
  - SHA-256 `c26a4756783b4384648093d428cb14caff49df9226855004635a2fd496851638`
- [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.2/WBLink-1.7.2-Windows-x64-Setup.exe) · 46.60 MiB · [VirusTotal](https://www.virustotal.com/gui/file/1a6a1b152a6f6d3dd099283a5be1605c162932cdb07182207e8cb6023d323a9b/detection)
  - SHA-256 `1a6a1b152a6f6d3dd099283a5be1605c162932cdb07182207e8cb6023d323a9b`
- [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.2/SHA256SUMS.txt)

Codex → CC Switch → local WBLink → CodeBuddy Code CLI (ACP) → official service. WBLink supports up to four concurrent ACP workers. The project runs no relay. Selected context, images and tool outputs go upstream. Send only authorized data. The official CLI may cache images locally. Usage comes from local `usage.jsonl`. Cancellation costs can be unknown. Check your provider’s bill.

Back up model selections and usage, switch to the original provider and finish active tasks. Disable automatic updates, undo integration in Settings, check that other members remain and quit WBLink. Verify and run your previous installer from Releases, then check the version and models. The 1.7.0 preview shows 1.7.0. Keep the CC Switch database.
