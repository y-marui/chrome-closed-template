---
description: docs/ を保守するためのプロンプト集
---

> このファイルは正本（日本語版）です。

# Maintenance

`docs/` ファイルのメンテナンス用プロンプト集（ローカル LLM・AI ツール向け）。

---

## Update architecture.md

```
docs/architecture.md を最新の状態に更新してください。

手順：
1. プロジェクトのディレクトリ構造を確認する（src/ 配下のファイル一覧）
2. manifest.json を読んでエントリーポイントを確認する
3. src/shared/ 配下の主要モジュールの役割と依存関係を確認する
4. 既存の docs/architecture.md を読む
5. 以下のフォーマットで docs/architecture.md を上書き保存する：

---
> このファイルは正本（日本語版）です。

# Architecture

## Overview
（プロジェクト全体像を3行以内で記述）

## Entry Points
- `パス/ファイル` — 説明

## Directory Structure
| ディレクトリ | 役割 |
|---|---|
| `src/...` | ... |

## Key Dependencies
| モジュール | 用途 |
|---|---|
| `src/...` | ... |
---

```
