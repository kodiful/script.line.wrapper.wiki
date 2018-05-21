## Kodiアドオン：LINEアプリラッパー

外部プログラムとして設定したChromeDriverを介してGoogle Chrome（ウェブブラウザ）をコントロールすることで、ウェブのコンテンツやサービスを利用するためのアドオンです。
他のKodiアドオンとの接続については[API仕様](API仕様)をご覧ください。

### 外部プログラムのインストール

事前に[Google Chrome](https://www.google.com/chrome/)、[ChromeDriver](http://chromedriver.chromium.org/downloads)をインストールしてください。
インストール後、[アドオン設定](5.アドオン設定#chromedriverのパス)でChromeDriverのパスを設定してください。

ウェブページから抽出したテキストを音声合成してWAVファイルとして出力する場合は、[音声合成ハンドラ](http://kodiful.com/tts/)をインストールしてください。

### Kodi起動時のLINEログイン

Kodi起動時に、Kodi画面にLINEへのログインを促す通知が表示されます。

![ログイン通知](img/login_notify.png)

LINEアプリを起動して、表示されるログイン画面で、通知されたパスコードを入力してください。

![パスコード入力](img/login_app.png)
