<div align="center">

<img src="assets/WBLink.png" width="64" alt="">

# WBLink

**简体中文** · [English](README.en.md)

**把 Codex 额度留给最重要的任务。**

在同一个 Codex 项目中，按任务切换官方模型与 CodeBuddy 模型。保留默认线路，无需填写 API Key。

[![Windows x64](https://img.shields.io/badge/Windows-x64-1769aa?style=flat-square)](https://github.com/Solo-T/WBLink/releases/tag/v1.6.8)
[![正式版 1.6.8](https://img.shields.io/badge/v1.6.8-%E6%AD%A3%E5%BC%8F-087769?style=flat-square)](https://github.com/Solo-T/WBLink/releases/tag/v1.6.8)
[![下载 Online.exe](https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-Online.exe%20%C2%B7%200.85%20MiB-006b55?style=flat-square)](https://github.com/Solo-T/WBLink/releases/download/v1.6.8/WBLink-1.6.8-Windows-x64-Online.exe)

[**下载 Windows 版**](https://github.com/Solo-T/WBLink/releases/download/v1.6.8/WBLink-1.6.8-Windows-x64-Online.exe) · [三步上手](#安装教程) · [完整教程](GUIDE.md) · [常见问题](FAQ.md) · [更新日志](CHANGELOG.md)

Windows x64 已发布 · macOS 计划中

</div>

![同一个 Codex 项目中，手动选择原有线路的 GPT-6.3 排查故障，选择 CodeBuddy 模型补测试](assets/workflow.png)

## 为什么做 WBLink？

我的 Codex 额度经常不够用。我想把 GPT-6.3 留给排查复杂问题、评审关键改动这些任务。当时我在 WorkBuddy 里用不到 GPT-6.3，也不想为了同一个项目在两个应用之间来回切换。

所以我做了 WBLink。它通过 CC Switch 的聚合模式，把 CodeBuddy Code CLI 里的模型加到 Codex 的模型列表里。项目照常打开，按任务选模型就行。

| 同一个项目里修一个 bug | 我会选的模型 |
| --- | --- |
| 根据日志定位原因，评审核心修复 | 原有 OpenAI 线路的 GPT-6.3 |
| 根据改动补回归测试，整理更新说明 | 带 `（WBLink）` 后缀的 CodeBuddy 模型 |

这是我的分工示例。**模型由你手动选择，两边的额度分别计算。** GPT-6.3 需要原账号已有访问权限。可选模型以各自账号为准。

## 使用体验

- **双击安装，托盘常驻。** 无需手动搭建 Python 环境或数据库。WBLink 自动准备 [CodeBuddy Code CLI](https://www.codebuddy.cn/docs/cli/overview)，协助安装 [CC Switch](https://github.com/farion1231/cc-switch)。无需手填 API 地址，也不用装 WorkBuddy 桌面端。
- **随时切回原线路。** 需要 CodeBuddy 时，选带 `（WBLink）` 后缀的模型。选回原模型即可切回。要移除接入，使用 **设置 → 撤销接入**。
- **按需选模型，看得见用量。** 从 18 条推荐线路中勾选账号可用的模型，也能添加扩展模型。图文标记提示是否支持图片输入。按模型比较已报积分、请求成功率、首字耗时中位数和最近请求。
- **在本机转发。** WBLink 在你的电脑上运行，项目方不设中转服务器。项目文件和命令仍由 Codex 管理。媒体任务由 WBLink 单独确认。

> [!IMPORTANT]
> **选用带 WBLink 后缀的模型时，请求发往哪里？**  
> 本机 Codex → CC Switch → WBLink → CodeBuddy Code CLI → CodeBuddy 云端服务。  
> 提示词、上下文、附件和工具结果可能离开电脑。请只发送获准共享的内容，调用可能消耗积分。

<details>
<summary><strong>安全与隐私 · 源码未公开 · Windows 安装器尚未签名</strong></summary>

登录由 CodeBuddy 处理。WBLink 读取本机 CLI 模型目录并在本地记录用量。安装依赖、检查更新也会联网。软件更新清单已单独签名。[查看安装包校验方法和数据说明](GUIDE.md#安全与隐私)。

</details>

## 下载

| 平台 | 状态 | 安装包 |
| --- | --- | --- |
| Windows x64 | 1.6.8 正式版 | [Online.exe · 0.85 MiB](https://github.com/Solo-T/WBLink/releases/download/v1.6.8/WBLink-1.6.8-Windows-x64-Online.exe)（推荐）或 [Setup.exe · 46.49 MiB](https://github.com/Solo-T/WBLink/releases/download/v1.6.8/WBLink-1.6.8-Windows-x64-Setup.exe) |
| macOS | **计划中** | 暂无安装包 |

在线安装器会下载 Python 和 Node.js。若下载不顺利，可选已包含这两个运行环境的 Setup.exe。首次配置和登录仍需联网。

## 安装教程

1. **先登录 Codex。** 在 Windows x64 上确认原模型可用，准备好有 CodeBuddy CLI 使用权限的账号。
2. **运行[在线安装器](https://github.com/Solo-T/WBLink/releases/download/v1.6.8/WBLink-1.6.8-Windows-x64-Online.exe)。** 按首页提示准备好 CC Switch，登录 CodeBuddy。若提示首次确认，在 CC Switch 的 **Codex → 聚合** 添加 WBLink，保留原默认供应商。
3. **重开 Codex。** WBLink 首页显示同步数量后，新建对话，选择带 `（WBLink）` 后缀的模型。保持 WBLink 与 CC Switch 在后台运行。

[完整图文教程](GUIDE.md) · [校验安装包](https://github.com/Solo-T/WBLink/releases/tag/v1.6.8)

## 在 Codex 里生图、改图、做短视频

选好 WBLink 模型，试试「生成一张绿色纸飞机的图片」，然后在 WBLink 弹窗里确认。也可以附一张图，请它改图或生成短视频。生成任务使用 CodeBuddy 的独立媒体工具，即使对话免费，也可能另扣积分。[用法与限制](GUIDE.md#media)

## 功能预览

**首页和模型** · 查看接入进度，勾选需要同步的模型。

![首页接入状态与模型勾选](assets/overview.png)

**用量和设置** · 按模型查看请求结果，切换外观，管理软件更新。

![用量统计与设置](assets/usage.png)

*预览采用 WBLink 1.6.3 界面和示例数据，模型与费用以你的账号为准。*

<details>
<summary><strong>查看推荐的 18 条线路，实际以账号目录为准</strong></summary>

| 系列 | 模型 |
| --- | --- |
| GPT | GPT-6.2 Sol、GPT-6.2 Astra、GPT-6.1 Sol、GPT-6 Astra、GPT-6 Sol |
| Claude | Opus 5.5、Sonnet 5.5、Haiku 5.5、Sonnet 5、Opus 5、Sonnet 4.6 |
| Kimi | K3.1 Pro 高速版、K2.8 Preview |
| MiniMax | M4 |
| Hy4 | Hy4、Hy4 Flash |
| 其他 | GLM 5.4、DeepSeek V4.1 Flash |

升级保留原有勾选。要应用这组推荐，请在 **模型 → 恢复默认 → 同步到 CC Switch** 后按提示重启 Codex。红字标明已知问题。[压测范围](GUIDE.md#route-checks)

</details>

<details>
<summary><strong>已知限制与测试范围</strong></summary>

- 每条推荐线路至少实测通过一种 CodeBuddy 媒体生成任务。1.6.8 不向对话模型直传原始音视频。实际可用性取决于账号权限和上游服务。
- 全新环境已验证安装、登录、自动登记和手动确认聚合。测试环境缺少已登录的 Codex，尚未在同一全新环境验证到最终目录生成。已有 Codex 的主机重启后能列出 18 条线路。
- 图片输入取决于模型支持。请勿把图文标记理解为支持生成图片、音频或视频。公开摘要和展开方式取决于上游输出与 Codex 客户端。

</details>

## 开发计划

- [x] Windows 托盘应用、中英文界面与自动更新
- [x] CC Switch 聚合、模型目录同步与本机用量统计
- [ ] macOS 桌面版（计划中，暂无发布日期）
- [ ] 在两个平台上验证安装、聚合与模型切换

## 帮助与反馈

[安装与使用](GUIDE.md) · [故障排查](FAQ.md) · [版本记录](CHANGELOG.md) · [提交问题](https://github.com/Solo-T/WBLink/issues)

Issue 公开可见。提交前请移除密钥、账号信息和项目内容。WBLink 是独立第三方工具，与 OpenAI、腾讯及 CC Switch 团队无官方隶属关系。
