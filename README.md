# 佐々木誠 プロフィールページ

HTMLとCSSだけの静的サイトです。ビルドは不要で、`index.html` をブラウザで開くと確認できます。

- `index.html`: 文章とリンク
- `privacy.html`: プライバシーポリシー
- `style.css`: 見た目
- `sitemap.xml`: 検索エンジンに伝えるページ一覧
- `ogp.png`: SNSで共有したときの画像
- `favicon.svg`: タブのアイコン

## 公開する（GitHub Pages）

1. Settings → Pages を開く
2. Source で「Deploy from a branch」を選ぶ
3. Branch を `main`、フォルダを `/ (root)` にして保存する

数分後に https://gunsou-git.github.io/sasakimakoto/ で表示されます。

## 記事を追加する

`index.html` の「書いたもの」にある `<li>` を1行コピーし、URLとタイトルを書き換えます。

## プライバシーポリシーを見直すとき

アクセス解析、問い合わせフォーム、広告、埋め込みコンテンツなどを追加したら、`privacy.html` の内容も合わせて直してください。

## 内容を更新したとき

経歴や肩書を変えたら、`index.html` の先頭にある説明文と `application/ld+json` の内容も合わせて直してください。`sitemap.xml` の `lastmod` も更新日に変えます。
