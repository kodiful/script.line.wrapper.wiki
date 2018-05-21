## Kodiアドオン：LINEアプリラッパー

外部プログラムとして設定したChromeDriverを介して、LINEアプリ（Chromeウェブアプリ）を操作することで、LINEメッセージを送受信するアドオンです。

LINEと連携するアドオンとして[LINE Notifyハンドラ](http://kodiful.com/line/)を提供していますが、LINEアプリラッパーはメッセージ送信に加えてメッセージ受信をサポートします。
一方、LINE NotifyハンドラはGoogle Chrome、ChromeDriverを使用しないために動きが軽快です。
もっぱら通知を目的とする場合は、LINE Notifyハンドラをご利用ください。

### 外部プログラムのインストール

事前に[Google Chrome](https://www.google.com/chrome/)、[ChromeDriver](http://chromedriver.chromium.org/downloads)をインストールしてください。
インストール後、[アドオン設定](2.アドオン設定#chromedriverのパス)でChromeDriverのパスを設定してください。

### LINEアプリのインストールとパッケージ化

Google Chromeで、Chromeウェブストアから、[LINEアプリ](https://chrome.google.com/webstore/detail/line/ophjlpahpchlmihnnnihgmmeilfjmjjc)をGoogle Chromeへ追加してください。

![インストール](img/install_app_1.png)

![インストール](img/install_app_2.png)

![インストール](img/install_app_3.png)

Google Chromeのメニューからウィンドウ→拡張機能を選択してください。

![インストール](img/install_app_4.png)

画面右上のスイッチでデベロッパーモードをオンにしてください。

![インストール](img/install_app_5.png)

画面上部の「拡張機能をパッケージ化」をクリックしてください。

![インストール](img/install_app_6.png)

「閲覧」をクリックして表示されるダイアログで「拡張機能のルートディレクトリ」を選択してください。
macOSの場合は

<pre>
/Users/（ユーザ名）/Library/Application Support/Google/Chrome/Default/Extensions/ophjlpahpchlmihnnnihgmmeilfjmjjc
</pre>

を選択します。
選択した後「拡張機能をパッケージ化」をクリックしてください。

![インストール](img/install_app_7.png)

パッケージ化が完了すると、ダイアログが表示されます。

![インストール](img/install_app_8.png)

ダイアログに表示されている拡張機能（crxファイル）のパスを、[アドオン設定](2.アドオン設定#crxファイルのパス)のcrxファイルのパスとして設定してください。

### Kodi起動時のLINEログイン

Kodi起動時に、Kodi画面にLINEアプリの本人確認のための認証番号が通知されます。

![認証番号通知](img/login_notify.png)

モバイルLINEアプリを起動して表示される本人確認画面で、通知された認証番号を入力してください。

![認証番号入力](img/login_app.png)