<p align="center">
  <img src="assets/logo.svg" width="72" height="72" alt="Simple Chat Hub logo">
</p>

# Simple Chat Hub

**Ask once. Cross-check multiple AIs.**

[Website](https://chathub.aipilot.cc/?lang=en) · [FAQ](https://chathub.aipilot.cc/faq?lang=en) · [Feedback](https://chathub.aipilot.cc/feedback?lang=en) · [Changelog](https://chathub.aipilot.cc/changelog?lang=en)

**[English](README.md)** · [简体中文](README_CN.md) · [繁體中文](README_TW.md) · [Español](README_ES.md) · [Русский](README_RU.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Português](README_PT_BR.md) · [日本語](README_JA.md) · [한국어](README_KO.md)

Simple Chat Hub is a free browser extension and desktop app. Ask ChatGPT, Claude and Gemini at once, compare answers side by side, then follow up with each. Pick one AI to summarize where they agree and differ.

Use your own accounts on the AI websites. You don’t need a Simple Chat Hub account or an API key. Each platform’s sign-in requirements, subscriptions and usage limits still apply.

![Simple Chat Hub with ChatGPT, Gemini and DeepSeek answering the same travel question side by side, and ChatGPT summarizing the replies in the summary column](screenshots/workspace-writing-en.png)

Real product interface

## Ways to use it

- **Learn a new concept.** Read several explanations and examples side by side, then keep asking wherever it is explained best.
- **Research and review material.** Give the same material to several AIs, then use Summarize replies to find the agreement and what still needs checking.
- **Troubleshoot a technical problem.** Compare different approaches and dig into one.

## Features

- **Ask once, compare side by side.** Send the same question to every platform in the current space; answers appear side by side on the platforms’ own pages. Attach files by selecting, pasting or dragging them in.
- **Summarize replies.** Pick a platform to combine all the answers into a conclusion, the agreement, the differences and what to watch out for. Compare anonymously, and keep asking in the summary.
- **Follow up separately.** Each platform keeps its own context, so you can keep asking on any one of them.
- **Spaces for each task.** Save platform combinations for learning, research or coding and switch with shortcuts. Up to 8 columns, several tabs per column, adjustable widths.
- **Prompt library and prompt optimization.** Insert saved instructions in one click, and rewrite your idea more clearly.
- **Long screenshots.** Save a complete conversation from one platform as a long image for desktop or mobile reading.
- **Saved conversations.** Save the platforms’ current conversation links, the layout and the latest summary, then reopen them in one click.
- **Launch links.** Open Hub with a question from Alfred, Raycast or another launcher, and send it automatically or just fill it in.
- **More details.** Over 30 built-in AI platforms from around the world, plus custom websites. Custom shortcuts, light and dark themes, and 10 interface languages.

## Desktop app

Same features as the extension, plus:

- **Global shortcut:** press ⌥⇧Space (Alt+Shift+Space on Windows and Linux) in any app to show or hide it.
- **Its own window:** no browser tab needed; close the window and it waits in the menu bar or tray.
- **Loading and sign-in** The desktop app opens each site directly, which usually makes loading pages and signing in more reliable.

[Download the desktop app (Windows / macOS / Linux)](https://chathub.aipilot.cc/?lang=en#download)

## Install

**Desktop app** · Windows / macOS / Linux

[Download app](https://chathub.aipilot.cc/?lang=en#download) · [GitHub Releases](https://github.com/jackyr/simple-chat-hub-extension/releases)

The macOS and Windows installers are currently not signed with a developer certificate, and the macOS app has not been notarized by Apple. When you first install or open the app, your system may report that it cannot verify the developer or publisher. Get installers from the official download page or this project’s GitHub Releases. On macOS, open the DMG and move the app to Applications. If the first launch is blocked, confirm you trust the download, then open System Settings → Privacy & Security, scroll to Security, and choose Open Anyway. Confirm Open and authenticate if prompted.

Install from your browser's official extension store:

- [Chrome Web Store](https://chromewebstore.google.com/detail/dpfkgaedamhcmkkgeiajeggihmfjhhlj)
- [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/simple-chat-hub/plaobjkecadfmaglmhdaolohmckjgnom)
- [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/simple-chat-hub/)

For offline installation, download a packaged file from the [repository file list](https://github.com/jackyr/simple-chat-hub-extension): `.crx.zip` for Chrome / Edge or `.xpi.zip` for Firefox. Extract the archive before installing. Manual installation is subject to browser and operating system restrictions; store installation is recommended.

## Get started

1. After installing, click the Simple Chat Hub icon in your browser toolbar (pin it for easy access).
2. Sign in to the platforms you need in their columns. If a platform cannot sign in inside its column, click the hint icon on its tab, sign in in a new tab and come back.
3. Ask in the shared input and read the answers side by side; when you want a conclusion, open Summarize replies in the sidebar.

The extension is free. Each platform sets its own accounts, subscriptions, usage limits and network requirements. Automatic filling and sending depend on each platform’s web page; after a platform redesign you may briefly need to send manually while we adapt through configuration updates. Whether attachments send also depends on the platform. Summaries come from the platform you choose, so double-check important conclusions.

## Open Hub from Alfred or another launcher

1. Hover over the desired space in the sidebar and choose **Copy launch link** from its menu.
2. Paste the copied link into your launcher's URL action. It already contains your installation's Hub address and the selected platforms.
3. Have the launcher replace `{query}` with the question, URL-encoded once, and open a **new tab** in the browser and profile where the extension is installed.
4. The copied link includes `send=1` to send after the platforms are ready. Remove `send=1` to fill the shared input without sending.

Use your own copied link: extension addresses vary between browsers, profiles and installation methods. See the [website FAQ](https://chathub.aipilot.cc/faq?lang=en#launch-link) for more help.

## Platforms

Built-in platforms include ChatGPT, Gemini, Claude, DeepSeek, Copilot, Grok, Perplexity, Qwen, Kimi, Doubao, Yuanbao, Mistral, Meta and Z.ai, among others. You can also add custom websites in Settings.

The extension currently supports all built-in platforms. Browser privacy settings and changes to a site’s sign-in rules can affect loading and sign-in.

[See all supported platforms and current issues](https://chathub.aipilot.cc/platforms?lang=en)

## Data and privacy

Your personal data, including spaces, prompt library entries and saved conversation links, is stored locally. Questions and attachments are sent to the AI platforms you choose.

Summarize replies reads the platforms’ answers locally and sends them directly to the platform you choose to summarize with, never through Simple Chat Hub servers.

We use Google Analytics to anonymously collect basic interface usage statistics (such as button clicks and keyboard shortcuts) and error statistics to improve the product.

When you use prompt optimization, the text you enter is sent to Simple Chat Hub servers for processing. We do not collect or store this text.

[Who receives the replies?](https://chathub.aipilot.cc/faq?lang=en#summary) · [What data does SCH collect?](https://chathub.aipilot.cc/faq?lang=en#privacy)

## Feedback

Report a problem or suggest an improvement through the [feedback page](https://chathub.aipilot.cc/feedback?lang=en) or [GitHub Issues](https://github.com/jackyr/simple-chat-hub-extension/issues). For a bug report, include the platform, browser, extension version and steps to reproduce it.

## Donations

Developing and maintaining this is not easy. If you like this extension or find it helpful, buy me a cup of coffee!

| [Buy Me A Coffee](https://buymeacoffee.com/jackyrao)                                                                          | [PayPal](https://paypal.me/jackyrao)                                                                             | WeChat                                                  |
| ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| <a href="https://buymeacoffee.com/jackyrao" target="_blank"><img src="qrcodes/bmc.png" width="200" alt="Buy Me A Coffee"></a> | <a href="https://paypal.me/jackyrao" target="_blank"><img src="qrcodes/paypal.png" width="200" alt="PayPal"></a> | <img src="qrcodes/wechat.png" width="200" alt="WeChat"> |

## Donors

Thank you to our wonderful sponsors for the project! Your support helps keep it alive.

[View the donor list](DONORS.md)
