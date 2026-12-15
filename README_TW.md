<p align="center">
  <img src="assets/logo.svg" width="72" height="72" alt="Simple Chat Hub 標誌">
</p>

# Simple Chat Hub

**一次提問，多個 AI 交叉驗證。**

[官方網站](https://chathub.aipilot.cc/?lang=zh-TW) · [常見問題](https://chathub.aipilot.cc/faq?lang=zh-TW) · [問題回饋](https://chathub.aipilot.cc/feedback?lang=zh-TW) · [更新紀錄](https://chathub.aipilot.cc/changelog?lang=zh-TW)

[English](README.md) · [简体中文](README_CN.md) · **[繁體中文](README_TW.md)** · [Español](README_ES.md) · [Русский](README_RU.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Português](README_PT_BR.md) · [日本語](README_JA.md) · [한국어](README_KO.md)

Simple Chat Hub 把 ChatGPT、Gemini、Claude、DeepSeek、豆包、Kimi 等 AI 平台的網頁版並排放在同一個視窗。在統一輸入框寫一次問題，各平台同時作答；再用比較總結，讓一個 AI 讀完所有回答，告訴你哪些觀點一致、哪些說法不同、最後結論是什麼。

用的就是各平台網頁版與你已登入的帳號，不需要 API Key，也不需要註冊 Simple Chat Hub 帳號。

![Simple Chat Hub：ChatGPT、Gemini 與 DeepSeek 並排回答同一個旅行問題，右側總結欄由 ChatGPT 給出比較總結](screenshots/workspace-writing-zh-TW.png)

實際產品介面

## 可以這樣使用

- **學一個新概念。** 把幾個 AI 的解釋和例子放在一起看，哪家講得最清楚就在哪家接著問。
- **查資料、做研究。** 同一份資料交給多個 AI 整理，用比較總結找出共識和需要查證的地方。
- **排查技術問題。** 比較不同的排查思路，選一個方向深入。

## 主要功能

- **一次提問，並排對照。** 同一個問題傳給目前空間裡的所有平台，回答在原平台頁面裡並排顯示；可以附加檔案，點選、貼上或拖入都可以。
- **比較總結。** 選一個平台彙整所有回答：綜合結論、共識、分歧與取捨、需要注意。可以匿名比較，也可以在總結裡繼續追問。
- **各自接著聊。** 每個平台保留自己的上下文，可以在任一平台單獨追問。
- **依任務分空間。** 為學習、研究、程式開發儲存不同的平台組合，用快捷鍵切換；最多 8 欄，每欄可放多個分頁，欄寬自由調整。
- **提示詞庫與提示詞最佳化。** 常用指令一鍵插入；把想法改寫得更清楚。
- **對話長圖。** 把單一平台的完整對話存成長圖，適合電腦或手機閱讀。
- **已儲存對話。** 儲存各平台目前的對話連結、排列和最近一次比較總結，之後一鍵回到原來的對話。
- **呼叫連結。** 從 Alfred、Raycast 等啟動器帶著問題開啟，自動傳送或只填入。
- **更多細節。** 內建 30 多個中國及國際 AI 平台，可新增自訂網站；自訂快捷鍵、淺色 / 深色主題、10 種介面語言。

## 桌面用戶端

功能和擴充功能一樣，另外還有：

- **全域快捷鍵：** 在任何應用程式中按 ⌥⇧Space（Windows / Linux 為 Alt+Shift+Space）叫出或隱藏。
- **獨立視窗：** 不佔瀏覽器分頁，關掉視窗就收進選單列或系統匣。
- **登入與載入** 桌面用戶端直接開啟各平台網頁，載入和登入通常更穩定。

[下載桌面用戶端（Windows / macOS / Linux）](https://chathub.aipilot.cc/?lang=zh-TW#download)

## 安裝

**桌面用戶端** · Windows / macOS / Linux

[下載用戶端](https://chathub.aipilot.cc/?lang=zh-TW#download) · [GitHub Releases](https://github.com/jackyr/simple-chat-hub-extension/releases)

目前，macOS 和 Windows 安裝套件均未使用開發者憑證簽署，macOS 版也未經 Apple 公證。首次安裝或開啟時，系統可能提示無法驗證開發者或發行者。請從官方網站的下載區或本專案的 GitHub Releases 取得安裝套件。 在 macOS 上，打開 DMG 並將 App 拖入「應用程式」。如果首次開啟遭到阻擋，請先確認下載來源可信，再前往「系統設定 → 隱私權與安全性」，向下捲動至「安全性」並按一下「仍要打開」；再次確認開啟，並依提示驗證身分。

從瀏覽器官方擴充功能商店安裝：

- [Chrome Web Store](https://chromewebstore.google.com/detail/dpfkgaedamhcmkkgeiajeggihmfjhhlj)
- [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/simple-chat-hub/plaobjkecadfmaglmhdaolohmckjgnom)
- [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/simple-chat-hub/)

需要離線安裝時，可從[儲存庫檔案清單](https://github.com/jackyr/simple-chat-hub-extension)下載對應安裝包：Chrome / Edge 使用 `.crx.zip`，Firefox 使用 `.xpi.zip`，解壓縮後安裝。手動安裝受瀏覽器及作業系統限制，建議優先使用官方商店。

## 開始使用

1. 安裝後，點擊瀏覽器工具列中的 Simple Chat Hub 圖示開啟（建議先把圖示固定到工具列）。
2. 在各欄登入需要的平台。某個平台無法在欄內登入時，點分頁上的提示圖示，在新分頁登入後回來即可。
3. 在統一輸入框提問，並排閱讀回答；需要結論時，在側欄打開比較總結。

擴充功能免費。各平台的帳號、訂閱、使用額度與網路需求由平台決定。自動填入與傳送依賴各平台網頁的結構，個別平台改版後可能暫時需要手動傳送，我們會透過設定更新持續支援；附件能否成功傳送也取決於平台本身。比較總結由你選擇的平台產生，重要結論請再查證。

## 從 Alfred 等外部工具開啟 Hub

1. 將滑鼠移到側欄中的目標空間，在選單中選擇**複製呼叫連結**。
2. 將連結貼到啟動器的 URL 操作中。連結已包含目前安裝的 Hub 位址和所選平台。
3. 讓工具把 `{query}` 替換為僅經過一次 URL 編碼的問題，並在安裝了擴充功能的瀏覽器及設定檔中**開啟新分頁**。
4. 複製的連結預設帶有 `send=1`，會在平台就緒後自動傳送；刪除 `send=1` 則只填入統一輸入框，供你繼續編輯。

請使用自己複製的連結，不同瀏覽器、設定檔和安裝方式的擴充功能位址可能不同。更多說明見[官網常見問題](https://chathub.aipilot.cc/faq?lang=zh-TW#launch-link)。

## 支援的平台

內建 ChatGPT、Gemini、Claude、DeepSeek、Copilot、Grok、Perplexity、千問、Kimi、豆包、元寶、Mistral、Meta、Z.ai 等平台，也可以在設定中新增自訂網站。

擴充功能目前支援開啟所有內建平台。瀏覽器的隱私權設定或平台登入規則的變動，可能影響網頁載入和登入。

[查看所有支援的平台與修復進度](https://chathub.aipilot.cc/platforms?lang=zh-TW)

## 資料與隱私說明

你的空間、提示詞庫和已儲存對話連結等個人資料均保存在本機。提問和附件會傳送給你選擇的 AI 平台。

比較總結在本機擷取各平台的回答，直接傳給你選擇的總結平台，不經過 Simple Chat Hub 伺服器。

我們會透過 Google Analytics 匿名收集基本的介面使用統計（如按鈕點擊、快捷鍵）和錯誤統計，用於改進產品。

使用「最佳化提示詞」時，輸入的文字會傳送至 Simple Chat Hub 伺服器處理，我們不會收集或儲存這些資料。

[總結時，回答會傳給誰？](https://chathub.aipilot.cc/faq?lang=zh-TW#summary) · [SCH 會收集哪些資料？](https://chathub.aipilot.cc/faq?lang=zh-TW#privacy)

## 問題回饋

可以透過[回饋頁面](https://chathub.aipilot.cc/feedback?lang=zh-TW)或 [GitHub Issues](https://github.com/jackyr/simple-chat-hub-extension/issues)回報問題、提出建議。回報故障時，請附上平台、瀏覽器、擴充功能版本及重現步驟。

## 贊助

開發維護不易，如果你喜歡這個擴充功能或覺得有幫助，請我喝一杯咖啡吧！

| [Buy Me A Coffee](https://buymeacoffee.com/jackyrao)                                                                          | [PayPal](https://paypal.me/jackyrao)                                                                             | 微信                                                  |
| ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| <a href="https://buymeacoffee.com/jackyrao" target="_blank"><img src="qrcodes/bmc.png" width="200" alt="Buy Me A Coffee"></a> | <a href="https://paypal.me/jackyrao" target="_blank"><img src="qrcodes/paypal.png" width="200" alt="PayPal"></a> | <img src="qrcodes/wechat.png" width="200" alt="微信"> |

## 贊助者

感謝專案的贊助者！你的支持幫助我持續開發與維護。

[查看贊助者名單](DONORS.md)
