**简体中文** · [English](CHANGELOG.en.md)　|　[首页](README.md) · [完整教程](GUIDE.md) · [全部发行版本](https://github.com/Solo-T/WBLink/releases)

# WBLink 更新日志

## [1.6.9](https://github.com/Solo-T/WBLink/releases/tag/v1.6.9) · 子智能体与工具调用

- 改进 Codex v2 子任务的首发、追加和结果回传。请从 WBLink 模型发起。若发起方没有提供可读正文，WBLink 会在调用 CodeBuddy 前停止。
- 修复单次只读目录查询可能被重复执行的问题。优化多轮工具调用与图片传输，补充缓存读写统计。切换模型可能触发额外的上下文压缩，失败请求也可能计费。
- 当前默认推荐 8 条线路，升级保留原有选择。模型页可查看分项实测和已知问题。原始音视频直传仍不可用，媒体生成工具可能单独收费。

**升级**　等当前任务结束，在 **设置 → 检查更新** 下载并重启 WBLink。核对模型选择，同步到 CC Switch，保存工作后完全退出并重开 Codex。

## [1.6.8](https://github.com/Solo-T/WBLink/releases/tag/v1.6.8) · CodeBuddy 媒体工具与线路验收

- 支持生图、改图、文生视频和单图生成短视频。每次由 WBLink 弹窗确认，生成可能另行计费。[媒体教程](GUIDE.md#media)
- 增加媒体请求跨重连、跨模型防重，优化多轮工具调用和图片传输。
- 18 条推荐加入 Hy4 和 Claude Opus 5.5。两条 Gemini 线路经 CLI 直传音视频未通过，保留手选并标明问题。升级保留已有勾选。

## [1.6.7](https://github.com/Solo-T/WBLink/releases/tag/v1.6.7) · 线路压测与模型推荐

- 适配 CC Switch 4.0.60 与 Codex 0.179 的工具调用和多轮结果传递。首次辅助安装会校验 4.0.60 官方 MSI，已有安装保持不变。
- 模型页新增 **推荐 · 压测通过** 标记。18 条推荐线路通过连续十次工具调用、图片输入、96 轮合成历史与本地音视频工具联测。已知问题用红字提示。测试有明确范围，实际速度、模型和费用取决于账号、网络与上游服务。
- 升级保留原有勾选。要使用新推荐，在 **模型 → 恢复默认 → 同步到 CC Switch** 后按提示重启 Codex。升级 WBLink 请在任务结束后使用 **设置 → 检查更新**。

## [1.6.6](https://github.com/Solo-T/WBLink/releases/tag/v1.6.6) · Astra 多轮工具调用与重试提示

- 改善 Astra 连续调用工具后的回复。WBLink 会把能准确识别的历史调用还原为工具名和参数，减少模型照抄内部调用格式的机会。
- 当 Codex 自动重试时，WBLink 会拦截命中的重复请求，并保留首次失败的原因，例如工具未声明或参数格式错误。正常的工具续轮仍可能分别计费。
- 在 1.6.5 中等待任务结束，再打开 **设置 → 检查更新 → 下载更新 → 重启更新**。无需重新配置 CC Switch。

## [1.6.5](https://github.com/Solo-T/WBLink/releases/tag/v1.6.5) · 托盘窗口还原

- 修复最小化后单击托盘图标或双击桌面快捷方式仍看不到面板的问题。点 × 继续隐藏到托盘。
- 旧版无法打开时，等任务完成，右键托盘退出，再运行新安装器。可正常打开时，用 **设置 → 检查更新 → 下载更新 → 重启更新**。

## [1.6.4](https://github.com/Solo-T/WBLink/releases/tag/v1.6.4) · 强退恢复

- 在任务管理器结束窗口进程后，后台会等正在进行的任务完成再释放端口。
- 安装器能识别标准安装的 1.6.3 遗留服务，核对归属后请求正常退出。

## [1.6.3](https://github.com/Solo-T/WBLink/releases/tag/v1.6.3) · 模型目录和外观

- 重启更新时，新窗口会等待旧窗口退出。Codex 中的模型名统一保留一个 `（WBLink）` 后缀。
- 模型页采用 CodeBuddy CLI 最近写入本机的完整目录，沿用其名称与顺序。**模型 → 刷新** 重读目录。同步前请核对不可用的线路。
- 新增独立的 W 图标。**设置 → 外观** 可选浅色或深色，默认浅色，重开后保留选择。

## [1.6.2](https://github.com/Solo-T/WBLink/releases/tag/v1.6.2) · 首页状态

- 修复 CC Switch 重新排版配置引起的误报，聚合完成后刷新首页。重开 Codex 后清除过期的重启提示。

## [1.6.1](https://github.com/Solo-T/WBLink/releases/tag/v1.6.1) · 界面语言

- **设置 → 语言** 支持跟随系统、简体中文和 English。跟随系统时，中文 Windows 使用简体中文，其他系统语言使用英语。切换立即生效并保存在本机，不改变模型或会话。

## [1.6.0](https://github.com/Solo-T/WBLink/releases/tag/v1.6.0) · Windows 预发布版

- 提供 Windows 托盘窗口、CC Switch 接入、模型勾选和本机用量统计。
