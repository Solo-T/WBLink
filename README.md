**简体中文** · [English](README.en.md)　|　[使用教程](GUIDE.md) · [常见问题](FAQ.md) · [更新日志](CHANGELOG.md) · [Releases](https://github.com/Solo-T/WBLink/releases)

<img src="assets/WBLink.png" width="64" alt="">

# WBLink

**把 Codex 额度留给最重要的任务。** 在同一个项目里，用原模型审架构，切到 CodeBuddy 补测试、查日志，改完再切回来复核。你决定何时切换，原默认供应商可以保留。

[WBLink 1.7.2 · Windows x64](https://github.com/Solo-T/WBLink/releases/tag/v1.7.2)

- [Online.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.2/WBLink-1.7.2-Windows-x64-Online.exe) · 0.96 MiB · [VirusTotal](https://www.virustotal.com/gui/file/c26a4756783b4384648093d428cb14caff49df9226855004635a2fd496851638/detection)
  - SHA-256 `c26a4756783b4384648093d428cb14caff49df9226855004635a2fd496851638`
- [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.2/WBLink-1.7.2-Windows-x64-Setup.exe) · 46.60 MiB · [VirusTotal](https://www.virustotal.com/gui/file/1a6a1b152a6f6d3dd099283a5be1605c162932cdb07182207e8cb6023d323a9b/detection)
  - SHA-256 `1a6a1b152a6f6d3dd099283a5be1605c162932cdb07182207e8cb6023d323a9b`
- [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.2/SHA256SUMS.txt)

**安全提示：两个 EXE 均未做 Authenticode 签名。** Windows SmartScreen 可能显示“未知发布者”或“Windows 已保护你的电脑”。请只从本仓库下载并核对完整 SHA-256。校验不符请停止。更新清单另有数字签名。**VirusTotal 待补扫**，相关链接仅供按哈希查询，尚无已核实的扫描结论。

**在模型页搜 `6.3` 就能找到 GPT-6.3 Astra。** 新安装默认勾选并置顶 GPT-6.2 Sol、Claude Sonnet 5.5、GPT-6.3 Astra 和 Claude Haiku 5.5。可按名称或模型 ID 搜索，搜索时保留其他勾选。若未列出，请确认 CodeBuddy 登录账号有该模型权限，再点 **刷新**。

升级会保留原有选择。想切换到这四条，请在 **模型 → 恢复默认** 后核对勾选，点击 **同步到 CC Switch**，再按提示重启 Codex。实际可选项取决于账号目录和线路状态。Astra 倍率较高，Haiku 处理多张图片时请核对顺序。

## 三步上手

1. 先安装并登录 Codex 桌面端。选择 Online 联网准备运行库，或使用内含 Python 和 Node.js 的 Setup。两者首次接入均需要联网。
2. 打开 WBLink，按首页提示准备 CC Switch 并登录 CodeBuddy。需要首次确认时，在 CC Switch 的 Codex 聚合中加入 WBLink，保留原默认供应商。
3. 保存工作并重启 Codex，选择带 **（WBLink）** 的模型，用不含项目数据的短题试用。使用可能消耗积分。

![工作流](assets/workflow.png)

## 按任务选线路

日常优先 **GPT-6.2 Sol、Claude Sonnet 5.5**。GPT-6.3 Astra 成本较高。Claude Haiku 5.5 首次换序识图出错，独立复核通过，建议人工核对顺序。MiniMax M3.1 Flash 此前仅验单图，GLM-5.4 压缩曾偏慢。Opus 5.5、Luna、GLM-5.3 Flash 和 DeepSeek V4.1 Flash 暂不推荐。Kimi K2.8 Preview 跨轮标识可能漂移，非零退出码未真机复验。Echo 已移除。其他线路未完成本版全套验证。

<details><summary>子代理的 16 个位置与完整 ID</summary>

在 1.7.1 验证的 Codex 0.179.0 子代理选择器中，最多显示 16 项。保留前 9 个官方模型后，已勾选且可用的 WBLink 线路按以下顺序优先显示。排序不会替你启用模型。

1. GPT-6.2 Sol
2. Claude Sonnet 5.5
3. GPT-6.3 Astra
4. Claude Haiku 5.5
5. MiniMax M3.1 Flash
6. GLM-5.4
7. GPT-6.2 Astra

其余已同步模型仍可按完整 ID 调用。测试目录的第 17 位通过了 `codex -m "ccs-wblink/claude-sonnet-4.6"`。请先确认本机有该 ID。

</details>

Codex → CC Switch → 本机 WBLink → CodeBuddy Code CLI（ACP）→ 官方服务。WBLink 最多并发 4 个 ACP 工作进程。项目方不设中转。所选上下文、图片和工具结果会发往上游，请先确认有权发送。官方 CLI 可能在本机缓存图片。用量页依据本地 `usage.jsonl`，取消费用可能未知，最终以官方账单为准。

独立闭源工具，与各平台无官方隶属关系。第三方许可见安装目录的 `Licenses` 和运行库许可文件。macOS 版计划中。
