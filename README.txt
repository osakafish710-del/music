NOCT Web App

ファイル一覧
- index.html : アプリ本体（HTML/CSS/JavaScriptを1ファイルに統合）
- manifest.webmanifest : ホーム画面追加用設定
- sw.js : オフライン用シェルキャッシュ
- icon.svg : アプリアイコン

iPhoneで使うには
1. この一式をHTTPS対応の静的ホスティング先に配置します。
2. iPhoneのSafariで公開URLを開きます。
3. 共有ボタン → ホーム画面に追加。

注意
- 音源ファイルはブラウザ内IndexedDBに保存されます。SafariのWebサイトデータを消すと消える場合があります。
- ランキングはApple/iTunes RSSから取得し、タップすると配信ページを開きます。アプリ内再生ではありません。
- 歌詞自動検索は元のLRCLIB連携を引き継いでいます。
- PWAのインストールにはHTTPS配信が必要です。
