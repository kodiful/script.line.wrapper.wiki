## Kodiアドオン：LINEアプリラッパー

外部プログラムとして設定したChromeDriverを介して、LINEアプリ（Chromeアプリ）を操作し、LINEメッセージを送受信するアドオンです。

LINEと連携するアドオンとして[LINE Notifyハンドラ](http://kodiful.com/line/)を提供していますが、LINEアプリラッパーはメッセージ送信に加えてメッセージ受信をサポートします。
一方、LINE NotifyハンドラはGoogle Chrome、ChromeDriverを使用しないために動きが軽快です。
もっぱら送信を目的とする場合は、LINE Notifyハンドラをご利用ください。

### 外部プログラムのインストール

事前に[Google Chrome](https://www.google.com/chrome/)、[ChromeDriver](http://chromedriver.chromium.org/downloads)をインストールしてください。
インストール後、[アドオン設定](2.アドオン設定#chromedriverのパス)でChromeDriverのパスを設定してください。

### LINEアプリのインストール

Google Chromeで、Chromeウェブストアから、[LINEアプリ](https://chrome.google.com/webstore/detail/line/ophjlpahpchlmihnnnihgmmeilfjmjjc)をGoogle Chromeへ追加してください。

### LINEアプリのパッケージ化

[こちら](3.LINEアプリのパッケージ化)にしたがって、LINEアプリをパッケージ化して、crxファイルのパスを、[アドオン設定](2.アドオン設定#crxファイルのパス)のcrxファイルのパスとして設定してください。

### Kodi起動時のLINEログイン

Kodi起動時に、Kodi画面にLINEアプリの本人確認のための認証番号が通知されます。

![認証番号通知](img/login_notify.png)

モバイルLINEアプリを起動して表示される本人確認画面で、通知された認証番号を入力してください。

![認証番号入力](img/login_app.png)