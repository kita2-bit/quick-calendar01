# クイック予定 - Androidインストール対応PWAアプリ

音声入力と最小限の操作でGoogleカレンダーに予定をすばやく登録できるAndroid対応アプリです。
実体の `manifest.json`・`sw.js`（Service Worker）・高解像度PNGアイコン（マスク可能アイコン含む）を備えており、Android Chromeから **WebAPK（ネイティブ同等の独立アプリ）** としてインストールできます。

## 最短60秒でAndroidにインストールする手順

1. このZIPファイルを解凍します（`index.html`, `manifest.json`, `sw.js`, `icons/` が入ったフォルダができます）。
2. PCまたはスマホで **Netlify Drop**（`https://app.netlify.com/drop`）を開き、解凍したフォルダをドラッグ＆ドロップします（無料・ログイン不要でも一時公開可／アカウント作成で恒久URL化）。
   - ※ GitHub Pages や Cloudflare Pages でも同様に公開できます。
3. 発行された `https://〜` のURLを **AndroidのChrome** で開きます。
4. 画面上部の青いバナー **「インストール」**（またはChromeメニュー `⋮` → **「アプリをインストール」**）をタップします。
5. ホーム画面とアプリドロワーに「クイック予定」が追加され、アドレスバーなしのフルスクリーンアプリとして起動します。

## APKファイルとして配布・直接インストールしたい場合（任意）

Netlify Drop等で公開したURLを Microsoft **PWABuilder**（`https://www.pwabuilder.com/`）に入力し、**Package For Stores → Android → Generate Package** を選ぶと、そのままAndroidにインストールできる `.apk` / `.aab` パッケージを自動生成できます。

## 主なAndroid特化機能
- **音声入力＆日本語自然文解析**：マイクボタンから「明日の15時から1時間、歯医者」と話すだけで自動入力
- **アプリアイコン長押しショートカット**：ホーム画面アイコン長押しで「音声入力」「今日の予定」へ直行
- **共有メニュー連携（Web Share Target）**：LINEやメールの文章を「共有」→「クイック予定」に送るだけで自動解析
- **オフライン対応＆.ics出力**：オフライン時でも起動でき、`.ics`ファイルとしてカレンダーへ取り込み可能
