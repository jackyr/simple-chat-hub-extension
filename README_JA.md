<p align="center">
  <img src="assets/logo.svg" width="72" height="72" alt="Simple Chat Hubのロゴ">
</p>

# Simple Chat Hub

**一度の質問で、複数のAIをクロスチェック。**

[公式サイト](https://chathub.aipilot.cc/?lang=ja) · [よくある質問](https://chathub.aipilot.cc/faq?lang=ja) · [フィードバック](https://chathub.aipilot.cc/feedback?lang=ja) · [変更履歴](https://chathub.aipilot.cc/changelog?lang=ja)

[English](README.md) · [简体中文](README_CN.md) · [繁體中文](README_TW.md) · [Español](README_ES.md) · [Русский](README_RU.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Português](README_PT_BR.md) · **[日本語](README_JA.md)** · [한국어](README_KO.md)

Simple Chat Hubは、ChatGPT、Gemini、Claude、DeepSeek、Doubao、KimiなどのAIプラットフォームのWeb版をひとつのウィンドウに並べます。共通入力欄に一度質問を書けば、各プラットフォームが同時に回答します。さらに「回答をまとめる」を使えば、1つのAIがすべての回答を読み、どこが一致し、どこが違い、結論は何かを示します。

各プラットフォームのWeb版とログイン済みのアカウントをそのまま利用。APIキーもSimple Chat Hubのアカウント登録も不要です。

![Simple Chat Hub：ChatGPT、Gemini、DeepSeekが同じ旅行の質問に並んで回答し、右側のまとめ列でChatGPTが回答をまとめている画面](screenshots/workspace-writing-ja.png)

実際の製品画面

## こんな使い方ができます

- **新しい概念を学ぶ。** 複数の説明や例を並べて読み、いちばんわかりやすいプラットフォームで質問を続けます。
- **資料を調べて整理する。** 同じ資料を複数のAIに渡し、「回答をまとめる」で共通点とまだ確認が必要な点を見つけます。
- **技術的な問題を調べる。** さまざまな調査方針を比べ、ひとつを掘り下げます。

## 主な機能

- **一度質問して、並べて比較。** 現在のスペース内の全プラットフォームに同じ質問を送信し、回答は各プラットフォームのページに並んで表示されます。ファイルは選択・貼り付け・ドラッグで添付できます。
- **回答をまとめる。** プラットフォームを1つ選び、すべての回答を結論、共通点、相違点、注意点にまとめます。匿名で比べることも、まとめの中で追問することもできます。
- **それぞれで会話を続ける。** 文脈はプラットフォームごとに独立しているので、どのプラットフォームでも個別に追問できます。
- **用途別のスペース。** 学習、調査、コーディングなど用途ごとにプラットフォームの組み合わせを保存し、ショートカットで切り替えられます。最大8列、1列に複数のタブを置け、列幅も調整できます。
- **プロンプトライブラリとプロンプト最適化。** 保存した指示をワンクリックで挿入し、考えをより明確に書き直せます。
- **長いスクリーンショット。** ひとつのプラットフォームの会話全体を、PCやスマートフォンで読みやすい縦長画像として保存できます。
- **保存した会話。** 各プラットフォームの現在の会話リンク、配置、最新のまとめを保存し、ワンクリックで開き直せます。
- **起動リンク。** AlfredやRaycastなどのランチャーから質問付きでHubを開き、自動送信するか入力だけするかを選べます。
- **その他。** 中国を含む世界の30以上のAIプラットフォームに標準対応し、独自のサイトも追加できます。ショートカットのカスタマイズ、ライト・ダークテーマ、10の表示言語に対応しています。

## デスクトップアプリ

拡張機能と同じ機能に加えて：

- **グローバルショートカット：** どのアプリからでも⌥⇧Space（Windows・LinuxではAlt+Shift+Space）で表示・非表示を切り替えられます。
- **専用ウィンドウ：** ブラウザーのタブは不要。ウィンドウを閉じてもメニューバーやトレイで待機します。
- **読み込みとログイン** デスクトップアプリは各サイトを直接開くため、通常は読み込みやログインがより安定します。

[デスクトップアプリをダウンロード（Windows / macOS / Linux）](https://chathub.aipilot.cc/?lang=ja#download)

## インストール

**デスクトップアプリ** · Windows / macOS / Linux

[アプリを入手](https://chathub.aipilot.cc/?lang=ja#download) · [GitHub Releases](https://github.com/jackyr/simple-chat-hub-extension/releases)

現在、macOS 版と Windows 版のインストーラーは開発者証明書で署名されておらず、macOS 版は Apple の公証も受けていません。初回のインストールや起動時に、開発元や発行元を確認できないというメッセージが表示されることがあります。インストーラーは公式ダウンロードページ、または本プロジェクトの GitHub Releases から入手してください。 macOS では DMG を開き、アプリを「アプリケーション」に移動してください。初回起動がブロックされた場合は、ダウンロード元が信頼できることを確認し、「システム設定 → プライバシーとセキュリティ」の「セキュリティ」までスクロールして「このまま開く」を選択します。表示に従って開くことを確認し、必要に応じて認証してください。

ブラウザーの公式拡張機能ストアからインストールしてください。

- [Chrome Web Store](https://chromewebstore.google.com/detail/dpfkgaedamhcmkkgeiajeggihmfjhhlj)
- [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/simple-chat-hub/plaobjkecadfmaglmhdaolohmckjgnom)
- [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/simple-chat-hub/)

オフラインでインストールする場合は、[リポジトリのファイル一覧](https://github.com/jackyr/simple-chat-hub-extension)からパッケージをダウンロードしてください。Chrome / Edge用は `.crx.zip`、Firefox用は `.xpi.zip` です。アーカイブを展開してからインストールします。手動インストールにはブラウザーやOSの制限があるため、公式ストアの利用をおすすめします。

## 使い始める

1. インストール後、ブラウザーのツールバーにあるSimple Chat Hubのアイコンをクリックします（ツールバーに固定しておくと便利です）。
2. 各列で使いたいプラットフォームにログインします。列内でログインできない場合は、タブのヒントアイコンをクリックし、新しいタブでログインしてから戻ってください。
3. 共通入力欄で質問し、回答を並べて読みます。結論がほしいときは、サイドバーで「回答をまとめる」を開きます。

拡張機能は無料です。アカウント、サブスクリプション、利用上限、ネットワーク要件は各プラットフォームが定めます。自動入力・送信は各Webページの構造に依存します。プラットフォームのデザイン変更により一時的に手動送信が必要になる場合がありますが、設定更新で継続的に対応します。添付ファイルを送信できるかどうかも各プラットフォームに依存します。まとめは選んだプラットフォームが作成するため、重要な結論はご自身で確認してください。

## Alfredなどの外部ツールからHubを開く

1. サイドバーの対象スペースにカーソルを合わせ、メニューから**起動リンクをコピー**を選びます。
2. コピーしたリンクをランチャーのURLを開くアクションに貼り付けます。リンクには、自分の環境のHubアドレスと選択したサービスが含まれています。
3. ランチャーで `{query}` を一度だけURLエンコードした質問に置き換え、拡張機能がインストールされているブラウザーとプロファイルの**新しいタブ**で開くように設定します。
4. コピーしたリンクには `send=1` が含まれ、サービスの準備ができると自動送信されます。`send=1` を削除すると、送信せずに共通入力欄へ入力するだけになります。

ブラウザー、プロファイル、インストール方法によって拡張機能のアドレスが異なるため、自分でコピーしたリンクを使ってください。詳しくは[公式サイトのよくある質問](https://chathub.aipilot.cc/faq?lang=ja#launch-link)をご覧ください。

## 対応サービス

ChatGPT、Gemini、Claude、DeepSeek、Copilot、Grok、Perplexity、Qwen、Kimi、Doubao、Yuanbao、Mistral、Meta、Z.aiなどを標準で用意しています。設定からカスタムサイトを追加することもできます。

拡張機能は現在、標準搭載のすべてのプラットフォームに対応しています。ブラウザーのプライバシー設定や各サイトのログイン方法の変更により、ページの読み込みやログインに問題が生じることがあります。

[対応サービスの一覧と既知の問題を見る](https://chathub.aipilot.cc/platforms?lang=ja)

## データとプライバシー

スペース、プロンプトライブラリ、保存済み会話のリンクなどの個人データは、すべてローカルに保存されます。質問と添付ファイルは、選択した AI プラットフォームに送信されます。

「回答をまとめる」は各プラットフォームの回答をローカルで読み取り、選んだまとめ役のプラットフォームに直接送ります。Simple Chat Hubのサーバーは経由しません。

製品の改善のため、Google Analytics を通じて、ボタンのクリックやキーボードショートカットなどの基本的な画面の利用統計とエラー統計を匿名で収集します。

プロンプトの最適化を使うと、入力したテキストが処理のため Simple Chat Hub のサーバーに送信されます。このテキストを収集・保存することはありません。

[要約するとき、回答はどこに送信されますか？](https://chathub.aipilot.cc/faq?lang=ja#summary) · [SCH はどのようなデータを収集しますか？](https://chathub.aipilot.cc/faq?lang=ja#privacy)

## フィードバック

不具合の報告や改善の提案は、[フィードバックページ](https://chathub.aipilot.cc/feedback?lang=ja)または[GitHub Issues](https://github.com/jackyr/simple-chat-hub-extension/issues)からお寄せください。不具合を報告する際は、サービス名、ブラウザー、拡張機能のバージョン、再現手順を記載してください。

## 寄付

開発とメンテナンスには時間と労力がかかります。拡張機能を気に入ったり、役に立ったと感じたりしたら、コーヒー一杯分のご支援をいただけるとうれしいです。

| [Buy Me A Coffee](https://buymeacoffee.com/jackyrao)                                                                          | [PayPal](https://paypal.me/jackyrao)                                                                             | WeChat                                                  |
| ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| <a href="https://buymeacoffee.com/jackyrao" target="_blank"><img src="qrcodes/bmc.png" width="200" alt="Buy Me A Coffee"></a> | <a href="https://paypal.me/jackyrao" target="_blank"><img src="qrcodes/paypal.png" width="200" alt="PayPal"></a> | <img src="qrcodes/wechat.png" width="200" alt="WeChat"> |

## 支援者の皆さま

プロジェクトを支えてくださる皆さま、ありがとうございます。ご支援が開発の継続につながっています。

[支援者一覧を見る](DONORS.md)
