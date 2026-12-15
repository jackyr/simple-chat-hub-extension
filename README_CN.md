<p align="center">
  <img src="assets/logo.svg" width="72" height="72" alt="Simple Chat Hub 标志">
</p>

# Simple Chat Hub

**一次提问，多个 AI 交叉验证。**

[官方网站](https://chathub.aipilot.cc/?lang=zh-CN) · [常见问题](https://chathub.aipilot.cc/faq?lang=zh-CN) · [问题反馈](https://chathub.aipilot.cc/feedback?lang=zh-CN) · [更新日志](https://chathub.aipilot.cc/changelog?lang=zh-CN)

[English](README.md) · **[简体中文](README_CN.md)** · [繁體中文](README_TW.md) · [Español](README_ES.md) · [Русский](README_RU.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Português](README_PT_BR.md) · [日本語](README_JA.md) · [한국어](README_KO.md)

Simple Chat Hub 是免费的浏览器扩展和桌面客户端。用自己的网页账号同时问 DeepSeek、豆包和千问，并排看回答、分别追问，再选一个 AI 总结共识和分歧。

无需注册 Simple Chat Hub 账号或配置 API Key。各平台的登录要求、订阅和用量限制仍然适用。

![Simple Chat Hub：ChatGPT、Gemini 与 DeepSeek 并排回答同一个旅行问题，右侧总结列由 ChatGPT 给出对比总结](screenshots/workspace-writing-zh-CN.png)

真实产品界面

## 可以这样使用

- **学一个新概念。** 几个 AI 的解释和例子放在一起看，哪家讲得最清楚就在哪家接着问。
- **查资料、做研究。** 同一份材料交给多个 AI 提炼，用对比总结找出共识和需要核实的地方。
- **排查技术问题。** 对比不同的排查思路，选一个方向深入。

## 主要功能

- **一次提问，并排对照。** 同一个问题发给当前空间里的所有平台，回答在原平台页面里并排显示；可以附带文件，点选、粘贴或拖入都可以。
- **对比总结。** 选一个平台汇总所有回答：综合结论、共识、分歧与取舍、需要注意。可以匿名比较，也可以在总结里继续追问。
- **各自接着聊。** 每个平台保留自己的上下文，可以在任意平台单独追问。
- **按任务分空间。** 为学习、研究、编程保存不同的平台组合，快捷键切换；最多 8 列，每列可放多个标签，列宽随意调整。
- **提示词库与提示词优化。** 常用指令一键插入；把想法改写得更清楚。
- **对话长图。** 把单个平台的完整对话存成长图，适合电脑或手机阅读。
- **已保存对话。** 保存各平台当前的对话链接、布局和最近一次对比总结，之后一键回到原来的对话。
- **调用链接。** 从 Alfred、Raycast 等启动器带着问题打开，自动发送或只填入。
- **更多细节。** 内置 30 多个国内外 AI 平台，可添加自定义网站；自定义快捷键、浅色 / 深色主题、10 种界面语言。

## 桌面客户端

功能和扩展一样，另外：

- **全局快捷键：** 在任何应用里按 ⌥⇧Space（Windows / Linux 为 Alt+Shift+Space）唤出或隐藏。
- **独立窗口：** 不占浏览器标签页，关掉窗口就收进菜单栏或托盘。
- **登录与加载** 桌面客户端直接打开各平台网页，加载和登录通常更稳定。

[下载桌面客户端（Windows / macOS / Linux）](https://chathub.aipilot.cc/?lang=zh-CN#download)

## 安装

**桌面客户端** · Windows / macOS / Linux

[下载客户端](https://chathub.aipilot.cc/?lang=zh-CN#download) · [GitHub Releases](https://github.com/jackyr/simple-chat-hub-extension/releases)

目前，macOS 和 Windows 安装包均未使用开发者证书签名，macOS 版也未经过 Apple 公证。首次安装或打开时，系统可能提示无法验证开发者或发布者。请从官网下载区或本项目的 GitHub Releases 获取安装包。 在 macOS 上，打开 DMG 并将应用拖入“应用程序”。如果首次打开被阻止，请在确认下载来源可信后，打开“系统设置 → 隐私与安全性”，向下滚动到“安全性”并点击“仍要打开”；再次确认打开，并按提示验证身份。

从浏览器官方扩展商店安装：

- [Chrome 扩展商店](https://chromewebstore.google.com/detail/dpfkgaedamhcmkkgeiajeggihmfjhhlj)
- [Microsoft Edge 扩展商店](https://microsoftedge.microsoft.com/addons/detail/simple-chat-hub/plaobjkecadfmaglmhdaolohmckjgnom)
- [Firefox 扩展商店](https://addons.mozilla.org/firefox/addon/simple-chat-hub/)

需要离线安装时，可从[仓库文件列表](https://github.com/jackyr/simple-chat-hub-extension)下载对应安装包：Chrome / Edge 使用 `.crx.zip`，Firefox 使用 `.xpi.zip`，解压后安装。手动安装受浏览器及操作系统限制，建议优先使用官方商店。

## 开始使用

1. 安装后，点击浏览器工具栏中的 Simple Chat Hub 图标打开（建议先把图标固定到工具栏）。
2. 在各栏中登录需要的平台。某个平台在栏内登录不了时，点标签上的提示图标，在新标签页登录后回来即可。
3. 在统一输入框提问，并排阅读回答；需要结论时，在侧栏打开对比总结。

扩展免费。各平台的账号、订阅、使用额度和网络要求由平台决定。自动填写和发送依赖各平台网页的结构，个别平台改版后可能需要暂时手动发送，我们会通过配置更新持续适配；附件能否发送成功也取决于平台本身。对比总结由你选择的平台生成，重要结论请再核实。

## 从 Alfred 等外部工具打开 Hub

1. 将鼠标移到侧栏中的目标空间，在菜单中选择**复制调用链接**。
2. 将链接粘贴到启动器的 URL 操作中。链接已包含当前安装的 Hub 地址和所选平台。
3. 让工具把 `{query}` 替换为仅经过一次 URL 编码的问题，并在安装了扩展的浏览器及配置文件中**新建标签页**打开。
4. 复制的链接默认带有 `send=1`，会在平台就绪后自动发送；删除 `send=1` 则只填入统一输入栏，供你继续编辑。

请使用自己复制的链接，不同浏览器、配置文件和安装方式的扩展地址可能不同。更多说明见[官网常见问题](https://chathub.aipilot.cc/faq?lang=zh-CN#launch-link)。

## 支持的平台

内置 ChatGPT、Gemini、Claude、DeepSeek、Copilot、Grok、Perplexity、千问、Kimi、豆包、元宝、Mistral、Meta、Z.ai 等平台，也可以在设置中添加自定义网站。

扩展目前支持打开所有内置平台。浏览器的隐私设置或平台登录规则变化，可能影响页面加载和登录。

[查看所有支持的平台与修复进度](https://chathub.aipilot.cc/platforms?lang=zh-CN)

## 数据与隐私说明

你的空间、提示词库和已保存对话链接等个人数据均保存在本地。提问和附件会发送给你选择的 AI 平台。

对比总结在本地读取各平台的回答，直接发给你选择的总结平台，不经过 Simple Chat Hub 服务器。

我们会通过 Google Analytics 匿名收集基本的界面使用统计（如按钮点击、快捷键）和错误统计，用于改进产品。

使用“优化提示词”时，输入的文字会发送至 Simple Chat Hub 服务端处理，我们不会收集和保存这些数据。

[总结时，回答会发给谁？](https://chathub.aipilot.cc/faq?lang=zh-CN#summary) · [SCH 会收集哪些数据？](https://chathub.aipilot.cc/faq?lang=zh-CN#privacy)

## 问题反馈

可以通过[反馈页面](https://chathub.aipilot.cc/feedback?lang=zh-CN)或 [GitHub Issues](https://github.com/jackyr/simple-chat-hub-extension/issues)报告问题、提出建议。反馈故障时，请附上平台、浏览器、扩展版本及复现步骤。

## 打赏

开发维护不易，如果您喜欢本扩展或者觉得对您有所帮助，请我喝一杯咖啡吧！

| [Buy Me A Coffee](https://buymeacoffee.com/jackyrao)                                                                          | [PayPal](https://paypal.me/jackyrao)                                                                             | 微信                                                  |
| ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| <a href="https://buymeacoffee.com/jackyrao" target="_blank"><img src="qrcodes/bmc.png" width="200" alt="Buy Me A Coffee"></a> | <a href="https://paypal.me/jackyrao" target="_blank"><img src="qrcodes/paypal.png" width="200" alt="PayPal"></a> | <img src="qrcodes/wechat.png" width="200" alt="微信"> |

## 赞助者

感谢项目的赞助者！您的支持帮助我保持项目的持续发展

[查看赞助者名单](DONORS.md)
