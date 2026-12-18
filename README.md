# Codex Pulse Windows

在 Windows 托盘查看 Codex 用量、额度和重置动态。

**[下载最新版 v0.1.7](https://github.com/ChaoJiTuoLuKING/codex-pulse-windows-app/releases/latest)** · [测试与反馈说明](TESTING.md)

本页面仅提供 Windows 安装包和使用说明。当前版本为 v0.1.7。

## 0.1.7 更新

- 修复最新版 Codex CLI 目录变动导致 Windows 无法找到额度读取程序的问题，兼容 npm / pnpm / bun / nvm / fnm / volta / Scoop、桌面端、Microsoft Store 及 VS Code / Cursor 扩展路径。
- 修复多次刷新并发互相打断的问题，并消除启动早期的状态初始化竞态，加快首次额度读取响应。
- 修复重置卡片中点击引用推文或详情链接跳转错误的问题，移除重复的「查看原帖」按钮。
- 可直接下载 EXE，也可下载 `Codex-Pulse-0.1.7-windows-x64.zip`（含安装包、中文说明与校验值）。建议从托盘退出旧版本后覆盖安装，无需先卸载。

## 适用范围

支持 Windows 11 x64（Intel / AMD）。Windows 10、Windows ARM 和 WSL 不在当前已验证范围。

## 安装与启动

1. 打开上方发布页，在 Assets 中下载 `CodexPulse_0.1.7_x64-setup.exe` 或 `Codex-Pulse-0.1.7-windows-x64.zip`。
2. 安装包未签名，可能出现 SmartScreen 提示。确认下载地址和校验值后再决定是否继续；如被系统策略阻止，请反馈，不要关闭安全防护。
3. 按安装向导完成安装，从开始菜单打开 Codex Pulse。
4. 程序默认进入托盘、不弹面板；在右下角托盘（可能位于隐藏图标区域）找到图标，单击打开。
5. 用量未读取时，通过托盘菜单选择 Codex 目录，通常是用户目录下的 `.codex`。
6. 当前账号额度需要已安装且已登录的 Codex 桌面端或 CLI；无法确认账号时请更新 Codex 后重试。

SHA-256：`6e8fad0817fccb229db93de86f4764193df87c558c6260b946d496dd47d394ef`

## 使用说明与注意事项

- 消耗总量按所选目录的本地历史统计，不会按当前账号自动过滤。
- 极小屏幕工作区会整体缩小内容，字号也会相应变小。
- 点击通知按设计不打开面板；首次启动不弹窗口也是正常行为。
- 卸载保留应用设置和通知去重记录，不删除 Codex 日志目录。
- 当前没有软件自动更新；后续版本请通过此页面下载覆盖安装。

出现崩溃、统计明显错误、通知过多、安装或升级失败时，请优先反馈。详细步骤见 [TESTING.md](TESTING.md)。

重置动态来自独立网络接口，不依赖本机是否安装 Codex。接口限流时按倒计时等待重试；无法读取当前账号额度时额度灯显示灰色。
