# ループ再生プレイヤー（オフライン対応版）

端末内の複数の動画を、順番またはシャッフルでループ再生する Web アプリです。
ホーム画面に追加すると、2 回目以降はネットなし（機内モード）でも起動できます。

## ファイル構成

```
index.html                 本体（Claude 版と同じ中身 + PWA 用の数行）
manifest.json              ホーム画面アプリの設定（名前・アイコン・表示モード）
sw.js                      Service Worker（オフライン用キャッシュ）
icons/icon-180.png         iPad ホーム画面用
icons/icon-192.png         Android / PC 用
icons/icon-512.png
icons/icon-maskable-512.png
```

## GitHub Pages で公開する

1. GitHub で新しいリポジトリを作る（例: `loop-player`。Public）
2. このフォルダの中身をすべてリポジトリ直下にアップロード
   （Web の「Add file › Upload files」にフォルダごとドラッグで OK）
3. リポジトリの Settings › Pages › Build and deployment で
   Source: **Deploy from a branch** / Branch: **main** / **/(root)** を選んで Save
4. 1〜2 分後、`https://<ユーザー名>.github.io/loop-player/` で開けるようになる

## iPad でホーム画面に追加

1. ネットにつながった状態で、上の URL を **Safari** で開く
2. 共有ボタン › **ホーム画面に追加**
3. ホーム画面のアイコンから一度起動する（ここでオフライン用データが保存される）
4. 以降は機内モードでもアイコンから起動可能

ホーム画面から起動すると Safari のアドレスバーが出ないため、展示用に向いています。

## 更新するとき

`index.html` などを書き換えたら、`sw.js` 先頭の `VERSION` を `v2`, `v3` … と上げてからアップロード。
iPad 側はネットにつながった状態でアプリを開き直すと新しい版に切り替わります。

## PC で動作確認する

```bash
cd このフォルダ
python -m http.server 8000
# → http://localhost:8000/ を開く
```

（`file://` で直接開いても再生は動きますが、オフライン用のキャッシュは働きません）

## 注意

- 動画ファイル自体はアプリに保存されません。起動のたびに「動画を追加」から選び直します。
- 長時間流すときは iPad の「設定 › 画面表示と明るさ › 自動ロック」を「なし」に。
- Safari が対応しない形式（MKV など）は自動でスキップされます。
