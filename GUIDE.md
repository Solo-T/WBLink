**简体中文** · [English](GUIDE.en.md)　|　[首页](README.md) · [常见问题](FAQ.md) · [更新日志](CHANGELOG.md) · [Releases](https://github.com/Solo-T/WBLink/releases)

# WBLink 1.7.3 · 使用教程

**1.7.3 支持 CC Switch 4.0.61。** 改进连续派发子任务、重复图片换序和只读 MCP 授权。已有用户可在 **设置 → 检查更新** 升级。

在模型页按名称或 ID 搜索。新装按账号实际可用性优先勾选 GPT-6.2 Sol、Claude Sonnet 5.5、GPT-6.3 Astra 和 Claude Haiku 5.5。若搜索不到 6.3，先核对 CodeBuddy 账号目录，再点刷新。

升级会保留原有选择。想切换到这四条，请在 **模型 → 恢复默认** 后核对勾选，点击 **同步到 CC Switch**，再按提示重启 Codex。实际可选项取决于账号目录和线路状态。Astra 倍率较高，Haiku 处理多张图片时请核对顺序。

[WBLink 1.7.3 · Windows x64](https://github.com/Solo-T/WBLink/releases/tag/v1.7.3)

**安装前请核对 SHA-256。** 安装包未做 Authenticode 签名，SmartScreen 可能提示“未知发布者”。更新清单单独签名。部分引擎曾标记旧预览包，本版文件不同，尚无本版 VirusTotal 结论。遇到告警或哈希不符请停止安装，保留防护。

- [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.3/WBLink-1.7.3-Windows-x64-Setup.exe) · 46.67 MiB · [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.3/SHA256SUMS.txt)
  - SHA-256 `0daba14e27c18319c5884d3d8a6da198ce1c10f13f4b0d52866a6536009b5ec9`

```powershell
Get-FileHash .\WBLink-1.7.3-Windows-x64-Setup.exe -Algorithm SHA256
```

## 首次接入

1. 先安装并登录 Codex 桌面端，核对哈希后运行 Setup。安装包内含 Python 和 Node.js，首次准备外部组件需要联网。
2. 打开 WBLink，按首页提示准备 CC Switch 并登录 CodeBuddy。需要首次确认时，在 CC Switch 的 Codex 聚合中加入 WBLink，保留原默认供应商。
3. 保存工作并重启 Codex，选择带 **（WBLink）** 的模型，用不含项目数据的短题试用。使用可能消耗积分。

## 模型与子代理

进入 **模型**，刷新账号目录，勾选需要的模型，点 **同步到 CC Switch**，按提示重启 Codex。升级保留旧选择。关闭窗口会留在托盘。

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

Codex → CC Switch → 本机 WBLink → CodeBuddy Code CLI（ACP）→ 官方服务。WBLink 默认预热 4 个 ACP 工作进程，常规并发 6 个。项目方不设中转。所选上下文、图片和工具结果会发往上游，请先确认有权发送。官方 CLI 可能在本机缓存图片。用量页依据本地 `usage.jsonl`，取消费用可能未知，最终以官方账单为准。

## 升级与回滚

在设置中检查更新，等工作结束后退出服务并重启，核对版本。

先撤销自己启用的派发注册，并还原托管槽位。备份模型选择和用量，切回原供应商，等任务结束。关闭自动更新，选择 **设置 → 撤销接入**，确认其他聚合成员仍在，再点 **退出 WBLink**。从 Releases 下载并核对原版安装包，运行后检查版本和模型。1.7.0-preview 显示为 1.7.0。不要删除 CC Switch 数据库。

## 并发与授权

默认预热 4 个工作进程，常规并发为 6。单窗口还受 Codex 槽位限制，主窗口也占一个。按需在设置中启用 **托管 Codex 并发槽位**，保存工作后确认重启。默认在正常退出服务时还原受管字段，托盘隐藏不会退出。检测到外部修改时先核对冲突。12 路及以上可能耗尽 CPU，建议先用 6 路。

后台采样默认按所选模型处理，可能消耗积分。按需启用 **省流拦截**。工具目录较大的窗口也会增加输入量。

## 三谦只读派发

只用普通对话可以跳过。先在主窗口确认三谦已连接，且服务名为 3000-node-flow。打开安装后的 WBLink.exe 所在目录，在 PowerShell 运行以下命令。若独立 Codex CLI 不在 PATH，请在两条命令末尾分别追加 --codex 和可信的 codex.exe 完整路径。

~~~powershell
.\python\python.exe -I -B -X utf8 .\app\wblink_dispatch.pyc --login-mcp 3000-node-flow --allow-read 3000-node-flow.gateway_browse_routes
.\python\python.exe -I -B -X utf8 .\app\wblink_dispatch.pyc --register --allow-read 3000-node-flow.gateway_browse_routes
~~~

第一条用 Codex 官方登录流程打开三谦授权页。第二条仅在尚未注册时运行。重启 Codex 后先用 wblink_list_models 查询可选模型，调用 wblink_dispatch_task 时提供准确的 model、task、cwd，以及下列参数。

~~~json
{"sandbox":"read-only","inherit_mcps":["3000-node-flow"],"approve_read_tools":["3000-node-flow.gateway_browse_routes"]}
~~~

适用于单一 HTTPS 服务和固定只读工具范围。显式授权的匹配任务使用 WBLink 下的 oauth-cx 专用登录目录，其他任务默认使用临时目录。不会复制主窗口的登录凭据。服务地址或范围改变时先检查冲突，不要强制覆盖。出现 mcp_login_required 时请重新授权。不要对业务写入做预授权。移除注册使用 --unregister，移除注册不会撤销 OAuth 授权。
