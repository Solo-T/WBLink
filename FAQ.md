**简体中文** · [English](FAQ.en.md)　|　[首页](README.md) · [使用教程](GUIDE.md) · [更新日志](CHANGELOG.md) · [Releases](https://github.com/Solo-T/WBLink/releases)

# FAQ · 1.7.2

**在模型页搜 `6.3` 就能找到 GPT-6.3 Astra。** 新安装默认勾选并置顶 GPT-6.2 Sol、Claude Sonnet 5.5、GPT-6.3 Astra 和 Claude Haiku 5.5。可按名称或模型 ID 搜索，搜索时保留其他勾选。若未列出，请确认 CodeBuddy 登录账号有该模型权限，再点 **刷新**。

升级会保留原有选择。想切换到这四条，请在 **模型 → 恢复默认** 后核对勾选，点击 **同步到 CC Switch**，再按提示重启 Codex。实际可选项取决于账号目录和线路状态。Astra 倍率较高，Haiku 处理多张图片时请核对顺序。

### 可以转换 Codex 额度吗？

不能。两方独立计量。

Codex → CC Switch → 本机 WBLink → CodeBuddy Code CLI（ACP）→ 官方服务。WBLink 最多并发 4 个 ACP 工作进程。项目方不设中转。所选上下文、图片和工具结果会发往上游，请先确认有权发送。官方 CLI 可能在本机缓存图片。用量页依据本地 `usage.jsonl`，取消费用可能未知，最终以官方账单为准。

### 为什么子代理只显示部分模型？

在 1.7.1 验证的 Codex 0.179.0 子代理选择器中，最多显示 16 项。保留前 9 个官方模型后，已勾选且可用的 WBLink 线路按以下顺序优先显示。排序不会替你启用模型。

1. GPT-6.2 Sol
2. Claude Sonnet 5.5
3. GPT-6.3 Astra
4. Claude Haiku 5.5
5. MiniMax M3.1 Flash
6. GLM-5.4
7. GPT-6.2 Astra

其余已同步模型仍可按完整 ID 调用。测试目录的第 17 位通过了 `codex -m "ccs-wblink/claude-sonnet-4.6"`。请先确认本机有该 ID。

### 为什么回复慢或被拦截？

高推理任务可能长时间没有正文。先看用量页和任务状态，避免反复提交。模型不符或同轮已派发失败会被拦截。确认旧任务结束后再开新轮。

日常优先 **GPT-6.2 Sol、Claude Sonnet 5.5**。GPT-6.3 Astra 成本较高。Claude Haiku 5.5 首次换序识图出错，独立复核通过，建议人工核对顺序。MiniMax M3.1 Flash 此前仅验单图，GLM-5.4 压缩曾偏慢。Opus 5.5、Luna、GLM-5.3 Flash 和 DeepSeek V4.1 Flash 暂不推荐。Kimi K2.8 Preview 跨轮标识可能漂移，非零退出码未真机复验。Echo 已移除。其他线路未完成本版全套验证。

1.7.1 本机 HTTP 分段复测，每组每版 2,900 次。对比 1.7.0，内存组总 P99 从 23.35 降至 23.09 ms，落盘组从 31.69 降至 21.48 ms。内存组建连 P99 增加 1.28 ms，解析、派发和写回均改善。此前一次总 P99 回退 1.23 ms，按建连调度取证单独豁免。数据不含云端推理。

### 如何验证和回退？

**安全提示：两个 EXE 均未做 Authenticode 签名。** Windows SmartScreen 可能显示“未知发布者”或“Windows 已保护你的电脑”。请只从本仓库下载并核对完整 SHA-256。校验不符请停止。更新清单另有数字签名。**VirusTotal 待补扫**，相关链接仅供按哈希查询，尚无已核实的扫描结论。

备份模型选择和用量，切回原供应商，等任务结束。关闭自动更新，选择 **设置 → 撤销接入**，确认其他聚合成员仍在，再点 **退出 WBLink**。从 Releases 下载并核对原版安装包，运行后检查版本和模型。1.7.0-preview 显示为 1.7.0。不要删除 CC Switch 数据库。
