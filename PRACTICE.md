# Cursor で Git 練習ガイド

このフォルダは Git の練習専用です。本番プロジェクトを壊す心配なく、自由に試せます。

## 事前準備（済み）

- Git インストール済み: `git version 2.53.0`
- ユーザー設定済み: ShinsukeOtora / shinsuke.otora@sumitomocorp.com

---

## 練習1: リポジトリを初期化して最初のコミット

### ターミナルで

```powershell
cd c:\Users\644691\src\git-practice
git init
git status
git add .
git commit -m "Initial commit: 練習用ファイルを追加"
git log --oneline
```

### Cursor の UI で（おすすめ）

1. **このフォルダを開く**: `File` → `Open Folder` → `git-practice`
2. 左サイドバーの **Source Control（分岐マーク）** をクリック
3. 「Initialize Repository」を押す（まだ init していない場合）
4. 変更ファイルの横の **+** を押してステージング（`git add` と同じ）
5. 上のメッセージ欄に `Initial commit` と入力
6. **Commit** ボタンを押す

---

## 練習2: ファイルを編集してコミット

1. `notes.md` に1行追記して保存
2. Source Control に変更が表示されることを確認
3. 差分（Diff）をクリックして、何が変わったか見る
4. ステージング → コミット（メッセージ例: `notes.md にメモを追加`）

### ターミナル版

```powershell
# 編集後
git diff              # 変更内容を確認
git add notes.md
git commit -m "notes.md にメモを追加"
```

---

## 練習3: ブランチを作って作業

```powershell
git branch                    # 現在のブランチ一覧
git switch -c feature/memo    # 新ブランチを作成して切り替え
```

1. `feature/memo` ブランチで `notes.md` を編集
2. コミット（メッセージ例: `feature: メモ機能の追記`）
3. Source Control 左下のブランチ名をクリック → ブランチ切り替えも可能

```powershell
git switch main               # main に戻る
git log --oneline --graph --all   # ブランチの分岐を可視化
```

---

## 練習4: マージ

```powershell
git switch main
git merge feature/memo -m "Merge feature/memo into main"
```

Cursor UI: ブランチパネルから `main` に切り替え → `...` メニュー → `Merge Branch` → `feature/memo` を選択

---

## 練習5: コンフリクト（衝突）を体験

```powershell
git switch main
echo "main側の変更" >> notes.md
git add notes.md && git commit -m "main側の変更"

git switch -c feature/conflict
# notes.md の末尾を別の内容に書き換えて保存
git add notes.md && git commit -m "feature側の変更"

git switch main
git merge feature/conflict
# → CONFLICT が発生！
```

Cursor での解決:
1. Source Control に「Merge Conflict」と表示される
2. `notes.md` を開く → 競合箇所に `<<<<<<<` `=======` `>>>>>>>` が表示
3. **Accept Current / Accept Incoming / Accept Both** を選ぶか、手動で編集
4. 保存 → ステージング → コミット（`Merge conflict resolved`）

---

## 練習6: 変更を取り消す

```powershell
# まだステージしていない変更を破棄
git restore notes.md

# 直前のコミットを取り消す（履歴は残す）
git revert HEAD

# ステージを取り消す
git restore --staged notes.md
```

---

## 練習7: リモート（GitHub）に接続（任意）

GitHub で空のリポジトリを作成したあと:

```powershell
git remote add origin https://github.com/あなたのユーザー名/git-practice.git
git push -u origin main
```

Cursor UI: Source Control → `...` → `Remote` → `Add Remote`

---

## よく使う Cursor ショートカット

| 操作 | ショートカット |
|------|---------------|
| Source Control を開く | `Ctrl + Shift + G` |
| コマンドパレット | `Ctrl + Shift + P` → "Git" で検索 |
| 差分を見る | 変更ファイルをクリック |

---

## 練習のチェックリスト

- [ ] 練習1: 初期コミット
- [ ] 練習2: 編集してコミット
- [ ] 練習3: ブランチ作成・切り替え
- [ ] 練習4: マージ
- [ ] 練習5: コンフリクト解決
- [ ] 練習6: 変更の取り消し
- [ ] 練習7: リモート push（任意）

全部終わったら、このフォルダは削除しても大丈夫です。
