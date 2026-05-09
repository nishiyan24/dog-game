# 犬の骨集めゲーム 実装プラン

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 犬（🐕）が骨（🦴）を集める60秒制限のブラウザゲームを `index.html` 1ファイルで完成させる

**Architecture:** HTML5 Canvas + 素のJavaScript。`requestAnimationFrame` のゲームループで `update()` → `draw()` を毎フレーム実行。ゲーム状態は `gameState` 変数（`'playing'` / `'gameover'`）で管理し、リスタート時は全インターバルをクリアして初期値に戻す。

**Tech Stack:** HTML5 Canvas API、vanilla JavaScript（依存ライブラリなし）

---

## ファイル構成

| ファイル | 役割 |
|---|---|
| `index.html` | HTML構造・CSS・ゲームロジック全体（1ファイル完結） |

---

## Task 1: index.html 骨格作成・定数定義

**Files:**
- Create: `index.html`

- [ ] **Step 1: 以下の内容で `index.html` を作成する**

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>犬の骨集めゲーム</title>
  <style>
    /* ページ全体：黒背景・キャンバス中央配置 */
    body {
      margin: 0;
      background: #000;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    canvas {
      display: block;
      border: 2px solid #444;
    }
  </style>
</head>
<body>
  <canvas id="gameCanvas" width="480" height="400"></canvas>
  <script>
    // ============================================================
    // 定数
    // ============================================================
    const CANVAS_WIDTH = 480;
    const CANVAS_HEIGHT = 400;
    const GROUND_Y = 340;      // 地面の上端Y座標
    const GRAVITY = 0.5;       // 重力加速度（毎フレーム加算）
    const PLAYER_SPEED = 5;    // 左右移動速度
    const JUMP_FORCE = -12;    // ジャンプ初速（負 = 上方向）
    const GAME_TIME = 60;      // 制限時間（秒）

    // ============================================================
    // Canvas 取得
    // ============================================================
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
  </script>
</body>
</html>
```

- [ ] **Step 2: ブラウザで確認する**

`index.html` をブラウザで開く。  
期待: 黒いページの中央に 480×400px の黒いキャンバスが表示される。

- [ ] **Step 3: コミットする**

```bash
git init
git add index.html
git commit -m "feat: index.html 骨格と定数を追加"
```

---

## Task 2: ゲーム変数・ゲームループ・背景と地面の描画

**Files:**
- Modify: `index.html`（`<script>` 内の定数定義の後に追加）

- [ ] **Step 1: 以下のコードブロックを `// Canvas 取得` ブロックの直後に追加する**

```javascript
    // ============================================================
    // ゲーム状態変数
    // ============================================================
    let gameState = 'playing'; // 'playing' または 'gameover'
    let score = 0;             // 取得した骨の数
    let timeLeft = GAME_TIME;  // 残り時間（秒）

    // ============================================================
    // プレイヤー
    // ============================================================
    let player = {
      x: CANVAS_WIDTH / 2 - 20, // 初期X座標（中央）
      y: GROUND_Y - 40,          // 初期Y座標（地面の上）
      width: 40,
      height: 40,
      vx: 0,                     // 水平速度
      vy: 0,                     // 垂直速度
      onGround: true             // 地面接触フラグ
    };

    // ============================================================
    // 骨・インターバル管理
    // ============================================================
    let bones = [];
    let boneSpawnInterval = null;
    let timerInterval = null;

    // ============================================================
    // 描画処理（毎フレーム）
    // ============================================================
    function draw() {
      // 背景（濃い青）
      ctx.fillStyle = '#1a1a2e';
      ctx.fillRect(0, 0, CANVAS_WIDTH, CANVAS_HEIGHT);

      // 地面（茶色の帯）
      ctx.fillStyle = '#8B4513';
      ctx.fillRect(0, GROUND_Y, CANVAS_WIDTH, CANVAS_HEIGHT - GROUND_Y);
    }

    // ============================================================
    // ゲームループ（毎フレーム update → draw）
    // ============================================================
    function gameLoop() {
      draw();
      requestAnimationFrame(gameLoop);
    }

    // ゲームループ開始
    gameLoop();
```

- [ ] **Step 2: ブラウザで確認する**

`index.html` をリロード。  
期待: 濃い青の背景と、下部に茶色の地面帯が表示される。

- [ ] **Step 3: コミットする**

```bash
git add index.html
git commit -m "feat: ゲーム変数・ゲームループ・背景地面描画を追加"
```

---

## Task 3: キー入力・プレイヤーの左右移動・プレイヤー描画

**Files:**
- Modify: `index.html`

- [ ] **Step 1: `// 骨・インターバル管理` ブロックの直後に以下を追加する**

