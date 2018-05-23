## Kodiアドオン：LINEアプリラッパー

外部プログラムとして設定したChromeDriverを介してLINEアプリ（Chromeアプリ）を操作し、LINEメッセージを送受信するアドオンです。
Chromeアプリはバックグラウンドで動作させることができないため、LINEログイン時に、Kodi画面とは別にGoogle Chromeのウィンドウが開き、その上でLINEアプリが動作します。

LINEと連携するアドオンとして[LINE Notifyハンドラ](http://kodiful.com/line/)を提供していますが、LINEアプリラッパーはメッセージ送信に加えてメッセージ受信をサポートします。
一方、LINE Notifyハンドラは外部プログラムを使用しないために動きが軽快です。
もっぱら送信を目的とする場合は、LINE Notifyハンドラをご利用ください。

### 外部プログラムのインストール

事前に[Google Chrome](https://www.google.com/chrome/)、[ChromeDriver](http://chromedriver.chromium.org/downloads)をインストールしてください。
インストール後、[アドオン設定](2.アドオン設定#chromedriverのパス)でChromeDriverのパスを設定してください。

さらに、Google Chromeで、Chromeウェブストアから[LINEアプリ](https://chrome.google.com/webstore/detail/line/ophjlpahpchlmihnnnihgmmeilfjmjjc)をGoogle Chromeへ追加してください。
LINEアプリを追加した後、[こちら](3.LINEアプリのパッケージ化)にしたがってLINEアプリをパッケージ化し、[アドオン設定](2.アドオン設定#crxファイルのパス)でcrxファイルのパスを設定してください。

### 初期設定

[アドオン設定](2.アドオン設定#LINE設定)で、LINEアプリへログインするためのメールアドレスとパスワードを設定してください。

### LINEログイン

初期設定後にアドオンを初めて起動した際に、Kodi画面にLINEアプリの本人確認のための認証番号が通知されます。

![認証番号通知](img/login_notify.png)

通知後１分以内にモバイルLINEアプリを起動し、本人確認画面で通知された認証番号を入力してください。

![認証番号入力](img/login_app.png)

以降は、Kodi起動時に上記と同様に認証番号が通知されますので、
その都度モバイルLINEアプリを起動し、本人確認画面で通知された認証番号を入力してください。

認証番号の通知から１分を過ぎてもログインが完了しない場合はログインエラーとなります。
その場合は[アドオン設定](2.アドオン設定#LINE設定)で「再ログインする」をクリックし、改めて上記の操作を行ってください。