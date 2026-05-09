# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

犬が落ちてくる骨を集める2Dブラウザゲームです。
`index.html` 1ファイルだけで完結します（HTML + CSS + JavaScript の一体構成）。

## 起動方法

ビルドツールや依存パッケージは不要です。ブラウザで直接開くだけで動作します。

```
# ファイルをブラウザで開く（ダブルクリックでもOK）
start index.html        # Windows
open index.html         # Mac
```

ローカルサーバーを使いたい場合：

```
npx serve .             # Node.js がある場合
python -m http.server   # Python がある場合
```

## アーキテクチャ

`index.html` 1ファイルの中に以下の3つが入っています。

| セクション | 役割 |
|---|---|
| `<style>` | 画面レイアウト・UI のスタイル |
| `<canvas>` | ゲームの描画領域 |
| `<script>` | ゲームロジック全体 |

### スクリプト内の主な構成要素

- **プレイヤーオブジェクト** — 位置・速度・ジャンプ状態を保持
- **骨オブジェクトの配列** — 落下中の骨を管理
- **ゲームループ** (`requestAnimationFrame`) — 更新・描画を毎フレーム実行
- **衝突判定** — プレイヤーと骨の重なりを矩形判定で検出
- **難易度管理** — スコアに応じて骨の落下速度を上げる

### 操作キー

| キー | 動作 |
|---|---|
| ← → 矢印 | 左右移動 |
| スペース | ジャンプ |

## コーディングルール

- **コメントはすべて日本語**で記述する
- 変数名・関数名は英語（例：`player`, `bones`, `checkCollision()`）
- Canvas の描画は `ctx`（2Dコンテキスト）を通して行う
- ゲームの状態は `gameState`（例：`'playing'` / `'gameover'`）で管理する
