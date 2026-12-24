<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>極速閃避賽車</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      background: #141824;
      color: #f4f6fb;
      font-family: system-ui, -apple-system, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      overflow: hidden;
    }
    .hud {
      width: 360px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
      font-weight: 700;
      font-size: 16px;
    }
    .hud span b { color: #ffd166; }
    .game-wrap {
      position: relative;
      width: 360px;
      height: 560px;
      border: 3px solid #2d3748;
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.5);
      background: #2b2d42;
      touch-action: manipulation;
    }
    canvas { display: block; width: 100%; height: 100%; }
    .overlay {
      position: absolute;
      inset: 0;
      background: rgba(15, 20, 32, 0.78);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 14px;
      text-align: center;
      padding: 20px;
    }
    .overlay h1 { font-size: 28px; color: #ffd166; }
    .overlay p { font-size: 14px; color: #cbd5e1; line-height: 1.5; }
    button {
      background: #ef476f;
      color: #fff;
      border: none;
      padding: 12px 28px;
      border-radius: 999px;
      font-size: 16px;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.1s, background 0.15s;
    }
    button:hover { background: #ff5c84; transform: scale(1.04); }
    button:active { transform: scale(0.96); }
    .hint {
      margin-top: 10px;
      font-size: 13px;
      color: #94a3b8;
    }
    .hidden { display: none; }
  </style>
</head>
<body>
  <div class="hud">
    <span>分數：<b id="score">0</b></span>
    <span>最高：<b id="best">0</b></span>
    <span>速度：<b id="speed">1.0x</b></span>
  </div>

  <div class="game-wrap" id="gameWrap">
    <canvas id="game" width="360" height="560"></canvas>
    <div class="overlay" id="overlay">
      <h1 id="title">極速閃避賽車</h1>
      <p id="desc">左右移動閃避前方來車<br>撐越久速度越快、分數越高！</p>
      <button id="startBtn">開始遊戲</button>
    </div>
  </div>

  <div class="hint">操作：← → / A D 鍵（手機可點畫面左／右側）</div>

  <script>
    const canvas = document.getElementById('game');
    const ctx = canvas.getContext('2d');
    const overlay = document.getElementById('overlay');
    const startBtn = document.getElementById('startBtn');
    const titleEl = document.getElementById('title');
    const descEl = document.getElementById('desc');
    const scoreEl = document.getElementById('score');
    const bestEl = document.getElementById('best');
    const speedEl = document.getElementById('speed');
    const gameWrap = document.getElementById('gameWrap');

    const W = canvas.width;
    const H = canvas.height;
    const ROAD_LEFT = 40;
    const ROAD_RIGHT = W - 40;
    const LANES = 3;
    const LANE_W = (ROAD_RIGHT - ROAD_LEFT) / LANES;

    let best = Number(localStorage.getItem('mini_race_best') || 0);
    bestEl.textContent = best;

    let running = false;
    let score = 0;
    let baseSpeed = 5;
    let roadOffset = 0;
    let enemies = [];
    let spawnTimer = 0;
    let rafId = null;

    const player = {
      lane: 1,
      x: 0,
      y: H - 110,
      w: 44,
      h: 76,
      targetX: 0
    };

    const enemyColors = ['#4cc9f0', '#f77f00', '#a8dadc', '#80ed99', '#c77dff'];

    function laneCenter(lane) {
      return ROAD_LEFT + LANE_W * lane + LANE_W / 2;
    }

    function resetGame() {
      score = 0;
      baseSpeed = 5;
      roadOffset = 0;
      enemies = [];
      spawnTimer = 0;
      player.lane = 1;
      player.x = laneCenter(1) - player.w / 2;
      player.targetX = player.x;
      scoreEl.textContent = '0';
      speedEl.textContent = '1.0x';
    }

    function drawCar(x, y, w, h, bodyColor, isPlayer = false) {
      // 車影
      ctx.fillStyle = 'rgba(0,0,0,0.28)';
      ctx.beginPath();
      ctx.roundRect(x + 4, y + 6, w, h, 8);
      ctx.fill();

      // 車身
      ctx.fillStyle = bodyColor;
      ctx.beginPath();
      ctx.roundRect(x, y, w, h, 8);
      ctx.fill();

      // 輪胎
      ctx.fillStyle = '#111827';
      ctx.fillRect(x - 3, y + 10, 5, 16);
      ctx.fillRect(x + w - 2, y + 10, 5, 16);
      ctx.fillRect(x - 3, y + h - 26, 5, 16);
      ctx.fillRect(x + w - 2, y + h - 26, 5, 16);

      // 擋風玻璃
      ctx.fillStyle = '#1e293b';
      ctx.beginPath();
      ctx.roundRect(x + 7, isPlayer ? y + 14 : y + h - 28, w - 14, 15, 4);
      ctx.fill();

      // 車尾燈 / 頭燈
      ctx.fillStyle = isPlayer ? '#fff3b0' : '#ff4d6d';
      if (isPlayer) {
        ctx.fillRect(x + 6, y + 2, 10, 5);
        ctx.fillRect(x + w - 16, y + 2, 10, 5);
      } else {
        ctx.fillRect(x + 6, y + h - 6, 10, 4);
        ctx.fillRect(x + w - 16, y + h - 6, 10, 4);
      }
    }

    function drawRoad() {
      // 草地
      ctx.fillStyle = '#2a9d8f';
      ctx.fillRect(0, 0, ROAD_LEFT, H);
      ctx.fillRect(ROAD_RIGHT, 0, W - ROAD_RIGHT, H);

      // 路肩紅白條紋
      const stripeH = 36;
      for (let y = -stripeH + (roadOffset % (stripeH * 2)); y < H; y += stripeH) {
        const isRed = Math.floor((y - roadOffset) / stripeH) % 2 === 0;
        ctx.fillStyle = isRed ? '#e63946' : '#f1faee';
        ctx.fillRect(ROAD_LEFT - 6, y, 6, stripeH);
        ctx.fillRect(ROAD_RIGHT, y, 6, stripeH);
      }

      // 柏油路
      ctx.fillStyle = '#33384a';
      ctx.fillRect(ROAD_LEFT, 0, ROAD_RIGHT - ROAD_LEFT, H);

      // 車道虛線
      ctx.fillStyle = '#e2e8f0';
      const dashH = 34;
      const gap = 36;
      for (let i = 1; i < LANES; i++) {
        const lx = ROAD_LEFT + LANE_W * i - 3;
        for (let y = -dashH + (roadOffset % (dashH + gap)); y < H; y += dashH + gap) {
          ctx.fillRect(lx, y, 6, dashH);
        }
      }
    }

    function spawnEnemy() {
      const lane = Math.floor(Math.random() * LANES);
      const color = enemyColors[Math.floor(Math.random() * enemyColors.length)];
      // 避免同時間塞滿同一排
      const tooClose = enemies.some(e => e.lane === lane && e.y < 140);
      if (tooClose) return;

      enemies.push({
        lane,
        x: laneCenter(lane) - 22,
        y: -90,
        w: 44,
        h: 74,
        color,
        speedOffset: Math.random() * 1.4
      });
    }

    function isHit(a, b) {
      const pad = 5; // 稍微寬容一點的判定框
      return (
        a.x + pad < b.x + b.w - pad &&
        a.x + a.w - pad > b.x + pad &&
        a.y + pad < b.y + b.h - pad &&
        a.y + a.h - pad > b.y + pad
      );
    }

    function gameOver() {
      running = false;
      cancelAnimationFrame(rafId);
      if (score > best) {
        best = score;
        localStorage.setItem('mini_race_best', best);
        bestEl.textContent = best;
      }
      titleEl.textContent = '撞車啦！';
      descEl.innerHTML = `本次分數：<b>${score}</b> 分<br>最高紀錄：<b>${best}</b> 分`;
      startBtn.textContent = '再來一局';
      overlay.classList.remove('hidden');
    }

    function update() {
      if (!running) return;

      const currentSpeed = baseSpeed + Math.min(score / 180, 9);
      roadOffset += currentSpeed * 1.5;

      // 玩家平滑換道
      player.targetX = laneCenter(player.lane) - player.w / 2;
      player.x += (player.targetX - player.x) * 0.24;

      // 生成敵車
      spawnTimer += 1;
      const interval = Math.max(26, 62 - Math.floor(score / 40));
      if (spawnTimer >= interval) {
        spawnTimer = 0;
        spawnEnemy();
      }

      // 更新敵車
      for (let i = enemies.length - 1; i >= 0; i--) {
        const e = enemies[i];
        e.y += currentSpeed * 0.85 + e.speedOffset;

        if (isHit(player, e)) {
          gameOver();
          return;
        }
        if (e.y > H + 100) {
          enemies.splice(i, 1);
          score += 10;
          scoreEl.textContent = score;
          speedEl.textContent = (currentSpeed / baseSpeed).toFixed(1) + 'x';
        }
      }

      drawRoad();
      enemies.forEach(e => drawCar(e.x, e.y, e.w, e.h, e.color, false));
      drawCar(player.x, player.y, player.w, player.h, '#ef476f', true);

      rafId = requestAnimationFrame(update);
    }

    function moveLeft() {
      if (running && player.lane > 0) player.lane--;
    }
    function moveRight() {
      if (running && player.lane < LANES - 1) player.lane++;
    }

    function startGame() {
      resetGame();
      overlay.classList.add('hidden');
      running = true;
      update();
    }

    startBtn.addEventListener('click', startGame);

    window.addEventListener('keydown', (e) => {
      if (e.key === 'ArrowLeft' || e.key.toLowerCase() === 'a') moveLeft();
      if (e.key === 'ArrowRight' || e.key.toLowerCase() === 'd') moveRight();
      if (e.key === ' ' && !running) {
        e.preventDefault();
        startGame();
      }
    });

    gameWrap.addEventListener('pointerdown', (e) => {
      if (!running) return;
      const rect = gameWrap.getBoundingClientRect();
      if (e.clientX - rect.left < rect.width / 2) moveLeft();
      else moveRight();
    });

    // 初始背景畫面
    resetGame();
    drawRoad();
    drawCar(player.x, player.y, player.w, player.h, '#ef476f', true);
  </script>
</body>
</html>1234s2
