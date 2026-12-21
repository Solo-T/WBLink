<div align="center">

<img src="assets/WBLink.png" width="64" alt="">

# WBLink

**简体中文** · [English](README.en.md)

**在 Codex 里使用 CodeBuddy 模型，保留原来的默认线路。**

免填 API Key，免配数据库，无需手动搭建 Python 环境。

[![Windows x64](https://img.shields.io/badge/Windows-x64-1769aa?style=flat-square)](https://github.com/Solo-T/WBLink/releases/tag/v1.6.5)
[![正式版 1.6.5](https://img.shields.io/badge/v1.6.5-%E6%AD%A3%E5%BC%8F-087769?style=flat-square)](https://github.com/Solo-T/WBLink/releases/tag/v1.6.5)
[![下载 Online.exe](https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-Online.exe%20%C2%B7%200.83%20MiB-006b55?style=flat-square)](https://github.com/Solo-T/WBLink/releases/download/v1.6.5/WBLink-1.6.5-Windows-x64-Online.exe)

[**下载 Windows 版**](https://github.com/Solo-T/WBLink/releases/download/v1.6.5/WBLink-1.6.5-Windows-x64-Online.exe) · [三步上手](#安装教程) · [完整教程](GUIDE.md) · [常见问题](FAQ.md) · [更新日志](CHANGELOG.md)

</div>

![示意图，在 Codex 选择带 WBLink 后缀的模型，右侧为 Python 问答示例](assets/codex-demo.png)

## 为什么用 WBLink？

- **双击安装，托盘常驻。** 自动准备 [CodeBuddy Code CLI](https://www.codebuddy.cn/docs/cli/overview)，协助安装 [CC Switch](https://github.com/farion1231/cc-switch)。无需手填 API 地址，也不用装 WorkBuddy 桌面端。
- **随时切回原线路。** 需要 CodeBuddy 时，选带 `（WBLink）` 后缀的模型。选回原模型即可切回。要移除接入，使用 **设置 → 撤销接入**。
- **按需选模型，看得见用量。** 从 18 条推荐线路中勾选账号可用的模型，也能添加扩展模型。图文标记提示是否支持图片输入。按模型比较已报积分、请求成功率、首字耗时中位数和最近请求。
- **在本机转发。** WBLink 在你的电脑上运行，项目方不设中转服务器。文件修改、命令执行和审批仍由 Codex 管理。

> [!IMPORTANT]
> **模型请求发往哪里？**  
> 本机 Codex → CC Switch → WBLink → CodeBuddy Code CLI → CodeBuddy 云端服务。  
> 提示词、上下文、附件和工具结果可能离开电脑。请只发送获准共享的内容，调用可能消耗积分。

<details>
<summary><strong>安全与隐私 · 源码未公开 · Windows 安装器尚未签名</strong></summary>

登录由 CodeBuddy 处理。WBLink 读取本机 CLI 模型目录并在本地记录用量。安装依赖、检查更新也会联网。软件更新清单已单独签名。[查看安装包校验方法和数据说明](GUIDE.md#安全与隐私)。

</details>

## 安装教程

1. **先登录 Codex。** 在 Windows x64 上确认原模型可用，准备好有 CodeBuddy CLI 使用权限的账号。
2. **运行[在线安装器](https://github.com/Solo-T/WBLink/releases/download/v1.6.5/WBLink-1.6.5-Windows-x64-Online.exe)。** 按首页提示准备好 CC Switch，登录 CodeBuddy。若提示首次确认，在 CC Switch 的 **Codex → 聚合** 添加 WBLink，保留原默认供应商。
3. **重开 Codex。** WBLink 首页显示同步数量后，新建对话，选择带 `（WBLink）` 后缀的模型。保持 WBLink 与 CC Switch 在后台运行。

下载 Python 或 Node.js 不顺利时，可用内含运行环境的 [Setup.exe · 46.47 MiB](https://github.com/Solo-T/WBLink/releases/download/v1.6.5/WBLink-1.6.5-Windows-x64-Setup.exe)。首次配置和登录仍需联网。[完整图文教程](GUIDE.md) · [校验安装包](https://github.com/Solo-T/WBLink/releases/tag/v1.6.5)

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
<summary><strong>已知限制与测试范围</strong></summary>

- 1.6.0 的 Windows 测试中，18 条线路均可见，16 条通过严格识图检查。**Claude Sonnet 5.5** 的回复被协议层拒绝，**Hy4** 的结果未通过五色顺序匹配。已调整图文指令，1.6.5 未重跑付费识图。
- 全新环境已验证安装、登录、自动登记和手动确认聚合。测试环境缺少已登录的 Codex，尚未在同一全新环境验证到最终目录生成。已有 Codex 的主机重启后能列出 18 条线路。
- 图片输入取决于模型支持。请勿把图文标记理解为支持生成图片、音频或视频。公开摘要和展开方式取决于上游输出与 Codex 客户端。

</details>

## 帮助与反馈

[安装与使用](GUIDE.md) · [故障排查](FAQ.md) · [版本记录](CHANGELOG.md) · [提交问题](https://github.com/Solo-T/WBLink/issues)

Issue 公开可见。提交前请移除密钥、账号信息和项目内容。WBLink 是独立第三方工具，与 OpenAI、腾讯及 CC Switch 团队无官方隶属关系。
