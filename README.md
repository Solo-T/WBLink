<div align="center">

<img src="assets/WBLink.png" width="92" alt="WBLink">

# WBLink

**简体中文**　·　[English](README.en.md)

**在 Codex 的模型选择器里，直接使用 CodeBuddy 账号中的模型。**

[![Windows x64](https://img.shields.io/badge/Windows-x64-1769aa?style=flat-square)](https://github.com/Solo-T/WBLink/releases/tag/v1.6.4)
[![1.6.4 正式](https://img.shields.io/badge/v1.6.4-正式-00866b?style=flat-square)](https://github.com/Solo-T/WBLink/releases/tag/v1.6.4)
[![下载在线安装器](https://img.shields.io/badge/下载-在线安装器%20·%200.83%20MiB-007b63?style=flat-square)](https://github.com/Solo-T/WBLink/releases/download/v1.6.4/WBLink-1.6.4-Windows-x64-Online.exe)

[下载 Windows 版](https://github.com/Solo-T/WBLink/releases/download/v1.6.4/WBLink-1.6.4-Windows-x64-Online.exe)　·　[安装教程](#安装教程)　·　[常见问题](FAQ.md)　·　[更新日志](https://github.com/Solo-T/WBLink/releases)　·　[提交反馈](https://github.com/Solo-T/WBLink/issues)

</div>

WBLink 是一个常驻 Windows 托盘的小助手。它把 [CodeBuddy Code CLI](https://www.codebuddy.cn/docs/cli/overview) 的模型登记到 [CC Switch](https://github.com/farion1231/cc-switch) 的 Codex 聚合列表。你可以保留当前默认供应商，在需要时选择带 **（WBLink）** 后缀的模型。

例如，你可以在 Codex 里让一个模型读报错截图，再开一个对话选另一个模型审查修复方案。文件修改、命令执行和审批仍由 Codex 管理。无需安装 WorkBuddy 桌面客户端，也不用手动填写这条线路的 API 地址或密钥。

> [!IMPORTANT]
> **1.6.4 是 Windows x64 正式版。** 需要先安装并登录 Codex。首次启用聚合需要在 CC Switch 中确认。模型可用性、权限与积分结算以你的 CodeBuddy 账号为准。[查看已知限制](#已知限制)

![WBLink 首页显示四项接入状态，模型页可以滚动勾选并同步](assets/overview.png)

## 1.6.4 修复强退后无法重开

在任务管理器结束 WBLink 后，旧版有时会留下占用端口的后台服务。新版检测到窗口进程退出后，会在任务完成后释放端口。最小化或点 × 仍会保留托盘。

- **已经提示“端口已被占用”**。如果使用标准安装的 1.6.3，等任务结束后直接运行本页的 1.6.4 安装器。它会检查旧窗口、安装路径和两个本地端口的归属，仅请求已失去窗口的旧服务正常退出。无需手动结束 Python 进程。
- **仍能打开 WBLink**。用 **设置 → 检查更新 → 下载更新 → 重启更新**。手动安装前，请先在托盘退出仍正常运行的旧版。
- 若仍提示端口占用，请保存工作并重启 Windows 后重试。如果问题持续，请检查其他程序是否使用本地端口 18527。

## 外观与模型

**设置 → 外观** 可切换浅色和深色，默认浅色。**模型 → 刷新** 重读 CodeBuddy CLI 的本机目录。请核对不可用的模型后再同步到 CC Switch，重开 Codex 刷新旧名称。

## 界面语言

在 **设置 → 语言** 选择「跟随系统」「简体中文」或「English」。首次运行时，中文 Windows 默认显示简体中文，其他系统语言默认显示英语。切换立即生效，重新打开后仍会记住选择。此设置只改变 WBLink 的显示语言，不修改模型、会话或其他应用的语言。

手动升级时，先等任务结束，在设置中点 **退出 WBLink 并停止服务**，再运行下方任意一个新版安装包。只关窗口会保留后台服务。

## 选择安装包

| 文件 | 适合谁 |
| --- | --- |
| **[Online.exe · 0.83 MiB](https://github.com/Solo-T/WBLink/releases/download/v1.6.4/WBLink-1.6.4-Windows-x64-Online.exe)** | 推荐。双击一个文件，安装时从官网下载 Python 和 Node.js 运行环境。 |
| [Setup.exe · 46.47 MiB](https://github.com/Solo-T/WBLink/releases/download/v1.6.4/WBLink-1.6.4-Windows-x64-Setup.exe) | 下载运行环境不顺利时使用。已包含 Python 和 Node.js，首次安装 CodeBuddy、补齐其他依赖和登录仍需联网。 |

两种安装包功能相同，任选一个即可。GitHub 自动生成的 **Source code** 压缩包只有本仓库的文档和图片，无法启动 WBLink。

<details>
<summary>如何校验安装包？</summary>

本版 EXE 尚未进行 Windows 代码签名。请从本仓库的 [Releases](https://github.com/Solo-T/WBLink/releases/tag/v1.6.4) 下载。在下载目录打开 PowerShell，运行以下命令，将结果与 [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.6.4/SHA256SUMS.txt) 中对应文件的摘要逐字比对。不一致时请勿运行。

```powershell
Get-FileHash .\WBLink-1.6.4-Windows-x64-*.exe -Algorithm SHA256
```

`WBLink-Windows-x64.json` 是软件更新用的签名清单，无需手动安装。

</details>

## 安装教程

### 1. 先确认 Codex 能用

打开 Windows 上的 Codex，登录并确认能看到原来的模型。准备一个有权使用 CodeBuddy Code CLI 的账号。已有 CC Switch 的用户可以继续使用原有配置，本版按 **CC Switch 4.0.59** 验证。

### 2. 双击 WBLink，按首页提示完成准备

1. 运行下载的 EXE，确认安装。首次启动会联网准备 CodeBuddy。
2. 如果尚未安装 CC Switch，点 **安装 CC Switch**，完成安装向导并启动一次。已有安装时点 **打开 CC Switch**。缺少运行库时按安装器提示完成安装。
3. 回到 WBLink，点 **登录 CodeBuddy**，在官方窗口完成授权。等首页的 CodeBuddy 一栏显示已检测到账号目录。

### 3. 首次确认 CC Switch 聚合

WBLink 会自动登记供应商和已勾选的模型。如果首页已经显示「已同步」，直接进入下一步。看到「等待首次聚合确认」时，在 CC Switch 里完成以下操作。

| 位置 | 操作 | 如何确认 |
| --- | --- | --- |
| 左侧 **Codex → 聚合** | 找到「可添加」里的 WBLink，点右侧 **＋** | WBLink 移到「已添加」，旁边显示模型数量 |
| 页面右上角 | 点 **切换到聚合模式** | 弹出默认供应商确认框 |
| 默认供应商 | 保留原来的选择。原来使用官方账号时选 **OpenAI Official**，再确认 | 顶部显示聚合模式，WBLink 是成员 |
| WBLink 首页 | 等待 CC Switch 生成目录 | 最后一项显示已同步的模型数量 |

**不要把 WBLink 设成默认供应商。** 若 CC Switch 提示读取不到模型列表，请先检查 Codex 登录和原供应商的模型目录。[详细排查](FAQ.md) · [CC Switch 聚合指南](https://github.com/farion1231/cc-switch/blob/v4.0.59/docs/guides/aggregation-mode-guide-zh.md)

### 4. 在 Codex 选择模型

如果 Codex 正在运行，保存工作并彻底退出后再打开。新建对话，展开模型选择器，选择例如 **GPT-6.2-Sol（WBLink）**。可以先发一个不包含项目资料的小问题，确认收到回复后，再到 WBLink 的 **用量 → 最近请求** 查看结果。实际发送消息可能消耗积分。

> 关闭 WBLink 窗口会隐藏到托盘。使用这些模型时，请保持 WBLink 和 CC Switch 运行。

## 日常使用

| 想做什么 | 在哪里操作 |
| --- | --- |
| 只保留常用模型 | **模型** → 滚动勾选 → **同步到 CC Switch**。可点「恢复默认」后再同步。目录变更后按提示重开 Codex。 |
| 查看适用场景和倍率 | **模型** → 查看名称下方的用途、限制和图文标记。右侧倍率取自账号目录，不能直接换算成单次费用。 |
| 看积分、响应速度和失败记录 | **用量** → 按模型筛选，查看已报积分、成功率、首字中位数和最近请求。 |
| 更新或开机启动 | **设置** → 检查更新、自动下载更新或登录 Windows 后自启动。内置更新跟踪正式版，校验通过后在下次启动时安装。 |
| 暂时停止服务 | **设置 → 退出 WBLink 并停止服务**。这会保留接入配置。 |
| 恢复原来的模型列表 | 先把默认模型和子代理切回原线路，再点 **设置 → 撤销接入**。详见[撤销步骤](FAQ.md#如何安全撤销接入)。 |

<details>
<summary><strong>查看推荐的 18 条线路，实际以账号目录为准</strong></summary>

| 系列 | 模型 |
| --- | --- |
| GPT | GPT-6.2 Sol、GPT-6.2 Astra、GPT-6.1 Sol |
| Claude | Opus 5.5、Sonnet 5.5、Haiku 5.5、Sonnet 4.6 |
| Gemini | 3.1 Pro、3.5 Flash |
| Kimi | K3.1 Pro、K3.1 Pro 高速版 |
| MiniMax | M4、M4 高速版 |
| Hy4 | Hy4、Hy4 Flash |
| 其他 | GLM 5.4、DeepSeek V4.1 Flash、Xiaomi MiMo V2.6 Pro |

登录后可继续勾选账号目录中的其他可用模型。扩展模型没有逐条完成验收。名称中的「WBLink」是区分线路的标识。

</details>

<details>
<summary><strong>查看用量和设置界面</strong></summary>

![本机用量统计、检查更新、重新登录、撤销接入与退出服务](assets/usage.png)

</details>

页面预览由 1.6.3 界面配合示例数据生成，数值仅用于展示布局。

## 已知限制

- 1.6.0 的 Windows 测试中，18 条线路均可见，16 条通过严格识图检查。**Claude Sonnet 5.5** 的回复被协议层拒绝，**Hy4** 的结果未通过五色顺序匹配。已调整图文指令，1.6.4 未重跑付费识图。
- 全新环境已验证安装、登录、自动登记和手动确认聚合。测试环境缺少已登录的 Codex，尚未在同一全新环境验证到最终目录生成。已有 Codex 的主机重启后能列出 18 条线路。
- 图片输入取决于模型支持。请勿把图文标记理解为支持生成图片、音频或视频。公开摘要和展开方式取决于上游输出与 Codex 客户端。

## 数据与费用

WBLink 是独立第三方工具。产品和模型名仅用于说明兼容性，不代表官方背书，也不包含第三方账号授权。接入前请核对[腾讯云代码助手软件许可及服务协议](https://www.codebuddy.cn/agreement/)第 6.5、8.2 条和所在单位的数据政策。权限不明确时请先向服务方确认。

WBLink 读取本机 CLI 模型目录，在 `%LOCALAPPDATA%\WBLink\usage.jsonl` 记录时间、请求 ID、模型、上报积分和耗时等用量信息。检查更新会访问 GitHub。请妥善保管账号目录。[CLI](https://www.codebuddy.cn/docs/cli/overview) 和 [CC Switch](https://github.com/farion1231/cc-switch/blob/v4.0.59/LICENSE) 单独安装，分别适用其自身条款。安装目录的 `Licenses` 和 `python/LICENSE.txt` 保留 Node.js、npm、WebView2 SDK、Python 等第三方许可。

选用带后缀的模型时，相关提示词、上下文、附件和工具结果会经本地服务交给 CodeBuddy 处理。请先确认你有权向该服务发送这些内容。WBLink 不提供账号、额度或免费调用承诺。

用量页按本机收到的回执统计。后台采样和重复提交拦截不能保证所有任务只产生一次计费，工具回合或主动重发都可能产生新请求。最终费用请查看 CodeBuddy 账单。

---

WBLink 是独立第三方工具，与 OpenAI、腾讯及 CC Switch 团队无官方隶属关系。本仓库用于分发 Windows 安装包、使用文档和收集反馈。遇到问题请[提交 Issue](https://github.com/Solo-T/WBLink/issues)，提交前请移除密钥、登录信息和项目内容。
