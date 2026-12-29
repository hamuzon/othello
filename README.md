# オセロ / Othello

ブラウザで遊べるオセロ（リバーシ）です。CPU との対戦と、同じ端末で遊ぶユーザー同士の対戦に対応しています。
A browser Othello (Reversi) game with a CPU opponent and local two-player mode.

## 公開 URL / URLs

- <https://hamuzon.github.io/othello/>
- <https://othello.hamusata.f5.si/>
- <https://othello.hamuzon-jp.f5.si/>

## 主な機能 / Features

- CPU 対戦 / ユーザー同士の対戦
- ユーザーの色（黒・白）と先手・後手の選択
- CPU の強さ（かんたん・ふつう・つよい）
- 置ける場所の表示（ON / OFF）
- CPU が置ける場所を光らせる表示
- おすすめの場所を光らせる表示（反復深化＋置換表を使った探索）
- 1 手戻す（アンドゥ）
- 棋譜の表示
- 対局設定とオプションの保存（`localStorage`）
- ライト / ダークテーマ、モバイルレイアウト、キーボード操作対応
- PWA（マニフェスト・オフラインキャッシュ）
- ホスト名に応じたフッターの切り替え（`hamuzon.github.io` / `*.hamusata.f5.si` / `*.hamuzon-jp.f5.si`）

## 使い方 / How to Play

1. 右側（スマートフォンでは下）の「対局設定」で対戦モードや色・先手後手・CPU の強さを選びます。
2. 「この設定で対局開始」を押すと新しい対局が始まります。
3. 光っているマスをクリック（タップ）すると石を置けます。

## ファイル構成 / Files

| ファイル | 説明 |
| --- | --- |
| `index.html` | ゲーム画面 |
| `style.css` | スタイル |
| `script.js` | ゲームロジック・CPU 探索・おすすめ手 |
| `manifest.webmanifest` | PWA マニフェスト |
| `offline-register.js` / `sw.js` | Service Worker の登録とオフラインキャッシュ |
| `404.html` | 404 ページ |
| `_headers` / `_redirects` | Cloudflare Pages 向けヘッダー・リダイレクト設定 |
| `functions/_middleware.js` | 末尾ドット付きホスト名の正規化 |
| `.github/workflows/static.yml` | GitHub Pages へのデプロイ |

## ライセンス / License

MIT License（`LICENSE` を参照）
