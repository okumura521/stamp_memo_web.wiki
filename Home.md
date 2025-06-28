
---

# 🛠 GitHubを使った共同開発手順書（汎用版）

## 📁 1. リポジトリをクローンする

GitHub上のリポジトリからローカルにコピーします。

```bash
git clone https://github.com/your-team/your-repo.git
cd your-repo
```

📸 **スクリーンショット例**：  
GitHubのリポジトリページで「Code」→「HTTPS」URLをコピーする画面。

---

## 📄 2. READMEに従って、必要な依存関係をインストール

プロジェクトの `README.md` に記載された手順に従い、必要なライブラリやツールをインストールします。

例（Pythonの場合）：

```bash
pip install -r requirements.txt
```

例（Node.jsの場合）：

```bash
npm install
```

📸 **スクリーンショット例**：  
READMEのセットアップ手順と、依存関係をインストールしているターミナル画面。

---

## ▶️ 3. ローカルで動作確認する

アプリケーションやスクリプトをローカルで起動し、正しく動作するか確認します。

例：

```bash
python main.py
# または
npm start
```

📸 **スクリーンショット例**：  
アプリが起動しているターミナル、またはブラウザで表示されている画面。

---

## 🌿 4. 開発用ブランチを作成する

```bash
git checkout -b feature/your-feature-name
```

📸 **スクリーンショット例**：  
`git branch` で現在のブランチが表示されている画面。

---

## ✏️ 5. コードを修正する

任意のエディタでコードを編集します。変更は小さく、意味のある単位で行いましょう。

📸 **スクリーンショット例**：  
VSCodeや他のエディタでコードを編集している画面。

---

## ✅ 6. 動作確認・静的解析（lint）を行う

修正後、再度アプリを起動して動作確認を行います。加えて、静的解析ツール（Linter）を使ってコードの品質をチェックします。

例（汎用的なlintコマンド）：

```bash
npm run lint
# または
flake8 .
# または
cargo clippy
```

📸 **スクリーンショット例**：  
Lint結果が表示されているターミナル画面。

---

## 💾 7. コミットしてプッシュする

```bash
git add .
git commit -m "Fix: 修正内容を簡潔に記述"
git push origin feature/your-feature-name
```

📸 **スクリーンショット例**：  
ターミナルでコミット＆プッシュしている様子。

---

## 🔁 8. Pull Request（PR）を作成する

GitHub上で「Compare & pull request」ボタンをクリックし、PRを作成します。レビュワーを指定し、変更内容を簡潔に説明します。

📸 **スクリーンショット例**：  
GitHubのPR作成画面。
![image](https://github.com/user-attachments/assets/d3e4dacc-f5c6-434e-8190-b387536063d5)

---

## 👀 9. 他のメンバーによるレビューと確認

レビュワーは以下を確認します：

- コードの可読性・保守性
- 動作確認（ローカルでブランチをチェックアウトして動かす）
- Lintやテストの結果

```bash
git fetch origin
git checkout feature/your-feature-name
```

📸 **スクリーンショット例**：  
PR画面でコメントやApproveをする様子。

---

## 🔀 10. マージ or 修正対応

### ✅ OKの場合

PRがApproveされたら、`main`ブランチにマージします。

```bash
git checkout main
git pull origin main
git merge feature/your-feature-name
git push origin main
```

📸 **スクリーンショット例**：  
GitHubで「Merge pull request」ボタンを押す画面。

---

### ❌ NGの場合

指摘された内容を修正し、再度プッシュします。

```bash
# 修正後
git add .
git commit -m "Fix: レビュー指摘対応"
git push origin feature/your-feature-name
```

📸 **スクリーンショット例**：  
PRに再度コミットが追加された様子。

---

## 📌 補足

- ブランチ名は `feature/`, `fix/`, `hotfix/` などで始めると管理しやすくなります。
- LintやテストはCI（GitHub Actionsなど）で自動化するのがおすすめです。
- PRテンプレートを用意するとレビューがスムーズになります。

---