```javascript
    // ============================================================
    // キー入力管理
    // ============================================================
    const keys = {};
    document.addEventListener('keydown', (e) => {
      keys[e.code] = true;
      // スペースキーでジャンプ（後のタスクで有効化）
    });
    document.addEventListener('keyup', (e) => {
      keys[e.code] = false;
    });

    // ============================================================
    // 更新処理（毎フレーム）
    // ============================================================
    function update() {
      if (gameState !== 'playing') return;

      // 左右移動
      player.vx = 0;
      if (keys['ArrowLeft'])  player.vx = -PLAYER_SPEED;
      if (keys['ArrowRight']) player.vx =  PLAYER_SPEED;
      player.x += player.vx;

      // 壁の制限（画面外に出ない）
      if (player.x < 0) player.x = 0;
      if (player.x + player.width > CANVAS_WIDTH) player.x = CANVAS_WIDTH - player.width;
    }
```

- [ ] **Step 2: `draw()` 関数の地面描画の後に以下を追加する**

```javascript
      // プレイヤー（🐕）を描画
      ctx.font = '40px serif';
      ctx.fillText('🐕', player.x, player.y + player.height);
```

- [ ] **Step 3: `gameLoop()` 内の `draw()` 呼び出しの前に `update()` を追加する**

```javascript
    function gameLoop() {
      update();   // ← 追加
      draw();
      requestAnimationFrame(gameLoop);
    }
```

- [ ] **Step 4: ブラウザで確認する**

リロード後、← → キーで犬が左右に動くことを確認。  
期待: 🐕 が地面の上に表示され、矢印キーで左右移動する。画面端で止まる。

- [ ] **Step 5: コミットする**

```bash
git add index.html
git commit -m "feat: キー入力・プレイヤー移動・🐕描画を追加"
```

---

## Task 4: 重力・ジャンプ・地面衝突

**Files:**
- Modify: `index.html`

- [ ] **Step 1: `update()` 内の壁制限コードの後に以下を追加する**

```javascript
      // 重力（毎フレーム下方向に加速）
      player.vy += GRAVITY;
      player.y  += player.vy;

      // 地面との衝突（めり込み防止）
      if (player.y + player.height >= GROUND_Y) {
        player.y       = GROUND_Y - player.height;
        player.vy      = 0;
        player.onGround = true;
      }
```

- [ ] **Step 2: `keydown` リスナー内のコメントをジャンプ処理に書き換える**

```javascript
    document.addEventListener('keydown', (e) => {
      keys[e.code] = true;
      // スペースキーでジャンプ（地面上のときのみ）
      if (e.code === 'Space' && player.onGround && gameState === 'playing') {
        player.vy       = JUMP_FORCE;
        player.onGround = false;
        e.preventDefault(); // スペースキーによるページスクロールを防止
      }
    });
```

- [ ] **Step 3: ブラウザで確認する**

リロード後:
- 🐕 が地面に立っていることを確認
- スペースキーでジャンプし、重力で地面に戻ることを確認
- 空中でスペースを押しても二段ジャンプしないことを確認

- [ ] **Step 4: コミットする**

```bash
git add index.html
git commit -m "feat: 重力・ジャンプ・地面衝突を追加"
```

---

## Task 5: 骨の生成・落下・描画

**Files:**
- Modify: `index.html`

- [ ] **Step 1: `update()` 関数の前に以下の関数を追加する**

```javascript
    // ============================================================
    // 骨を1つ生成してbonesに追加
    // ============================================================
    function spawnBone() {
      if (gameState !== 'playing') return;
      bones.push({
        x:      Math.random() * (CANVAS_WIDTH - 30), // ランダムなX座標
        y:      -30,                                  // 画面上部から出現
        width:  30,
        height: 30,
        speed:  3                                     // 初期落下速度（Task7で動的化）
      });
    }

    // ============================================================
    // 骨の生成インターバルを（再）開始
    // ============================================================
    function startBoneSpawn() {
      if (boneSpawnInterval) clearInterval(boneSpawnInterval);
      boneSpawnInterval = setInterval(spawnBone, 1500); // 初期間隔1500ms（Task7で動的化）
    }
```

- [ ] **Step 2: `update()` 内の地面衝突処理の後に以下を追加する**

```javascript
      // 骨の更新（落下・地面到達で削除）
      bones = bones.filter((bone) => {
        bone.y += bone.speed;
        if (bone.y > GROUND_Y) return false; // 地面到達 → 削除
        return true;
      });
```

- [ ] **Step 3: `draw()` 内のプレイヤー描画の前に以下を追加する**

```javascript
      // 骨（🦴）を描画
      ctx.font = '30px serif';
      bones.forEach((bone) => {
        ctx.fillText('🦴', bone.x, bone.y + bone.height);
      });
```

