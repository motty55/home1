# GitHub Pages 最小構成テンプレート

このフォルダをGitHubにpushするだけで、ビルドなしで **GitHub Pages** 公開ができます。

## 公開手順

1. GitHubで新規リポジトリを作成（例: `yourbrand-site`）
2. このフォルダの中身をリポジトリ直下に追加してコミット＆プッシュ
3. GitHubの **Settings → Pages** を開く  
   - **Source:** `Deploy from a branch`  
   - **Branch:** `main`（または`master`） / **Folder:** `/ (root)` を選択して保存
4. 数十秒後、`https://<your-username>.github.io/<repo-name>/` で公開されます 🎉

> ルート直下にある **.nojekyll** はJekyll処理を無効化して、`assets/` 等をそのまま配信するためのファイルです。

## カスタマイズ

- `index.html` の `YourBrand` やテキスト・連絡先を好きな内容に変更
- `assets/placeholder.png` を自分の画像に差し替え（同名でOK）
- テーマ切替（🌓）ボタンの文言/仕様は自由に改変可能
- 独自ドメインを使う場合は、`CNAME` ファイルに `example.com` のように1行で記載してpushしてください

## お問い合わせフォーム（任意）

外部サービスを使うと、サーバーなしでメール送信が動作します。例：

- [Formspree](https://formspree.io/) を使う場合：  
  フォームの `<form action="#">` を、FormspreeのエンドポイントURLに変更します。
- [Netlify Forms](https://docs.netlify.com/forms/setup/) を使う場合：  
  Netlifyでホスティングする必要があります。

## ライセンス

このテンプレートはあなたのプロジェクトで自由に利用・改変できます。