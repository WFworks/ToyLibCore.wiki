# 📘 ToyLibCore Subtree 運用ガイド

## 🚀 初回セットアップ（subtree 作成）

> ※最初に一度だけ実行。ToyLibCore を ToyGame に取り込む。

```bash
# ToyGame プロジェクトのルートで実行
git remote add toylibcore https://github.com/WFworks/ToyLibCore.git
git fetch toylibcore

git subtree add --prefix=ToyLibCore toylibcore main --squash
```

---

## 🔄 ToyLibCore の更新を取り込む（subtree pull）

> ※GitHub上の ToyLibCore に更新があったとき、ToyGame側へ反映する。

```bash
git fetch toylibcore
git subtree pull --prefix=ToyLibCore toylibcore main --squash
```

---

## 📤 ToyLibCore の変更を本家へ反映する（subtree push）

> ※ToyGame内で ToyLibCore を編集し、その内容を本家リポジトリに反映するときに使用。

```bash
git subtree push --prefix=ToyLibCore toylibcore main
```

---

## 🔍 状態確認（必要に応じて）

```bash
git status
```

---

💡 **ポイント**

| 操作 | 使う人 | 目的 |
|------|--------|------|
| `subtree add` | 最初だけ | ToyLibCoreを取り込む |
| `subtree pull` | メンテナ | 本家ToyLibCoreの更新をToyGameに反映 |
| `subtree push` | メンテナ | ToyGameで編集したToyLibCoreを本家に反映 |

## .gitconfig に追加（必要に応じて）
```
[alias]

    stpull = subtree pull --prefix=ToyLibCore toylibcore main --squash

    stpush = subtree push --prefix=ToyLibCore toylibcore main
```
