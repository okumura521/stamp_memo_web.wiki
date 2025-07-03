
---

# 🛠 GitHubを使った共同開発手順書

## 📁 1. リポジトリをクローンする

GitHub上のリポジトリからローカルにコピーします。

```bash
git clone https://github.com/okumura521/stamp_memo_web.git
cd stamp_memo
```
---

## 📄 2. 必要な依存関係をインストール

依存パッケージをインストール

```bash
npm install
```

---

## ▶️ 3. ローカルで動作確認する

アプリケーションやスクリプトをローカルで起動し、正しく動作するか確認します。

例：

```bash
npm run dev
```
📸
![image](https://github.com/user-attachments/assets/881fdb97-37d0-47c9-8e68-923c8607364f)
---

## 🌿 4. 開発用ブランチを作成する

```bash
git checkout -b feature/your-feature-name
```

---

## ✏️ 5. コードを修正する

任意のエディタでコードを編集します。変更は小さく、意味のある単位で行いましょう。

---

## ✅ 6. 動作確認を行う

```bash
npm run dev
```

---

## 💾 7. コミットしてプッシュする

```bash
git add .
git commit -m "Fix: 修正内容を簡潔に記述"
git push origin feature/your-feature-name
```

---

## 🔁 8. Pull Request（PR）を作成する

GitHub上で「Compare & pull request」ボタンをクリックし、PRを作成します。レビュワーを指定し、変更内容を簡潔に説明します。

![image](https://github.com/user-attachments/assets/ff201231-b1a6-4504-a616-afe44d1b18fd)

---

## 👀 9. 他のメンバーによるレビューと確認

レビュワーは以下を確認します：

- コードの可読性・保守性
- 動作確認（ローカルでブランチをチェックアウトして動かす）

```bash
git fetch origin
git checkout feature/your-feature-name
```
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

![image](https://github.com/user-attachments/assets/38d9df8c-8da1-4b0e-b694-b14b4ede4e74)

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

## 👀 11. サーバー反映

【コマンド】npm run build     # 本番用の dist フォルダを生成

【コマンド】firebase deploy   # Firebase にアップロードして公開！


---

