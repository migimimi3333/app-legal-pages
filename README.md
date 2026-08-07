# App用プライバシーポリシー公開ページ（GitHub Pages）

6アプリ分のプライバシーポリシーを、GitHub Pagesで無料公開するための静的ページ一式です。App Store Connect提出時に必要な「プライバシーポリシーURL」として、ここで発行されるURLをそのまま使えます。

## 公開手順（あなたご自身での操作が必要です）

### 1. GitHubアカウントを作成（すでにお持ちならスキップ）
https://github.com/signup

### 2. 新しいリポジトリを作成
- https://github.com/new を開く
- Repository name: `app-legal-pages`（他の名前でも構いません）
- Public を選択（Pagesの無料利用にはPublicが必要です）
- 「Create repository」をクリック

### 3. このフォルダの中身をリポジトリにアップロード
一番簡単なのは、GitHubのWeb画面から直接アップロードする方法です。

1. 作成したリポジトリのページで「uploading an existing file」をクリック
2. このフォルダ（`AppLegalPages`）の中身（`index.html` と6つのサブフォルダ）をまとめてドラッグ＆ドロップ
3. 「Commit changes」をクリック

（Gitに慣れている場合はコマンドでも可）
```bash
cd "このAppLegalPagesフォルダのパス"
git init
git add .
git commit -m "Add privacy policy pages"
git branch -M main
git remote add origin https://github.com/【あなたのユーザー名】/app-legal-pages.git
git push -u origin main
```

### 4. GitHub Pagesを有効化
1. リポジトリの「Settings」タブを開く
2. 左メニューの「Pages」を選択
3. 「Build and deployment」→「Source」で **Deploy from a branch** を選択
4. 「Branch」で **main** ／ **/ (root)** を選択して「Save」
5. 数分待つと、ページ上部に公開URLが表示されます（例: `https://【ユーザー名】.github.io/app-legal-pages/`）

### 5. 各アプリのプライバシーポリシーURL
公開後のURLは、以下の形式になります（`【ユーザー名】`はご自身のGitHubユーザー名に置き換えてください）。

| アプリ | URL |
|---|---|
| スキマ時間でエコ検定対策 | `https://【ユーザー名】.github.io/app-legal-pages/sukima-eco/` |
| スキマ時間で世界遺産検定対策 | `https://【ユーザー名】.github.io/app-legal-pages/sekaiisan/` |
| スキマ時間でITパスポート対策 | `https://【ユーザー名】.github.io/app-legal-pages/itpass/` |
| スキマ時間で登録販売者試験対策 | `https://【ユーザー名】.github.io/app-legal-pages/touroku/` |
| スキマ時間でメンタルヘルスケア対策 | `https://【ユーザー名】.github.io/app-legal-pages/mental/` |
| スキマ時間で色彩検定対策 | `https://【ユーザー名】.github.io/app-legal-pages/shikisai/` |

このURLを、以下2箇所に設定してください：
1. **App Store Connect**の「App情報」→「プライバシーポリシーURL」欄
2. 各アプリの `app/(tabs)/settings.tsx` 内、プライバシーポリシーへのリンク（現状プレースホルダーになっている場合は私に伝えていただければ実装します）

## 内容について
各ページの文面は、各アプリの `docs/PrivacyPolicy.md` と同一内容です。文面を変更したい場合は、このフォルダ内の該当する `index.html` を直接編集してから再度アップロードしてください。

連絡先メールアドレスは `info001-mail@proton.me` を掲載しています。
