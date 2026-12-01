<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Paper Loop</title>
  <style>
    body { margin: 0; background: #1e293b; color: #fff; font-family: sans-serif; display: flex; flex-direction: column; align-items: center; justify-content: center; height: 100vh; }
    canvas { background: #f8fafc; border: 4px solid #0f172a; border-radius: 6px; }
    #hud { margin-bottom: 8px; font-size: 16px; }
  </style>
</head>
<body>
  <div id="hud">Arrow keys or WASD to move • Enclose territory • Hit enemy trails • Don't hit your own trail</div>
  <canvas id="game" width="600" height="600"></canvas>
  <script>
    const canvas = document.getElementById("game");
    const ctx = canvas.getContext("2d");
    const SIZE = 20, COLS = canvas.width / SIZE, ROWS = canvas.height / SIZE;
    // 0 = empty, 1 = player base, 2 = player trail, 3 = bot base, 4 = bot trail
    let grid, player, bot, tick = 0, gameOver = false;

    function reset() {
      grid = Array.from({ length: ROWS }, () => Array(COLS).fill(0));
      player = { x: 6, y: 6, dx: 1, dy: 0, base: 1, trail: 2, color: "#2563eb", trailColor: "#93c5fd" };
      bot = { x: COLS - 7, y: ROWS - 7, dx: -1, dy: 0, base: 3, trail: 4, color: "#dc2626", trailColor: "#fca5a5" };
      for (let r = 5; r  Array(COLS).fill(false));
      const q = [];
      for (let r = 0; r = 0 && nr < ROWS && nc >= 0 && nc = COLS || ny < 0 || ny >= ROWS || grid[ny][nx] === ent.trail) {
        return "dead";
      }
      if (grid[ny][nx] === other.trail) {
        return "kill_other";
      }
      ent.x = nx; ent.y = ny;
      if (grid[ny][nx] === ent.base) {
        capture(ent);
      } else {
        grid[ny][nx] = ent.trail;
      }
      return "ok";
    }

    function steerBot() {
      const dirs = [[1,0],[-1,0],[0,1],[0,-1]].filter(([dx, dy]) => {
        const nx = bot.x + dx, ny = bot.y + dy;
        return !(dx === -bot.dx && dy === -bot.dy) && nx >= 0 && nx < COLS && ny >= 0 && ny < ROWS && grid[ny][nx] !== bot.trail;
      });
      if (!dirs.length) return;
      // Return home after 4 steps on trail, otherwise prefer non-base tiles
      const onTrail = grid[bot.y][bot.x] === bot.trail;
      if (onTrail && Math.random() < 0.35) {
        dirs.sort((a, b) => (Math.hypot(bot.x + a[0] - 23, bot.y + a[1] - 23) - Math.hypot(bot.x + b[0] - 23, bot.y + b[1] - 23)));
      } else if (Math.random() < 0.25) {
        const pick = dirs[Math.floor(Math.random() * dirs.length)];
        bot.dx = pick[0]; bot.dy = pick[1];
        return;
      }
      if (grid[bot.y + bot.dy]?.[bot.x + bot.dx] === bot.trail || bot.x + bot.dx < 0 || bot.x + bot.dx >= COLS || bot.y + bot.dy < 0 || bot.y + bot.dy >= ROWS) {
        const pick = dirs[0];
        bot.dx = pick[0]; bot.dy = pick[1];
      }
    }

    function update() {
      if (gameOver) return;
      tick++;
      if (tick % 7 === 0) {
        steerBot();
        const pRes = stepEntity(player, bot);
        if (pRes === "dead") { gameOver = true; alert("You hit a trail or wall! Press Space to restart."); return; }
        if (pRes === "kill_other") { bot.x = COLS - 7; bot.y = ROWS - 7; }

        const bRes = stepEntity(bot, player);
        if (bRes === "dead") { bot.x = COLS - 7; bot.y = ROWS - 7; }
        if (bRes === "kill_other") { gameOver = true; alert("Bot cut your trail! Press Space to restart."); return; }
      }
      draw();
      requestAnimationFrame(update);
    }

    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      for (let r = 0; r < ROWS; r++) {
        for (let c = 0; c < COLS; c++) {
          const v = grid[r][c];
          if (v === 1) ctx.fillStyle = player.color;
          else if (v === 2) ctx.fillStyle = player.trailColor;
          else if (v === 3) ctx.fillStyle = bot.color;
          else if (v === 4) ctx.fillStyle = bot.trailColor;
          else continue;
          ctx.fillRect(c * SIZE, r * SIZE, SIZE, SIZE);
        }
      }
      ctx.fillStyle = "#0f172a";
      ctx.fillRect(player.x * SIZE + 3, player.y * SIZE + 3, SIZE - 6, SIZE - 6);
      ctx.fillRect(bot.x * SIZE + 3, bot.y * SIZE + 3, SIZE - 6, SIZE - 6);
    }

    window.addEventListener("keydown", (e) => {
      if (e.code === "Space" && gameOver) { reset(); update(); return; }
      const map = { ArrowUp:[0,-1], KeyW:[0,-1], ArrowDown:[0,1], KeyS:[0,1], ArrowLeft:[-1,0], KeyA:[-1,0], ArrowRight:[1,0], KeyD:[1,0] };
      const d = map[e.code];
      if (d && !(d[0] === -player.dx && d[1] === -player.dy)) { player.dx = d[0]; player.dy = d[1]; }
    });

    reset();
    update();
  </script>
</body>
</html>


