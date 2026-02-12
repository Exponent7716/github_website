# github_website

GitHubで管理してGitHub Pagesで公開できる、静的Webサイトのテンプレートです。

## 含まれるもの

- `index.html` : ページ本体
- `styles.css` : レイアウトとデザイン
- `script.js` : スクロール表示アニメーションと年表示
- `.github/workflows/deploy.yml` : `main` ブランチpush時の自動デプロイ

## ローカル確認

```bash
cd /Users/Ayane/Desktop/pragrams_after_20251226/github_website
python3 -m http.server 8000
```

ブラウザで `http://localhost:8000` を開いて確認します。

## GitHubへ公開する手順

```bash
cd /Users/Ayane/Desktop/pragrams_after_20251226/github_website
git init -b main
git add .
git commit -m "Initial website"
git remote add origin <YOUR_GITHUB_REPO_URL>
git push -u origin main
```

その後、GitHubリポジトリで `Settings > Pages` を開き、`Build and deployment` の `Source` を `GitHub Actions` に設定してください。
