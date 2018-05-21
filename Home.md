## Kodiアドオン：LINEアプリラッパー

Chromeアプリ外部プログラムとして設定したChromeDriverを介してGoogle Chrome（ウェブブラウザ）をコントロールすることで、ウェブのコンテンツやサービスを利用するためのアドオンです。

### 外部プログラムのインストール

事前に[Google Chrome](https://www.google.com/chrome/)、[ChromeDriver](http://chromedriver.chromium.org/downloads)をインストールしてください。
インストール後、[アドオン設定](2.アドオン設定#chromedriverのパス)でChromeDriverのパスを設定してください。

### Chromeウェブアプリのインストールとパッケージ化

Google Chromeで、[Chromeウェブストア](https://chrome.google.com/webstore/detail/line/ophjlpahpchlmihnnnihgmmeilfjmjjc)から、LINEアプリをGoogle Chromeへ追加してください。

![インストール](img/install_app_1.png)

![インストール](img/install_app_2.png)

![インストール](img/install_app_3.png)

Google Chromeのメニューでウィンドウ→拡張機能を選択してください。

![インストール](img/install_app_4.png)

画面右上のスイッチでデベロッパーモードをオンにしてください。

![インストール](img/install_app_5.png)

画面上部の「拡張機能をパッケージ化」をクリックしてください。

![インストール](img/install_app_6.png)

「拡張機能のルートディレクトリ」を選択してください。
「閲覧」をクリックすると選択ダイアログが表示されます。
macOSの場合は

<pre>
/Users/（ユーザ名）/Library/Application Support/Google/Chrome/Default/Extensions/ophjlpahpchlmihnnnihgmmeilfjmjjc
</pre>

を選択してください。

![インストール](img/install_app_7.png)

「拡張機能をパッケージ化」をクリックしてください。

![インストール](img/install_app_8.png)



次に、Google Chromeのメニューでウィンドウ→拡張機能を選択し、がインストールされているフォルダを特定する
OSXの場合
~/Library/Application\ Support/Google/Chrome/Default/Extensions
Chromeのアドレスバーに下記を入力して拡張機能画面を表示

chrome://extensions/
画面右上の デベロッパーモード チェックをONにすると各拡張機能のIDが表示されるので、FireMobileSimulatorのID（mkihbloiacgiofaejgagokalpeflnmbe）を覚えておく
拡張機能のパッケージ化... ボタンを押下
拡張機能のルート ディレクトリで、FireMobileSimulatorがインストールされたディレクトリを選択し 拡張機能のパッケージ化 ボタンを押下
拡張機能のルート ディレクトリ: /Users/<ユーザ名>/Library/Application Support/Google/Chrome/Default/Extensions/mkihbloiacgiofaejgagokalpeflnmbe/<バージョン名>
秘密鍵ファイル（省略可能）: 空欄
しばらくすると *.crx が作成される

パッケージ化後、[アドオン設定](2.アドオン設定#crxファイルのパス)でcrxファイルのパスを設定してください。

### Kodi起動時のLINEログイン

Kodi起動時に、Kodi画面にLINEアプリの本人確認のための認証番号が通知されます。

![認証番号通知](img/login_notify.png)

LINEアプリを起動して、表示される本人確認画面で、通知された認証番号を入力してください。

![認証番号入力](img/login_app.png)