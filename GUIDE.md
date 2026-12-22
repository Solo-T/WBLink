**简体中文** · [English](GUIDE.en.md)　|　[首页](README.md) · [常见问题](FAQ.md) · [更新日志](CHANGELOG.md)

# 在 Windows 上把 CodeBuddy 接入 Codex

**平台** · Windows x64 1.6.7 已发布 · [macOS 计划中](#macos)

**开始前** · 在 Windows x64 上登录 Codex，确认能看到原来的模型。准备一个有权使用 CodeBuddy Code CLI 的账号。已安装 CC Switch 的用户可以保留原配置。本教程按 CC Switch 4.0.60 编写。

[首次接入](#首次接入) · [日常使用](#日常使用) · [安全与隐私](#安全与隐私) · [撤销接入](FAQ.md#如何安全撤销接入)

## 选择安装包

| 文件 | 适合谁 |
| --- | --- |
| **[Online.exe · 0.84 MiB](https://github.com/Solo-T/WBLink/releases/download/v1.6.7/WBLink-1.6.7-Windows-x64-Online.exe)** | 推荐。双击一个文件，安装时从官网下载 Python 和 Node.js 运行环境。 |
| [Setup.exe · 46.48 MiB](https://github.com/Solo-T/WBLink/releases/download/v1.6.7/WBLink-1.6.7-Windows-x64-Setup.exe) | 下载运行环境不顺利时使用。已包含 Python 和 Node.js，首次安装 CodeBuddy、补齐其他依赖和登录仍需联网。 |

两种安装包功能相同，任选一个即可。GitHub 自动生成的 **Source code** 压缩包只有本仓库的文档和图片，无法启动 WBLink。

<details>
<summary>如何校验安装包？</summary>

本版 EXE 尚未进行 Windows 代码签名。请从本仓库的 [Releases](https://github.com/Solo-T/WBLink/releases/tag/v1.6.7) 下载。在下载目录打开 PowerShell，运行以下命令，将结果与 [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.6.7/SHA256SUMS.txt) 中对应文件的摘要逐字比对。不一致时请勿运行。

```powershell
Get-FileHash .\WBLink-1.6.7-Windows-x64-*.exe -Algorithm SHA256
```

`WBLink-Windows-x64.json` 是软件更新用的签名清单，无需手动安装。

</details>

## 首次接入

### 1. 安装 WBLink 并登录

运行一个安装包即可。WBLink 会联网准备 CodeBuddy CLI。首页若提示 **安装 CC Switch**，点开后完成安装向导，启动一次 CC Switch。缺少微软组件时，按提示安装。

回到 WBLink，点 **登录 CodeBuddy**，阅读数据提示后继续，在官方窗口完成登录。授权期间保留该窗口。看到 **已检测到账号目录**，说明 WBLink 已读到本机模型目录，具体权限以账号为准。

### 2. 确认 CC Switch 聚合

WBLink 会登记供应商和勾选的模型。如果首页已显示同步数量，直接进入第 3 步。若看到 **等待首次聚合确认**，按下表操作。

| 位置 | 操作 | 如何确认 |
| --- | --- | --- |
| 左侧 **Codex → 聚合** | 找到「可添加」里的 WBLink，点右侧 **＋** | WBLink 移到「已添加」，旁边显示模型数量 |
| 页面右上角 | 点 **切换到聚合模式** | 弹出默认供应商确认框 |
| 默认供应商 | 保留原来的选择。原来使用官方账号时选 **OpenAI Official**，再确认 | 顶部显示聚合模式，WBLink 是成员 |
| WBLink 首页 | 等待 CC Switch 生成目录 | 最后一项显示已同步的模型数量 |

**不要把 WBLink 设成默认供应商。** 若 CC Switch 提示读取不到模型列表，请先检查 Codex 登录和原供应商的模型目录。[详细排查](FAQ.md) · [CC Switch 聚合指南](https://github.com/farion1231/cc-switch/blob/v4.0.60/docs/guides/aggregation-mode-guide-zh.md)

![首页接入进度和模型勾选示例](assets/overview.png)

### 3. 在 Codex 选择模型

保存工作，彻底退出并重开 Codex。在新对话中展开模型选择器，选择任一带 `（WBLink）` 后缀的模型。想切回原线路时，选回原来的模型即可。

![模型选择与示例对话示意图](assets/codex-demo.png)

**检查接入结果。** 只看后缀无需发消息。要验证真实回复，可以问“Python 列表怎么去重并保留原顺序？”，再到 **用量 → 最近请求** 核对。发送消息可能消耗积分。没有收到回复时，先[排查请求状态](FAQ.md#使用中遇到问题)，避免重复提交。

## 同一个项目里怎么换模型

以修复“保存时偶尔生成重复记录”为例。先确认项目内容可以发送给相应服务，再按任务手动选择模型。

1. **先查原因。** 在 Codex 项目中选原有 OpenAI 线路的模型，例如账号已有的 GPT-6.3。让它检查保存逻辑，找出可能重复提交的位置，评审修复方案。
2. **再补测试。** 保存改动，在同一个项目新建对话，选带 `（WBLink）` 后缀的模型。可以这样问它，“请查看当前改动，为连续点击两次保存只生成一条记录的场景补一个回归测试。”
3. **回到原线路。** 需要复核关键改动时，重新选择原模型即可。无需撤销接入或修改 CC Switch 默认供应商。

新对话里请指明相关文件、改动或验收条件，别假设它读过上一段聊天。两边分别计算用量，WBLink 的用量页只统计经过它的请求。

## 日常使用

| 想做什么 | 在哪里操作 |
| --- | --- |
| 只保留常用模型 | **模型** → 滚动勾选 → **同步到 CC Switch**。可点「恢复默认」后再同步。目录变更后按提示重开 Codex。 |
| 查看适用场景和倍率 | **模型** → 查看名称下方的用途、限制和图文标记。右侧倍率取自账号目录，不能直接换算成单次费用。 |
| 看积分、响应速度和失败记录 | **用量** → 按模型筛选，查看已报积分、成功率、首字中位数和最近请求。 |
| 更新或开机启动 | **设置** → 检查更新、自动下载更新或登录 Windows 后自启动。内置更新跟踪正式版，校验通过后在下次启动时安装。 |
| 暂时停止服务 | **设置 → 退出 WBLink 并停止服务**。这会保留接入配置。 |
| 恢复原来的模型列表 | 先把默认模型和子代理切回原线路，再点 **设置 → 撤销接入**。详见[撤销步骤](FAQ.md#如何安全撤销接入)。 |

**模型变化。** 点 **模型 → 刷新** 重读本机最近一次完整目录，不会发起付费推理。已选线路下架时，核对选择后重新同步。图片输入能力以具体模型为准。

**后台和更新。** 使用期间保持 WBLink 和 CC Switch 运行。最小化或点 × 会隐藏到托盘，单击托盘图标即可恢复。等任务结束后，点 **设置 → 检查更新 → 下载更新 → 重启更新**。如果旧版面板打不开，右键托盘图标退出 WBLink，然后运行[当前安装器](https://github.com/Solo-T/WBLink/releases/tag/v1.6.7)。

**个性化。** **设置 → 外观** 提供浅色和深色，默认浅色。**设置 → 语言** 可选跟随系统、简体中文或 English。重开后仍保留选择。

![用量和设置示例](assets/usage.png)

**读懂用量。** 请求成功率不计取消的请求。首字耗时中位数只统计有耗时记录的成功请求。积分显示「未上报」时，不能按零积分理解。以上软件截图使用 1.6.3 界面和示例数据。

<a id="route-checks"></a>

## 怎么看模型标记

**推荐 · 压测通过** 表示这条线路通过了本版检查。更新保留你的勾选。要应用新推荐，在模型页点 **恢复默认**，核对后再同步到 CC Switch。重启 Codex 前请先保存工作。使用 CC Switch 4.0.60 时，可从首页打开 CC Switch 确认重启。如果没有提示，手动彻底退出并重新打开 Codex。

- Windows 测试使用真实 Codex 执行器和隔离配置。每条推荐线路连续执行十次只读工具，正确返回第一项和最后一项的随机值。另行检查在用 CC Switch 代理的后台采样拦截。
- 每条线路都要读对随机图片，在带图的 96 轮合成历史中找回三处记录，并调用本地测试工具核对两帧画面和音轨测量值。未测试语音识别或付费媒体生成。
- 十次工具请求的单步耗时中位数不超过 8 秒，长上下文带图回答首字不超过 30 秒。这是单机测试门槛，实际速度受网络和上游影响。
- 对照官方用量核查请求数和 Token 数，并复核回执重复出现时本地积分不会累加。最终费用以上游结算为准。回答失败也可能消耗积分。

**红字** 说明已知问题。没有推荐标记的模型仍可按需勾选。目录新增线路需要经过验证才能推荐。

## 安全与隐私

| 环节 | 发生了什么 |
| --- | --- |
| 模型请求 | Codex → CC Switch → 本机 WBLink → 本机 CodeBuddy CLI → CodeBuddy 云端。项目方不设中转服务器。相关提示词、对话上下文、附件和工具结果可能发送给 CodeBuddy。 |
| 登录与配置 | 登录由 CodeBuddy 处理。WBLink 读取本机 CLI 模型目录，管理 CC Switch 中的 WBLink 供应商、聚合条目及 Codex 目录中的对应模型。请妥善保管账号目录。 |
| 安装与更新 | 在线安装器从 python.org 和 nodejs.org 下载运行环境。准备组件时还可能访问 npm、微软和 GitHub。软件更新来自 GitHub Releases。 |
| 文件校验 | 软件源码未公开，更新清单已签名，EXE 尚无 Windows Authenticode 签名。请与[发布页](https://github.com/Solo-T/WBLink/releases/tag/v1.6.7)的 SHA-256 核对。哈希相符只能说明文件与发布件一致。 |

WBLink 在 `%LOCALAPPDATA%\WBLink\usage.jsonl` 记录时间、请求 ID、模型、上报积分和耗时等用量信息。[CLI](https://www.codebuddy.cn/docs/cli/overview) 和 [CC Switch](https://github.com/farion1231/cc-switch/blob/v4.0.60/LICENSE) 单独安装，分别适用其自身条款。安装目录的 `Licenses` 和 `python/LICENSE.txt` 保留 Node.js、npm、WebView2 SDK、Python 等第三方许可。

用量页按本机收到的回执统计。后台采样和重复提交拦截不能保证所有任务只产生一次计费，工具回合或主动重发都可能产生新请求。最终费用请查看 CodeBuddy 账单。

WBLink 是独立第三方工具。产品和模型名仅用于说明兼容性，不代表官方背书，也不包含第三方账号授权。接入前请核对[腾讯云代码助手软件许可及服务协议](https://www.codebuddy.cn/agreement/)第 6.5、8.2 条和所在单位的数据政策。权限不明确时请先向服务方确认。

## macOS

**计划中。** 目前仅提供 Windows x64 安装包。Mac 版暂无下载和发布日期，以上安装步骤仅适用于 Windows。
