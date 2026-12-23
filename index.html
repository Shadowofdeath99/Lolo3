<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="theme-color" content="#070b16" />
  <title>عالم الألغاز — المتاهة ومختبر السوائل</title>
  <style>
    :root {
      --bg: #070b16;
      --glass: rgba(15, 23, 42, 0.72);
      --border: rgba(255, 255, 255, 0.14);
      --gold: #ffd166;
      --cyan: #38bdf8;
      --mint: #34d399;
      --rose: #fb7185;
      --safe-t: env(safe-area-inset-top, 0px);
      --safe-b: env(safe-area-inset-bottom, 0px);
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
      -webkit-user-select: none;
      touch-action: none;
    }

    html, body {
      margin: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: var(--bg);
      color: #f8fafc;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
    }

    #game-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      display: block;
    }

    .hud-top {
      position: fixed;
      top: calc(var(--safe-t) + 10px);
      left: 12px;
      right: 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      z-index: 20;
      pointer-events: none;
    }

    .hud-group {
      display: flex;
      gap: 8px;
      pointer-events: auto;
      flex-wrap: wrap;
    }

    .chip {
      border: 1px solid var(--border);
      background: var(--glass);
      backdrop-filter: blur(12px);
      color: #fff;
      border-radius: 999px;
      padding: 9px 14px;
      font-weight: 800;
      font-size: 0.88rem;
      cursor: pointer;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
      transition: transform 0.12s ease, background 0.2s ease;
    }

    .chip:active { transform: scale(0.94); }
    .chip.active {
      background: linear-gradient(135deg, #0ea5e9, #2563eb);
      border-color: #bae6fd;
    }
    .chip.gold {
      background: linear-gradient(135deg, #f59e0b, #fbbf24);
      color: #090d16;
      border-color: #fef08a;
    }

    .hud-bottom {
      position: fixed;
      bottom: calc(var(--safe-b) + 12px);
      left: 12px;
      right: 12px;
      display: flex;
      align-items: flex-end;
      justify-content: space-between;
      gap: 12px;
      z-index: 20;
      pointer-events: none;
    }

    .level-bar {
      display: flex;
      gap: 6px;
      pointer-events: auto;
      background: var(--glass);
      backdrop-filter: blur(12px);
      padding: 6px;
      border-radius: 999px;
      border: 1px solid var(--border);
    }

    .lvl-btn {
      border: none;
      background: transparent;
      color: #cbd5e1;
      font-weight: 800;
      padding: 7px 12px;
      border-radius: 999px;
      cursor: pointer;
      font-size: 0.84rem;
    }

    .lvl-btn.active {
      background: var(--gold);
      color: #090d16;
    }

    .lab-controls {
      display: flex;
      gap: 8px;
      pointer-events: auto;
      flex-wrap: wrap;
    }

    .toast {
      position: fixed;
      top: calc(var(--safe-t) + 64px);
      left: 50%;
      transform: translateX(-50%) translateY(-12px);
      background: rgba(15, 23, 42, 0.92);
      border: 1px solid rgba(255, 209, 102, 0.65);
      color: #fef9c3;
      padding: 10px 18px;
      border-radius: 999px;
      font-weight: 800;
      font-size: 0.95rem;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.2s ease, transform 0.2s ease;
      z-index: 30;
      white-space: nowrap;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.45);
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }
  </style>
</head>
<body>
  <canvas id="game-canvas"></canvas>

  <div class="hud-top">
    <div class="hud-group">
      <button class="chip active" id="mode-maze">🏮 المتاهة</button>
      <button class="chip" id="mode-lab">🧪 مختبر الماء</button>
    </div>
    <div class="hud-group">
      <button class="chip gold" id="btn-guide">✨ مرشد</button>
      <button class="chip" id="btn-voice">🔊</button>
      <button class="chip" id="btn-reset">↻</button>
    </div>
  </div>

  <div class="toast" id="toast"></div>

  <div class="hud-bottom">
    <div class="level-bar" id="level-bar"></div>
    <div class="lab-controls" id="lab-controls" style="display:none;">
      <button class="chip" id="btn-fill">💧 املأ</button>
      <button class="chip" id="btn-empty">🫗 أفرغ</button>
      <button class="chip" id="btn-undo">↶ تراجع</button>
    </div>
  </div>

  <script>
    const canvas = document.getElementById('game-canvas');
    const ctx = canvas.getContext('2d');
    const toastEl = document.getElementById('toast');

    let W = 0, H = 0, DPR = 1;
    let mode = 'maze';
    let guideOn = true;
    let voiceOn = true;
    let time = 0;
    let shake = 0;
    let hitStop = 0;

    // Web Audio + TTS
    let actx = null;
    function unlockAudio() {
      const AC = window.AudioContext || window.webkitAudioContext;
      if (!AC) return;
      if (!actx) actx = new AC();
      if (actx.state === 'suspended') actx.resume().catch(() => {});
    }
    function sfx(freq, endFreq = freq, dur = 0.14, type = 'sine', vol = 0.14) {
      if (!actx || actx.state !== 'running') return;
      const t = actx.currentTime;
      const osc = actx.createOscillator();
      const g = actx.createGain();
      osc.type = type;
      osc.frequency.setValueAtTime(freq, t);
      osc.frequency.exponentialRampToValueAtTime(Math.max(40, endFreq), t + dur);
      g.gain.setValueAtTime(0.001, t);
      g.gain.exponentialRampToValueAtTime(vol, t + 0.01);
      g.gain.exponentialRampToValueAtTime(0.0001, t + dur);
      osc.connect(g); g.connect(actx.destination);
      osc.start(t); osc.stop(t + dur + 0.02);
    }
    function speak(text) {
      if (!voiceOn || !('speechSynthesis' in window)) return;
      try {
        speechSynthesis.cancel();
        const u = new SpeechSynthesisUtterance(text);
        u.lang = 'ar-SA'; u.rate = 1.02;
        speechSynthesis.speak(u);
      } catch (_) {}
    }
    function showToast(msg) {
      toastEl.textContent = msg;
      toastEl.classList.add('show');
      clearTimeout(showToast._t);
      showToast._t = setTimeout(() => toastEl.classList.remove('show'), 2100);
    }

    // Particles pool
    const particles = [];
    function spawnBurst(x, y, colors, count = 18, speed = 220) {
      for (let i = 0; i < count; i++) {
        const a = Math.random() * Math.PI * 2;
        const sp = speed * (0.3 + Math.random() * 0.9);
        particles.push({
          x, y,
          vx: Math.cos(a) * sp,
          vy: Math.sin(a) * sp - 40,
          r: 2.5 + Math.random() * 5,
          life: 0.45 + Math.random() * 0.45,
          max: 0.9,
          color: colors[Math.floor(Math.random() * colors.length)],
          grav: 420
        });
      }
    }

    function resize() {
      DPR = Math.min(2.5, window.devicePixelRatio || 1);
      W = window.innerWidth;
      H = window.innerHeight;
      canvas.width = Math.round(W * DPR);
      canvas.height = Math.round(H * DPR);
      ctx.setTransform(DPR, 0, 0, DPR, 0, 0);
      layoutLab();
    }
    window.addEventListener('resize', resize);

    // =========================================================
    // 1) المتاهة الضخمة (Lantern & Gate Mega-Maze)
    // =========================================================
    const MAZE_CONFIGS = [
      { label: '15×15', size: 15, seed: 701, keys: 1, stars: 3, guardians: 1, fog: 175 },
      { label: '21×21', size: 21, seed: 809, keys: 2, stars: 4, guardians: 2, fog: 150 },
      { label: '31×31', size: 31, seed: 911, keys: 3, stars: 5, guardians: 3, fog: 132 }
    ];
    let mazeIdx = 0;
    let maze = null;

    function mulberry32(seed) {
      let a = seed >>> 0;
      return () => {
        a |= 0; a = (a + 0x6D2B79F5) | 0;
        let t = Math.imul(a ^ (a >>> 15), 1 | a);
        t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
        return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
      };
    }

    function buildMaze(idx) {
      mazeIdx = idx;
      const cfg = MAZE_CONFIGS[idx];
      const n = cfg.size;
      const rand = mulberry32(cfg.seed);
      const grid = new Uint8Array(n * n); // 0 wall, 1 floor
      const stack = [[1, 1]];
      grid[1 * n + 1] = 1;

      while (stack.length) {
        const [x, y] = stack[stack.length - 1];
        const nbrs = [];
        for (const [dx, dy] of [[0,-2],[2,0],[0,2],[-2,0]]) {
          const nx = x + dx, ny = y + dy;
          if (nx > 0 && ny > 0 && nx < n - 1 && ny < n - 1 && grid[ny * n + nx] === 0) {
            nbrs.push([nx, ny, x + dx / 2, y + dy / 2]);
          }
        }
        if (nbrs.length) {
          const [nx, ny, wx, wy] = nbrs[Math.floor(rand() * nbrs.length)];
          grid[wy * n + wx] = 1; grid[ny * n + nx] = 1;
          stack.push([nx, ny]);
        } else stack.pop();
      }

      // Braid some dead ends for smoother flow
      for (let y = 1; y < n - 1; y += 2) {
        for (let x = 1; x < n - 1; x += 2) {
          if (rand() < 0.22) {
            const dirs = [[0,-1],[1,0],[0,1],[-1,0]].filter(([dx,dy]) => x+dx>0 && y+dy>0 && x+dx<n-1 && y+dy<n-1);
            if (dirs.length) {
              const [dx, dy] = dirs[Math.floor(rand() * dirs.length)];
              grid[(y + dy) * n + (x + dx)] = 1;
            }
          }
        }
      }

      const floors = [];
      for (let y = 1; y < n - 1; y++) {
        for (let x = 1; x < n - 1; x++) {
          if (grid[y * n + x] === 1 && !(x === 1 && y === 1)) floors.push([x, y]);
        }
      }
      floors.sort((a, b) => (b[0] + b[1]) - (a[0] + a[1]));
      const goal = floors[0] || [n - 2, n - 2];

      const palette = ['#fb7185', '#ffd166', '#38bdf8'];
      const keys = [];
      const doors = [];
      for (let i = 0; i < cfg.keys; i++) {
        const kp = floors[Math.floor(rand() * (floors.length * 0.65))];
        const dp = floors[Math.floor(floors.length * 0.55 + rand() * (floors.length * 0.35))];
        keys.push({ x: kp[0], y: kp[1], id: i, color: palette[i % palette.length], got: false });
        doors.push({ x: dp[0], y: dp[1], id: i, color: palette[i % palette.length], open: false });
      }

      // Teleporter pair
      const tpA = floors[Math.floor(floors.length * 0.25)];
      const tpB = floors[Math.floor(floors.length * 0.78)];
      const teleports = [
        { x: tpA[0], y: tpA[1], tx: tpB[0], ty: tpB[1] },
        { x: tpB[0], y: tpB[1], tx: tpA[0], ty: tpA[1] }
      ];

      // Stars
      const stars = [];
      for (let i = 0; i < cfg.stars; i++) {
        const sp = floors[Math.floor(rand() * floors.length)];
        stars.push({ x: sp[0], y: sp[1], got: false });
      }

      // Moving Guardians
      const guardians = [];
      for (let i = 0; i < cfg.guardians; i++) {
        const gp = floors[Math.floor(floors.length * (0.3 + i * 0.2))];
        const route = [[gp[0], gp[1]]];
        for (const [dx, dy] of [[1,0],[0,1],[-1,0],[0,-1]]) {
          const nx = gp[0] + dx, ny = gp[1] + dy;
          if (grid[ny * n + nx] === 1) { route.push([nx, ny]); break; }
        }
        guardians.push({
          x: gp[0], y: gp[1], px: gp[0], py: gp[1],
          route, seg: 0, t: 0, speed: 1.5 + i * 0.25
        });
      }

      maze = {
        n, grid, fog: cfg.fog,
        px: 1, py: 1, vx: 1, vy: 1,
        goal: { x: goal[0], y: goal[1] },
        keys, doors, teleports, stars, guardians,
        camX: 0, camY: 0,
        hintPath: [],
        nextDir: null,
        tpCooldown: 0
      };
      computeMazeBFS();
      showToast(`${cfg.label} — اجمعي المفاتيح وافتحي البوابة`);
    }

    function computeMazeBFS() {
      if (!maze) return;
      const { n, grid, px, py, goal, keys, doors, teleports } = maze;
      const keyMaskNow = keys.reduce((m, k, i) => k.got ? (m | (1 << i)) : m, 0);
      const totalMask = (1 << keys.length) - 1;
      const targetKeyIdx = keys.findIndex(k => !k.got);

      const q = [[px, py, keyMaskNow, []]];
      const seen = new Set([`${px},${py},${keyMaskNow}`]);

      while (q.length) {
        const [x, y, mask, path] = q.shift();
        const foundTarget = targetKeyIdx !== -1
          ? (keys[targetKeyIdx].x === x && keys[targetKeyIdx].y === y)
          : (x === goal.x && y === goal.y && mask === totalMask);

        if (foundTarget) {
          maze.hintPath = path;
          maze.nextDir = path[0] || null;
          return;
        }

        for (const [dx, dy, name] of [[0,-1,'فوق'],[1,0,'يمين'],[0,1,'تحت'],[-1,0,'يسار']]) {
          const nx = x + dx, ny = y + dy;
          if (nx < 0 || ny < 0 || nx >= n || ny >= n || grid[ny * n + nx] === 0) continue;
          const door = doors.find(d => d.x === nx && d.y === ny && !d.open);
          if (door && !(mask & (1 << door.id))) continue;
          let nmask = mask;
          keys.forEach((k, i) => { if (k.x === nx && k.y === ny) nmask |= (1 << i); });
          const st = `${nx},${ny},${nmask}`;
          if (!seen.has(st)) {
            seen.add(st);
            q.push([nx, ny, nmask, [...path, { x: nx, y: ny, name }]]);
          }
        }

        const tp = teleports.find(t => t.x === x && t.y === y);
        if (tp) {
          const st = `${tp.tx},${tp.ty},${mask}`;
          if (!seen.has(st)) {
            seen.add(st);
            q.push([tp.tx, tp.ty, mask, [...path, { x: tp.tx, y: tp.ty, name: 'بوابة' }]]);
          }
        }
      }
      maze.hintPath = [];
      maze.nextDir = null;
    }

    function stepMaze(dx, dy, spokenName) {
      if (!maze) return;
      const nx = maze.px + dx, ny = maze.py + dy;
      if (nx < 0 || ny < 0 || nx >= maze.n || ny >= maze.n || maze.grid[ny * maze.n + nx] === 0) {
        sfx(170, 120, 0.1, 'sawtooth', 0.08);
        return;
      }
      const door = maze.doors.find(d => d.x === nx && d.y === ny && !d.open);
      if (door) {
        sfx(210, 160, 0.16, 'triangle', 0.12);
        showToast('البوابة محتاجة مفتاحها الملون!');
        speak('البوابة مقفولة');
        return;
      }

      maze.px = nx; maze.py = ny;
      sfx(440, 560, 0.09, 'sine', 0.1);
      if (spokenName) speak(spokenName);

      // Keys
      maze.keys.forEach(k => {
        if (!k.got && k.x === nx && k.y === ny) {
          k.got = true;
          maze.doors.filter(d => d.id === k.id).forEach(d => d.open = true);
          sfx(780, 1240, 0.24, 'triangle', 0.18);
          spawnBurst(nx * 54 + 27, ny * 54 + 27, [k.color, '#fff'], 26, 260);
          showToast('🔑 فُتحت البوابة الملونة!');
          speak('ممتاز! فتحت البوابة');
        }
      });

      // Stars
      maze.stars.forEach(s => {
        if (!s.got && s.x === nx && s.y === ny) {
          s.got = true;
          sfx(980, 1480, 0.18, 'sine', 0.14);
          spawnBurst(nx * 54 + 27, ny * 54 + 27, ['#ffd166', '#fff'], 18, 200);
        }
      });

      // Teleports
      if (maze.tpCooldown <= 0) {
        const tp = maze.teleports.find(t => t.x === nx && t.y === ny);
        if (tp) {
          maze.px = tp.tx; maze.py = tp.ty;
          maze.tpCooldown = 0.6;
          sfx(320, 960, 0.28, 'sine', 0.16);
          showToast('🌀 انتقال عبر بوابة الطاقة!');
        }
      }

      // Goal
      if (maze.px === maze.goal.x && maze.py === maze.goal.y && maze.keys.every(k => k.got)) {
        hitStop = 0.08;
        shake = 12;
        sfx(523, 1046, 0.45, 'triangle', 0.2);
        speak('بطلة! وصلتي للكنز');
        showToast('🏆 مبروك! المرحلة التالية...');
        setTimeout(() => buildMaze((mazeIdx + 1) % MAZE_CONFIGS.length), 1300);
      }

      computeMazeBFS();
    }

    function updateMaze(dt) {
      if (!maze) return;
      maze.tpCooldown = Math.max(0, maze.tpCooldown - dt);
      maze.vx += (maze.px - maze.vx) * Math.min(1, dt * 16);
      maze.vy += (maze.py - maze.vy) * Math.min(1, dt * 16);

      const tile = 54;
      const targetCamX = maze.vx * tile + tile / 2 - W / 2;
      const targetCamY = maze.vy * tile + tile / 2 - H / 2;
      maze.camX += (targetCamX - maze.camX) * Math.min(1, dt * 7);
      maze.camY += (targetCamY - maze.camY) * Math.min(1, dt * 7);

      // Moving guardians
      for (const g of maze.guardians) {
        if (g.route.length < 2) continue;
        g.t += dt * g.speed;
        const a = g.route[g.seg % g.route.length];
        const b = g.route[(g.seg + 1) % g.route.length];
        const p = Math.min(1, g.t);
        g.px = a[0] + (b[0] - a[0]) * p;
        g.py = a[1] + (b[1] - a[1]) * p;
        if (g.t >= 1) { g.t = 0; g.seg++; }
        if (Math.hypot(g.px - maze.vx, g.py - maze.vy) < 0.42) {
          maze.px = 1; maze.py = 1;
          shake = 10;
          sfx(200, 90, 0.25, 'sawtooth', 0.16);
          showToast('👾 الحارس لمحك! عودي للبداية');
          computeMazeBFS();
        }
      }
    }

    function renderMaze() {
      const tile = 54;
      ctx.save();
      ctx.translate(-maze.camX, -maze.camY);

      // Floor & walls
      for (let y = 0; y < maze.n; y++) {
        for (let x = 0; x < maze.n; x++) {
          const isWall = maze.grid[y * maze.n + x] === 0;
          ctx.fillStyle = isWall ? '#131c31' : '#1e2b47';
          ctx.fillRect(x * tile + 1, y * tile + 1, tile - 2, tile - 2);
          if (!isWall) {
            ctx.strokeStyle = 'rgba(148,163,184,0.08)';
            ctx.strokeRect(x * tile + 2, y * tile + 2, tile - 4, tile - 4);
          }
        }
      }

      // Luminous guide path
      if (guideOn && maze.hintPath.length) {
        ctx.save();
        ctx.strokeStyle = 'rgba(255, 209, 102, 0.72)';
        ctx.lineWidth = 6;
        ctx.lineCap = 'round';
        ctx.setLineDash([12, 10]);
        ctx.lineDashOffset = -time * 55;
        ctx.beginPath();
        ctx.moveTo(maze.vx * tile + tile / 2, maze.vy * tile + tile / 2);
        for (const step of maze.hintPath.slice(0, 12)) {
          ctx.lineTo(step.x * tile + tile / 2, step.y * tile + tile / 2);
        }
        ctx.stroke();
        ctx.restore();
      }

      // Teleports
      for (const tp of maze.teleports) {
        const cx = tp.x * tile + tile / 2, cy = tp.y * tile + tile / 2;
        const grad = ctx.createRadialGradient(cx, cy, 3, cx, cy, 24);
        grad.addColorStop(0, '#e0f2fe');
        grad.addColorStop(0.5, '#38bdf8');
        grad.addColorStop(1, 'rgba(56,189,248,0)');
        ctx.fillStyle = grad;
        ctx.beginPath(); ctx.arc(cx, cy, 24 + Math.sin(time * 6) * 3, 0, Math.PI * 2); ctx.fill();
      }

      // Doors
      for (const d of maze.doors) {
        const cx = d.x * tile + tile / 2, cy = d.y * tile + tile / 2;
        ctx.save();
        ctx.globalAlpha = d.open ? 0.22 : 0.96;
        ctx.fillStyle = d.color;
        ctx.beginPath();
        ctx.roundRect(d.x * tile + 6, d.y * tile + 6, tile - 12, tile - 12, 10);
        ctx.fill();
        ctx.fillStyle = '#090d16';
        ctx.beginPath(); ctx.arc(cx, cy, 6, 0, Math.PI * 2); ctx.fill();
        ctx.restore();
      }

      // Keys
      for (const k of maze.keys) {
        if (k.got) continue;
        const cx = k.x * tile + tile / 2, cy = k.y * tile + tile / 2 + Math.sin(time * 4 + k.id) * 4;
        ctx.fillStyle = k.color;
        ctx.shadowColor = k.color; ctx.shadowBlur = 16;
        ctx.beginPath(); ctx.arc(cx - 5, cy, 8, 0, Math.PI * 2); ctx.fill();
        ctx.fillRect(cx + 1, cy - 3, 14, 6);
        ctx.shadowBlur = 0;
      }

      // Stars
      for (const s of maze.stars) {
        if (s.got) continue;
        const cx = s.x * tile + tile / 2, cy = s.y * tile + tile / 2;
        ctx.font = '24px system-ui'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
        ctx.fillText('⭐', cx, cy + Math.sin(time * 5 + s.x) * 3);
      }

      // Goal
      const gx = maze.goal.x * tile + tile / 2, gy = maze.goal.y * tile + tile / 2;
      ctx.save();
      ctx.shadowColor = '#34d399'; ctx.shadowBlur = 24;
      ctx.fillStyle = '#34d399';
      ctx.beginPath(); ctx.arc(gx, gy, 18 + Math.sin(time * 5) * 2.5, 0, Math.PI * 2); ctx.fill();
      ctx.font = '24px system-ui'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
      ctx.fillText('🏆', gx, gy + 1);
      ctx.restore();

      // Guardians
      for (const g of maze.guardians) {
        const x = g.px * tile + tile / 2, y = g.py * tile + tile / 2;
        ctx.shadowColor = '#fb7185'; ctx.shadowBlur = 18;
        ctx.fillStyle = '#fb7185';
        ctx.beginPath(); ctx.arc(x, y, 16, 0, Math.PI * 2); ctx.fill();
        ctx.shadowBlur = 0;
        ctx.fillStyle = '#090d16';
        ctx.beginPath(); ctx.arc(x - 5, y - 2, 3, 0, Math.PI * 2); ctx.arc(x + 5, y - 2, 3, 0, Math.PI * 2); ctx.fill();
      }

      // Player Lantern
      const px = maze.vx * tile + tile / 2, py = maze.vy * tile + tile / 2;
      ctx.shadowColor = '#ffd166'; ctx.shadowBlur = 24;
      ctx.fillStyle = '#ffd166';
      ctx.beginPath(); ctx.arc(px, py, 16, 0, Math.PI * 2); ctx.fill();
      ctx.shadowBlur = 0;

      // Particles in world space
      for (const p of particles) {
        ctx.globalAlpha = Math.max(0, p.life / p.max);
        ctx.fillStyle = p.color;
        ctx.beginPath(); ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2); ctx.fill();
      }
      ctx.globalAlpha = 1;
      ctx.restore();

      // Dynamic Fog of War around Lantern
      const fogGrad = ctx.createRadialGradient(px - maze.camX, py - maze.camY, maze.fog * 0.45, px - maze.camX, py - maze.camY, maze.fog * 1.9);
      fogGrad.addColorStop(0, 'rgba(7,11,22,0)');
      fogGrad.addColorStop(0.65, 'rgba(7,11,22,0.58)');
      fogGrad.addColorStop(1, 'rgba(7,11,22,0.95)');
      ctx.fillStyle = fogGrad;
      ctx.fillRect(0, 0, W, H);

      // Next-step arrow indicator near player
      if (guideOn && maze.nextDir) {
        const dx = maze.nextDir.x - maze.px;
        const dy = maze.nextDir.y - maze.py;
        const ang = Math.atan2(dy, dx);
        const ax = px - maze.camX + Math.cos(ang) * 42;
        const ay = py - maze.camY + Math.sin(ang) * 42;
        ctx.save();
        ctx.translate(ax, ay); ctx.rotate(ang);
        ctx.fillStyle = '#ffd166';
        ctx.beginPath(); ctx.moveTo(12, 0); ctx.lineTo(-8, -8); ctx.lineTo(-8, 8); ctx.closePath();
        ctx.fill();
        ctx.restore();
      }
    }

    // =========================================================
    // 2) مختبر السوائل الحي (HydroLab)
    // =========================================================
    const LAB_LEVELS = [
      { label: 'تحدي 1', caps: [3, 5, 8], mystery: [false, false, false], target: 4 },
      { label: 'تحدي 2', caps: [4, 7, 9], mystery: [false, true, false], target: 5 },
      { label: 'تحدي 3', caps: [3, 6, 10], mystery: [true, false, true], target: 5 }
    ];
    let labIdx = 0;
    let lab = null;

    function buildLab(idx) {
      labIdx = idx;
      const cfg = LAB_LEVELS[idx];
      lab = {
        target: cfg.target,
        selected: null,
        history: [],
        stream: null,
        cups: cfg.caps.map((cap, i) => ({
          cap,
          vol: 0,
          mystery: cfg.mystery[i],
          revealed: !cfg.mystery[i],
          wave: 0,
          waveV: 0,
          tilt: 0,
          x: 0, y: 0, w: 0, h: 0
        })),
        hint: null
      };
      layoutLab();
      computeLabBFS();
      showToast(`املئي كوباً ليصل إلى ${cfg.target} وحدات`);
    }

    function layoutLab() {
      if (!lab) return;
      const n = lab.cups.length;
      const pad = 24;
      const gap = 16;
      const avail = Math.min(680, W - pad * 2);
      const cw = Math.min(130, (avail - gap * (n - 1)) / n);
      const startX = (W - (n * cw + (n - 1) * gap)) / 2;
      const baseY = H * 0.68;

      lab.cups.forEach((c, i) => {
        c.w = cw;
        c.h = 110 + c.cap * 11;
        c.x = startX + i * (cw + gap) + cw / 2;
        c.y = baseY;
      });
    }

    function computeLabBFS() {
      if (!lab) return;
      const caps = lab.cups.map(c => c.cap);
      const start = lab.cups.map(c => c.vol);
      const target = lab.target;
      const seen = new Set([start.join(',')]);
      const q = [[start, null]];

      while (q.length) {
        const [cur, firstMove] = q.shift();
        if (cur.some(v => v === target)) {
          lab.hint = firstMove;
          return;
        }
        const n = caps.length;
        for (let i = 0; i < n; i++) {
          if (cur[i] < caps[i]) {
            const nxt = cur.slice(); nxt[i] = caps[i];
            const k = nxt.join(',');
            if (!seen.has(k)) { seen.add(k); q.push([nxt, firstMove ?? { kind: 'fill', i }]); }
          }
          if (cur[i] > 0) {
            const nxt = cur.slice(); nxt[i] = 0;
            const k = nxt.join(',');
            if (!seen.has(k)) { seen.add(k); q.push([nxt, firstMove ?? { kind: 'empty', i }]); }
          }
          for (let j = 0; j < n; j++) {
            if (i === j || cur[i] === 0 || cur[j] === caps[j]) continue;
            const amt = Math.min(cur[i], caps[j] - cur[j]);
            const nxt = cur.slice(); nxt[i] -= amt; nxt[j] += amt;
            const k = nxt.join(',');
            if (!seen.has(k)) { seen.add(k); q.push([nxt, firstMove ?? { kind: 'pour', from: i, to: j }]); }
          }
        }
      }
      lab.hint = null;
    }

    function doLabMove(mv) {
      if (!lab || !mv) return;
      lab.history.push(lab.cups.map(c => c.vol));
      if (mv.kind === 'fill') {
        const c = lab.cups[mv.i];
        c.vol = c.cap; c.revealed = true; c.waveV = 8;
        sfx(360, 620, 0.22, 'sine', 0.14);
      } else if (mv.kind === 'empty') {
        const c = lab.cups[mv.i];
        c.vol = 0; c.waveV = -7;
        sfx(540, 240, 0.18, 'sine', 0.12);
      } else if (mv.kind === 'pour') {
        const a = lab.cups[mv.from], b = lab.cups[mv.to];
        const amt = Math.min(a.vol, b.cap - b.vol);
        if (amt <= 0) { lab.history.pop(); return; }
        a.vol -= amt; b.vol += amt;
        a.revealed = true; b.revealed = true;
        a.tilt = a.x < b.x ? 0.55 : -0.55;
        b.waveV = 11;
        lab.stream = { from: a, to: b, t: 0.55 };
        sfx(420, 720, 0.28, 'triangle', 0.15);
        spawnBurst(b.x, b.y - b.h * (b.vol / b.cap), ['#38bdf8', '#e0f2fe'], 16, 160);
      }

      if (lab.cups.some(c => c.vol === lab.target)) {
        sfx(523, 1046, 0.45, 'triangle', 0.2);
        speak('رائع! حققت الهدف');
        showToast('💧 سكب مثالي! المرحلة التالية...');
        setTimeout(() => buildLab((labIdx + 1) % LAB_LEVELS.length), 1300);
      }
      computeLabBFS();
    }

    function updateLab(dt) {
      if (!lab) return;
      for (const c of lab.cups) {
        const force = -140 * c.wave - 9 * c.waveV;
        c.waveV += force * dt;
        c.wave += c.waveV * dt;
        c.tilt += (0 - c.tilt) * Math.min(1, dt * 6);
      }
      if (lab.stream) {
        lab.stream.t -= dt;
        if (lab.stream.t <= 0) lab.stream = null;
      }
    }

    function renderLab() {
      // Bench
      const benchY = H * 0.68;
      ctx.fillStyle = '#111c33';
      ctx.fillRect(0, benchY, W, H - benchY);

      // Target banner on canvas
      ctx.font = '800 22px system-ui';
      ctx.textAlign = 'center';
      ctx.fillStyle = '#ffd166';
      ctx.fillText(`الهدف: ${lab.target} وحدات في أي كوب`, W / 2, H * 0.22);

      // Luminous guide beam between cups
      if (guideOn && lab.hint && lab.hint.kind === 'pour') {
        const a = lab.cups[lab.hint.from], b = lab.cups[lab.hint.to];
        ctx.save();
        ctx.strokeStyle = '#ffd166';
        ctx.lineWidth = 5;
        ctx.setLineDash([12, 10]);
        ctx.lineDashOffset = -time * 70;
        ctx.beginPath();
        ctx.moveTo(a.x, a.y - a.h - 24);
        ctx.quadraticCurveTo((a.x + b.x) / 2, Math.min(a.y - a.h, b.y - b.h) - 95, b.x, b.y - b.h - 24);
        ctx.stroke();
        ctx.restore();
      }

      // Pouring stream
      if (lab.stream) {
        const { from, to } = lab.stream;
        ctx.save();
        const grad = ctx.createLinearGradient(from.x, from.y - from.h, to.x, to.y - to.h * (to.vol / to.cap));
        grad.addColorStop(0, '#7dd3fc');
        grad.addColorStop(1, '#0284c7');
        ctx.strokeStyle = grad;
        ctx.lineWidth = 10;
        ctx.lineCap = 'round';
        ctx.beginPath();
        ctx.moveTo(from.x, from.y - from.h + 10);
        ctx.lineTo(to.x, to.y - to.h * (to.vol / to.cap));
        ctx.stroke();
        ctx.restore();
      }

      // Cups
      lab.cups.forEach((c, i) => {
        const top = c.y - c.h;
        const left = c.x - c.w / 2;
        const isSel = lab.selected === i;
        const isHintFrom = guideOn && lab.hint && lab.hint.kind === 'pour' && lab.hint.from === i;
        const isHintTo = guideOn && lab.hint && lab.hint.kind === 'pour' && lab.hint.to === i;

        ctx.save();
        ctx.translate(c.x, c.y);
        ctx.rotate(c.tilt);

        if (isSel || isHintFrom || isHintTo) {
          ctx.shadowColor = isSel ? '#34d399' : (isHintFrom ? '#ffd166' : '#38bdf8');
          ctx.shadowBlur = 24;
        }

        // Glass
        ctx.fillStyle = 'rgba(255,255,255,0.06)';
        ctx.strokeStyle = isSel ? '#34d399' : (isHintFrom ? '#ffd166' : (isHintTo ? '#38bdf8' : 'rgba(226,232,240,0.65)'));
        ctx.lineWidth = isSel || isHintFrom || isHintTo ? 4 : 2.5;
        ctx.beginPath();
        ctx.roundRect(-c.w / 2, -c.h, c.w, c.h, [6, 6, 22, 22]);
        ctx.fill();
        ctx.stroke();
        ctx.shadowBlur = 0;

        // Water
        const ratio = c.cap ? c.vol / c.cap : 0;
        const wh = (c.h - 8) * ratio;
        if (wh > 1) {
          ctx.save();
          ctx.beginPath();
          ctx.roundRect(-c.w / 2 + 3, -c.h + 3, c.w - 6, c.h - 6, [4, 4, 18, 18]);
          ctx.clip();
          const wg = ctx.createLinearGradient(0, -wh, 0, 0);
          if (c.mystery && !c.revealed) {
            wg.addColorStop(0, '#c084fc'); wg.addColorStop(1, '#6d28d9');
          } else {
            wg.addColorStop(0, '#38bdf8'); wg.addColorStop(1, '#0369a1');
          }
          ctx.fillStyle = wg;
          ctx.beginPath();
          ctx.moveTo(-c.w / 2, -wh + c.wave);
          ctx.quadraticCurveTo(0, -wh - c.wave * 1.4, c.w / 2, -wh + c.wave);
          ctx.lineTo(c.w / 2, 0); ctx.lineTo(-c.w / 2, 0);
          ctx.closePath();
          ctx.fill();
          ctx.restore();
        }

        // Labels
        ctx.fillStyle = '#fff';
        ctx.font = '800 18px system-ui';
        ctx.textAlign = 'center';
        const capTxt = c.revealed ? `${c.vol}/${c.cap}` : `${c.vol}/?`;
        ctx.fillText(capTxt, 0, -c.h - 16);
        ctx.restore();
      });
    }

    // =========================================================
    // Controls & Loop
    // =========================================================
    let dragStart = null;
    canvas.addEventListener('pointerdown', (e) => {
      unlockAudio();
      const x = e.clientX, y = e.clientY;
      if (mode === 'maze') {
        dragStart = { x, y, fired: false };
      } else if (lab) {
        const hit = lab.cups.findIndex(c => x >= c.x - c.w / 2 - 10 && x <= c.x + c.w / 2 + 10 && y >= c.y - c.h - 20 && y <= c.y + 15);
        if (hit === -1) { lab.selected = null; return; }
        if (lab.selected === null) {
          lab.selected = hit;
          sfx(520, 620, 0.08);
        } else if (lab.selected === hit) {
          lab.selected = null;
        } else {
          doLabMove({ kind: 'pour', from: lab.selected, to: hit });
          lab.selected = null;
        }
      }
    });

    canvas.addEventListener('pointermove', (e) => {
      if (mode !== 'maze' || !dragStart || dragStart.fired) return;
      const dx = e.clientX - dragStart.x, dy = e.clientY - dragStart.y;
      if (Math.hypot(dx, dy) > 28) {
        dragStart.fired = true;
        if (Math.abs(dx) > Math.abs(dy)) stepMaze(dx > 0 ? 1 : -1, 0, dx > 0 ? 'يمين' : 'يسار');
        else stepMaze(0, dy > 0 ? 1 : -1, dy > 0 ? 'تحت' : 'فوق');
      }
    });
    canvas.addEventListener('pointerup', () => { dragStart = null; });

    window.addEventListener('keydown', (e) => {
      if (mode !== 'maze') return;
      if (e.key === 'ArrowUp' || e.key === 'w') stepMaze(0, -1, 'فوق');
      if (e.key === 'ArrowDown' || e.key === 's') stepMaze(0, 1, 'تحت');
      if (e.key === 'ArrowLeft' || e.key === 'a') stepMaze(-1, 0, 'يسار');
      if (e.key === 'ArrowRight' || e.key === 'd') stepMaze(1, 0, 'يمين');
    });

    function buildLevelBar() {
      const bar = document.getElementById('level-bar');
      bar.innerHTML = '';
      const list = mode === 'maze' ? MAZE_CONFIGS : LAB_LEVELS;
      const cur = mode === 'maze' ? mazeIdx : labIdx;
      list.forEach((item, i) => {
        const b = document.createElement('button');
        b.className = 'lvl-btn' + (i === cur ? ' active' : '');
        b.textContent = item.label;
        b.onclick = () => {
          if (mode === 'maze') buildMaze(i); else buildLab(i);
          buildLevelBar();
        };
        bar.appendChild(b);
      });
    }

    document.getElementById('mode-maze').onclick = () => {
      mode = 'maze';
      document.getElementById('mode-maze').classList.add('active');
      document.getElementById('mode-lab').classList.remove('active');
      document.getElementById('lab-controls').style.display = 'none';
      buildLevelBar();
    };
    document.getElementById('mode-lab').onclick = () => {
      mode = 'lab';
      document.getElementById('mode-lab').classList.add('active');
      document.getElementById('mode-maze').classList.remove('active');
      document.getElementById('lab-controls').style.display = 'flex';
      buildLevelBar();
    };
    document.getElementById('btn-guide').onclick = (e) => {
      guideOn = !guideOn;
      e.target.classList.toggle('gold', guideOn);
      showToast(guideOn ? 'المرشد المضيء مفعّل' : 'المرشد متوقف');
    };
    document.getElementById('btn-voice').onclick = (e) => {
      voiceOn = !voiceOn;
      e.target.textContent = voiceOn ? '🔊' : '🔇';
    };
    document.getElementById('btn-reset').onclick = () => {
      if (mode === 'maze') buildMaze(mazeIdx); else buildLab(labIdx);
    };
    document.getElementById('btn-fill').onclick = () => {
      if (lab && lab.selected !== null) doLabMove({ kind: 'fill', i: lab.selected });
      else showToast('اختاري كوباً أولاً');
    };
    document.getElementById('btn-empty').onclick = () => {
      if (lab && lab.selected !== null) doLabMove({ kind: 'empty', i: lab.selected });
      else showToast('اختاري كوباً أولاً');
    };
    document.getElementById('btn-undo').onclick = () => {
      if (!lab || !lab.history.length) return;
      const prev = lab.history.pop();
      lab.cups.forEach((c, i) => c.vol = prev[i]);
      computeLabBFS();
    };

    let last = performance.now();
    function loop(now) {
      const dt = Math.min(0.05, (now - last) / 1000);
      last = now;
      if (hitStop > 0) { hitStop -= dt; requestAnimationFrame(loop); return; }
      time += dt;
      shake = Math.max(0, shake - dt * 28);

      for (let i = particles.length - 1; i >= 0; i--) {
        const p = particles[i];
        p.life -= dt;
        if (p.life <= 0) { particles.splice(i, 1); continue; }
        p.vy += p.grav * dt;
        p.x += p.vx * dt; p.y += p.vy * dt;
      }

      if (mode === 'maze') updateMaze(dt); else updateLab(dt);

      ctx.save();
      ctx.fillStyle = '#070b16';
      ctx.fillRect(0, 0, W, H);
      if (shake > 0) ctx.translate((Math.random() - 0.5) * shake, (Math.random() - 0.5) * shake);
      if (mode === 'maze') renderMaze(); else renderLab();
      ctx.restore();

      requestAnimationFrame(loop);
    }

    buildMaze(0);
    buildLab(0);
    buildLevelBar();
    resize();
    requestAnimationFrame(loop);
  </script>
</body>
</html>