- [ ] **Step 4: `gameLoop()` 呼び出しの前に `startBoneSpawn()` を追加する**

```javascript
    startBoneSpawn(); // 骨の生成を開始
    gameLoop();
```

- [ ] **Step 5: ブラウザで確認する**

リロード後:  
期待: 🦴 が画面上部のランダムな位置から1.5秒ごとに出現し、地面まで落ちて消える。

- [ ] **Step 6: コミットする**

```bash
git add index.html
git commit -m "feat: 骨の生成・落下・描画を追加"
```

---

## Task 6: 衝突判定・スコアカウント・スコアUI

**Files:**
- Modify: `index.html`

- [ ] **Step 1: `spawnBone()` の前に衝突判定関数を追加する**

```javascript
    // ============================================================
    // 矩形衝突判定（aとbが重なっていればtrueを返す）
    // ============================================================
    function checkCollision(a, b) {
      return a.x < b.x + b.width  &&
             a.x + a.width  > b.x &&
             a.y < b.y + b.height &&
             a.y + a.height > b.y;
    }
```

- [ ] **Step 2: `update()` 内の骨フィルター処理を以下に書き換える**

```javascript
      // 骨の更新（落下・衝突判定・地面到達で削除）
      bones = bones.filter((bone) => {
        bone.y += bone.speed;

        // プレイヤーと衝突 → 骨を取得
        if (checkCollision(player, bone)) {
          score++;
          startBoneSpawn(); // 生成間隔を再設定（Task7で難易度連動）
          return false;
        }

        // 地面到達 → 削除
        if (bone.y > GROUND_Y) return false;

        return true;
      });
```

- [ ] **Step 3: `draw()` 内のプレイヤー描画の後に以下を追加する**

```javascript
      // スコア表示（左上）
      ctx.fillStyle  = '#fff';
      ctx.font       = 'bold 18px sans-serif';
      ctx.textAlign  = 'left';
      ctx.fillText(`スコア: ${score}`, 10, 30);

      // textAlign をリセット
      ctx.textAlign = 'left';
```

- [ ] **Step 4: ブラウザで確認する**

リロード後、骨の上に乗るとスコアが増えることを確認。  
期待: 🐕 が 🦴 と重なるとスコアが加算され、左上に「スコア: N」と表示される。

- [ ] **Step 5: コミットする**

```bash
git add index.html
git commit -m "feat: 衝突判定・スコアカウント・スコアUI を追加"
```

---

## Task 7: タイマー・残り時間UI・難易度スケーリング

**Files:**
- Modify: `index.html`

- [ ] **Step 1: `spawnBone()` の前に難易度計算関数を追加する**

```javascript
    // ============================================================
    // スコアに応じた落下速度を返す
    // ============================================================
    function getBoneSpeed() {
      if (score < 5)  return 3;
      if (score < 10) return 3.5;
      if (score < 15) return 4;
      return Math.min(4.5 + Math.floor((score - 15) / 5) * 0.5, 8);
    }

    // ============================================================
    // スコアに応じた生成間隔（ms）を返す
    // ============================================================
    function getSpawnInterval() {
      if (score < 5)  return 1500;
      if (score < 10) return 1300;
      if (score < 15) return 1100;
      return 900;
    }
```

- [ ] **Step 2: `spawnBone()` 内の `speed: 3` を `getBoneSpeed()` に書き換える**

```javascript
    function spawnBone() {
      if (gameState !== 'playing') return;
      bones.push({
        x:      Math.random() * (CANVAS_WIDTH - 30),
        y:      -30,
        width:  30,
        height: 30,
        speed:  getBoneSpeed() // スコアに応じた速度
      });
    }
```

- [ ] **Step 3: `startBoneSpawn()` 内の固定値 `1500` を `getSpawnInterval()` に書き換える**

```javascript
    function startBoneSpawn() {
      if (boneSpawnInterval) clearInterval(boneSpawnInterval);
      boneSpawnInterval = setInterval(spawnBone, getSpawnInterval()); // スコア連動の間隔
    }
```

- [ ] **Step 4: `startBoneSpawn()` の前にタイマー関数を追加する**

```javascript
    // ============================================================
    // 1秒ごとにカウントダウン、0秒でゲームオーバー
    // ============================================================
    function startTimer() {
      timerInterval = setInterval(() => {
        timeLeft--;
        if (timeLeft <= 0) {
          timeLeft  = 0;
          gameState = 'gameover';
          clearInterval(boneSpawnInterval);
          clearInterval(timerInterval);
        }
      }, 1000);
    }
```

- [ ] **Step 5: `draw()` 内のスコア表示の後に残り時間UIを追加する**

