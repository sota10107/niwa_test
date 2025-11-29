# 萬徳寺スクロールテリングWebページ - 静的サイト版

## 概要

このフォルダには、萬徳寺を紹介するスクロールテリング形式のWebページの静的サイト版が含まれています。

## フォルダ構成

```
Garden_Static/
├── index.html          # メインHTMLファイル
├── css/
│   └── style.css      # スタイルシート
├── js/
│   └── main.js        # JavaScriptファイル
└── README.md          # このファイル
```

**注意**: 画像と動画は親フォルダ（`../photo/`、`../movie/`）を参照しています。

## 使用方法

### ローカルでの表示

1. **ローカルサーバーを起動**

```bash
cd d:\Documents\Desktop\Garden\Garden_Static
npx -y http-server . -p 8081 -o
```

2. ブラウザで `http://localhost:8081` を開く

### 静的サイトホスティングサービスへのデプロイ

このサイトは以下のサービスで簡単にデプロイできます：

#### Netlify
1. [Netlify](https://www.netlify.com/)にログイン
2. 「Add new site」→「Deploy manually」
3. `Garden`フォルダ全体（`Garden_Static`と`photo`、`movie`を含む）をドラッグ&ドロップ
4. ベースディレクトリを`Garden_Static`に設定

#### Vercel
1. [Vercel](https://vercel.com/)にログイン
2. 「New Project」をクリック
3. GitHubリポジトリをインポート、または手動でアップロード
4. ルートディレクトリを`Garden_Static`に設定

#### GitHub Pages
1. GitHubリポジトリを作成
2. `Garden`フォルダの内容をプッシュ
3. Settings → Pages → Source を`Garden_Static`フォルダに設定

## 機能

- ✅ 動画背景のヒーローセクション
- ✅ スクロール連動フェードインアニメーション
- ✅ 写真スライドショー（自動再生・手動操作）
- ✅ レスポンシブデザイン
- ✅ Googleマップ埋め込み
- ✅ 黒ベース・白抜き文字デザイン

## ブラウザ対応

- Chrome（推奨）
- Firefox
- Safari
- Edge

## ライセンス

© 2024 中日新聞社. All rights reserved.
