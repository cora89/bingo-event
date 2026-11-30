# BINGO Web版（同一Wi-Fi不要）

## 構成
- `host.html`: 司会PC / プロジェクター用。1〜75を重複なしで抽選し、履歴を端末内保存。
- `card.html`: 参加者スマホ用。ランダムカード、タップ、REACH/BINGO判定、端末内保存。
- `index.html`: 入口。

PCとスマホは通信しません。公開Webサイトへそれぞれアクセスするだけなので、スマホは4G/5G、ゲストWi-Fi等でも利用できます。

## 最短の公開方法: GitHub Pages
1. GitHubで新しいリポジトリ（例 `bingo-event`）を作成。
2. このフォルダの `index.html`, `host.html`, `card.html` をリポジトリ直下へアップロード。
3. Repository の Settings > Pages で `Deploy from a branch`、Branch=`main`、Folder=`/(root)` を選択して Save。
4. Pages が表示する公開URLを開く。
5. 参加者用URLは、公開URL末尾を `card.html` にしたもの。これを任意のQRコード生成手段でQR化。
6. PCでは `host.html` を開き、F11で全画面にしてプロジェクターへ表示。

## 重要
- 静的HTMLだけなので、サーバー側で参加者情報を収集しません。
- 司会の抽選結果はスマホへ自動同期しません。参加者がスクリーンを見て該当番号をタップします。
- GitHub Pagesが会社ルール上使えない場合は、社内承認済みの静的Webホスティングへ同じ3ファイルを配置できます。
- 本番前に会場PC 1台 + iPhone/Android各1台で通しテストしてください。


## QRコード
`host.html` を公開URLから開くと、参加者用 `card.html` のURLをQRコードとして自動表示します。司会PCをプロジェクターに投影すれば、そのまま参加できます。QR生成ライブラリはCDNから読み込みます。