```javascript
      // 残り時間（右上）
      ctx.textAlign = 'right';
      ctx.fillText(`残り: ${timeLeft}秒`, CANVAS_WIDTH - 10, 30);

      // textAlign をリセット
      ctx.textAlign = 'left';
```

（既存の `ctx.textAlign = 'left';` 行を削除して上記で置き換える）

- [ ] **Step 6: ゲーム開始部分に `startTimer()` を追加する**

```javascript
    startBoneSpawn();
    startTimer(); // ← 追加
    gameLoop();
```

- [ ] **Step 7: ブラウザで確認する**

リロード後:
- 右上に「残り: 60秒」が表示されカウントダウンされることを確認
- 骨を5〜10個集めると落下速度が上がることを確認
- 60秒後にゲームが止まることを確認（まだゲームオーバー画面はなし）

- [ ] **Step 8: コミットする**

```bash
git add index.html
git commit -m "feat: タイマー・残り時間UI・難易度スケーリングを追加"
```

---

## Task 8: ゲームオーバー画面・リスタートボタン・restart()

**Files:**
- Modify: `index.html`

- [ ] **Step 1: `startTimer()` の前に `restart()` 関数を追加する**

```javascript
    // ============================================================
    // ゲームをリセットして再開する
    // ============================================================
    function restart() {
      // 全インターバルを停止
      clearInterval(boneSpawnInterval);
      clearInterval(timerInterval);

      // 状態を初期値に戻す
      score     = 0;
      timeLeft  = GAME_TIME;
      bones     = [];
      gameState = 'playing';
      player.x        = CANVAS_WIDTH / 2 - 20;
      player.y        = GROUND_Y - 40;
      player.vx       = 0;
      player.vy       = 0;
      player.onGround = true;

      // インターバルを再開
      startBoneSpawn();
      startTimer();
    }
```

- [ ] **Step 2: `draw()` 内の最後（`ctx.textAlign = 'left'` の前）にゲームオーバー画面描画を追加する**

```javascript
      // ゲームオーバー画面
      if (gameState === 'gameover') {
        // 半透明オーバーレイ
        ctx.fillStyle = 'rgba(0, 0, 0, 0.6)';
        ctx.fillRect(0, 0, CANVAS_WIDTH, CANVAS_HEIGHT);

        // テキスト
        ctx.fillStyle = '#fff';
        ctx.textAlign = 'center';
        ctx.font      = 'bold 36px sans-serif';
        ctx.fillText('ゲームオーバー！', CANVAS_WIDTH / 2, 160);

        ctx.font = 'bold 24px sans-serif';
        ctx.fillText(`スコア: ${score}`, CANVAS_WIDTH / 2, 210);

        // 「もう一度」ボタン（矩形 + テキスト）
        ctx.fillStyle = '#4CAF50';
        ctx.fillRect(CANVAS_WIDTH / 2 - 80, 240, 160, 50);
        ctx.fillStyle = '#fff';
        ctx.font      = 'bold 20px sans-serif';
        ctx.fillText('もう一度', CANVAS_WIDTH / 2, 273);
      }
```

- [ ] **Step 3: `startBoneSpawn()` の前にクリックリスナーを追加する**

```javascript
    // ============================================================
    // 「もう一度」ボタンのクリック検出
    // ============================================================
    canvas.addEventListener('click', (e) => {
      if (gameState !== 'gameover') return;
      const rect   = canvas.getBoundingClientRect();
      const clickX = e.clientX - rect.left;
      const clickY = e.clientY - rect.top;
      // ボタン領域: x=160〜320, y=240〜290
      if (clickX >= CANVAS_WIDTH / 2 - 80 && clickX <= CANVAS_WIDTH / 2 + 80 &&
          clickY >= 240 && clickY <= 290) {
        restart();
      }
    });
```

- [ ] **Step 4: ブラウザで確認する（ゴールデンパステスト）**

リロード後、以下をすべて確認する:
1. 🐕 が地面上に立ち、矢印キーで移動・スペースでジャンプできる
2. 🦴 が上から落ちてくる
3. 骨に触れるとスコアが増える
4. 右上のタイマーが60秒からカウントダウンする
5. スコアが上がるにつれ骨が速く・多く降ってくる
6. 60秒後にゲームオーバー画面が表示され、最終スコアが出る
7. 「もう一度」ボタンをクリックするとゲームがリスタートする

- [ ] **Step 5: コミットする**

```bash
git add index.html
git commit -m "feat: ゲームオーバー画面・リスタートボタンを追加し完成"
```

---

## 完成後の確認チェックリスト

- [ ] CLAUDE.md のルール通りコメントが日本語か確認
- [ ] 変数名・関数名が英語か確認
- [ ] `gameState` が `'playing'` / `'gameover'` の2値のみで管理されているか確認
- [ ] `restart()` で全インターバルがクリアされているか確認
