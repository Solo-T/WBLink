**简体中文** · [English](README.en.md)　|　[使用教程](GUIDE.md) · [常见问题](FAQ.md) · [更新日志](CHANGELOG.md) · [Releases](https://github.com/Solo-T/WBLink/releases)

<img src="assets/WBLink.png" width="64" alt="">

# WBLink

**把 Codex 额度留给最重要的任务。** 在同一个项目里，用原模型审架构，切到 CodeBuddy 补测试、查日志，改完再切回来复核。你决定何时切换，原默认供应商可以保留。

[WBLink 1.7.3 · Windows x64](https://github.com/Solo-T/WBLink/releases/tag/v1.7.3)

- [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.3/WBLink-1.7.3-Windows-x64-Setup.exe) · 46.67 MiB · [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.3/SHA256SUMS.txt)
  - SHA-256 `0daba14e27c18319c5884d3d8a6da198ce1c10f13f4b0d52866a6536009b5ec9`

**安装前请核对 SHA-256。** 安装包未做 Authenticode 签名，SmartScreen 可能提示“未知发布者”。更新清单单独签名。部分引擎曾标记旧预览包，本版文件不同，尚无本版 VirusTotal 结论。遇到告警或哈希不符请停止安装，保留防护。

**1.7.3 支持 CC Switch 4.0.61。** 改进连续派发子任务、重复图片换序和只读 MCP 授权。已有用户可在 **设置 → 检查更新** 升级。

在模型页按名称或 ID 搜索。新装按账号实际可用性优先勾选 GPT-6.2 Sol、Claude Sonnet 5.5、GPT-6.3 Astra 和 Claude Haiku 5.5。若搜索不到 6.3，先核对 CodeBuddy 账号目录，再点刷新。

升级会保留原有选择。想切换到这四条，请在 **模型 → 恢复默认** 后核对勾选，点击 **同步到 CC Switch**，再按提示重启 Codex。实际可选项取决于账号目录和线路状态。Astra 倍率较高，Haiku 处理多张图片时请核对顺序。

## 三步上手

1. 先安装并登录 Codex 桌面端，核对哈希后运行 Setup。安装包内含 Python 和 Node.js，首次准备外部组件需要联网。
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

Codex → CC Switch → 本机 WBLink → CodeBuddy Code CLI（ACP）→ 官方服务。WBLink 默认预热 4 个 ACP 工作进程，常规并发 6 个。项目方不设中转。所选上下文、图片和工具结果会发往上游，请先确认有权发送。官方 CLI 可能在本机缓存图片。用量页依据本地 `usage.jsonl`，取消费用可能未知，最终以官方账单为准。

独立闭源工具，与各平台无官方隶属关系。第三方许可见安装目录的 `Licenses` 和运行库许可文件。macOS 版计划中。
