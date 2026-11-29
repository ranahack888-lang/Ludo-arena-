<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AI Bot Arena</title>
  <style>
    :root {
      --bg: #08090d;
      --panel: #10131c;
      --panel-2: #161b28;
      --border: #252c3f;
      --text: #f3f6fc;
      --muted: #8b95ad;
      --crimson: #ff2a55;
      --crimson-glow: rgba(255, 42, 85, 0.35);
      --cyan: #00f0ff;
      --cyan-glow: rgba(0, 240, 255, 0.3);
      --amber: #ffb800;
      --green: #19e68c;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", Roboto, system-ui, -apple-system, sans-serif;
    }

    body {
      background: radial-gradient(circle at top, #151022 0%, var(--bg) 55%);
      color: var(--text);
      min-height: 100vh;
      padding: 16px;
    }

    .app {
      max-width: 1280px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px 18px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45);
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand-dot {
      width: 12px;
      height: 12px;
      border-radius: 50%;
      background: var(--crimson);
      box-shadow: 0 0 14px var(--crimson);
    }

    .brand h1 {
      font-size: 1.25rem;
      letter-spacing: 0.06em;
      text-transform: uppercase;
    }

    .brand span {
      color: var(--cyan);
    }

    .controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    button {
      background: var(--panel-2);
      color: var(--text);
      border: 1px solid var(--border);
      padding: 8px 14px;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.85rem;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    button:hover {
      border-color: var(--cyan);
      transform: translateY(-1px);
    }

    button.active {
      background: var(--cyan);
      color: #06090e;
      border-color: var(--cyan);
      box-shadow: 0 0 14px var(--cyan-glow);
    }

    button.primary {
      background: var(--crimson);
      border-color: var(--crimson);
      color: #fff;
      box-shadow: 0 0 16px var(--crimson-glow);
    }

    button.primary:hover {
      background: #ff4268;
    }

    .grid {
      display: grid;
      grid-template-columns: 310px 1fr 310px;
      gap: 16px;
      align-items: start;
    }

    @media (max-width: 1050px) {
      .grid {
        grid-template-columns: 1fr;
      }
    }

    .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 16px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.35);
    }

    .card-title {
      font-size: 0.9rem;
      text-transform: uppercase;
      letter-spacing: 0.07em;
      color: var(--cyan);
      margin-bottom: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .fighter-select {
      display: flex;
      flex-direction: column;
      gap: 12px;
      margin-bottom: 14px;
    }

    .slot {
      background: var(--panel-2);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 10px;
    }

    .slot label {
      display: block;
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--muted);
      margin-bottom: 6px;
    }

    select, input[type="text"] {
      width: 100%;
      background: var(--bg);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 8px 10px;
      font-size: 0.9rem;
    }

    .stat-row {
      margin-bottom: 10px;
    }

    .stat-header {
      display: flex;
      justify-content: space-between;
      font-size: 0.8rem;
      margin-bottom: 4px;
      color: var(--muted);
    }

    .stat-header strong {
      color: var(--text);
    }

    input[type="range"] {
      width: 100%;
      accent-color: var(--crimson);
      cursor: pointer;
    }

    .arena-wrap {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .hud {
      display: grid;
      grid-template-columns: 1fr auto 1fr;
      gap: 12px;
      align-items: center;
      background: var(--panel-2);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 10px 14px;
    }

    .hud-bot .name {
      font-weight: 700;
      font-size: 0.95rem;
      margin-bottom: 5px;
    }

    .hud-bot.right {
      text-align: right;
    }

    .hp-bar {
      height: 10px;
      background: #090b10;
      border-radius: 999px;
      overflow: hidden;
      border: 1px solid var(--border);
    }

    .hp-fill {
      height: 100%;
      width: 100%;
      transition: width 0.12s linear;
    }

    .hp-fill.a {
      background: linear-gradient(90deg, var(--crimson), #ff708d);
    }

    .hp-fill.b {
      background: linear-gradient(90deg, #0099ff, var(--cyan));
    }

    .vs-badge {
      font-weight: 800;
      color: var(--amber);
      font-size: 0.95rem;
      padding: 4px 10px;
      border: 1px solid rgba(255, 184, 0, 0.35);
      border-radius: 8px;
      background: rgba(255, 184, 0, 0.08);
    }

    canvas {
      width: 100%;
      height: auto;
      aspect-ratio: 16 / 10;
      display: block;
      background: #07090f;
      border: 1px solid var(--border);
      border-radius: 12px;
    }

    .log-box {
      max-height: 160px;
      overflow-y: auto;
      background: var(--panel-2);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 10px 12px;
      font-size: 0.82rem;
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .log-entry {
      color: var(--muted);
      border-bottom: 1px solid rgba(255, 255, 255, 0.04);
      padding-bottom: 4px;
    }

    .log-entry span.tag-a { color: var(--crimson); font-weight: 600; }
    .log-entry span.tag-b { color: var(--cyan); font-weight: 600; }
    .log-entry span.tag-emp { color: var(--amber); font-weight: 600; }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.82rem;
      margin-bottom: 14px;
    }

    th, td {
      text-align: left;
      padding: 7px 6px;
      border-bottom: 1px solid var(--border);
    }

    th {
      color: var(--muted);
      font-size: 0.72rem;
      text-transform: uppercase;
    }

    .history-list {
      display: flex;
      flex-direction: column;
      gap: 6px;
      max-height: 220px;
      overflow-y: auto;
      font-size: 0.8rem;
    }

    .history-item {
      background: var(--panel-2);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 7px 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .win-pill {
      color: var(--green);
      font-weight: 700;
    }
  </style>
</head>
<body>
  <div class="app">
    <header>
      <div class="brand">
        <div class="brand-dot"></div>
        <h1>AI <span>Bot Arena</span></h1>
      </div>
      <div class="controls">
        <button id="btnStart" class="primary">Start Match</button>
        <button id="btnPause">Pause</button>
        <button class="speed-btn active" data-speed="1">1x</button>
        <button class="speed-btn" data-speed="2">2x</button>
        <button class="speed-btn" data-speed="4">4x</button>
        <button id="btnResetData">Reset Stats</button>
      </div>
    </header>

    <div class="grid">
      <!-- Left: Fighter Setup & Custom Tuner -->
      <div class="card">
        <div class="card-title">Bot Loadout &amp; Tuner</div>
        <div class="fighter-select">
          <div class="slot">
            <label for="botASelect">Bot 1 (Crimson)</label>
            <select id="botASelect"></select>
          </div>
          <div class="slot">
            <label for="botBSelect">Bot 2 (Cyan)</label>
            <select id="botBSelect"></select>
          </div>
        </div>

        <div class="stat-row">
          <div class="stat-header"><span>Custom Bot Name</span></div>
          <input type="text" id="customName" value="Valkyrie-X" maxlength="18" />
        </div>

        <div class="stat-row">
          <div class="stat-header"><span>Attack Power</span><strong id="valAtk">24</strong></div>
          <input type="range" id="statAtk" min="10" max="45" value="24" />
        </div>

        <div class="stat-row">
          <div class="stat-header"><span>Agility / Speed</span><strong id="valSpd">65</strong></div>
          <input type="range" id="statSpd" min="25" max="100" value="65" />
        </div>

        <div class="stat-row">
          <div class="stat-header"><span>Armor / Max HP</span><strong id="valHp">130</strong></div>
          <input type="range" id="statHp" min="80" max="220" value="130" />
        </div>

        <div class="stat-row">
          <div class="stat-header"><span>EMP Charge Rate</span><strong id="valEmp">50</strong></div>
          <input type="range" id="statEmp" min="15" max="100" value="50" />
        </div>

        <button id="btnSaveCustom" style="width: 100%; margin-top: 4px;">Apply Custom Bot</button>
      </div>

      <!-- Center: Live Arena -->
      <div class="card arena-wrap">
        <div class="hud">
          <div class="hud-bot">
            <div class="name" id="hudNameA" style="color: var(--crimson);">Reaper-01</div>
            <div class="hp-bar"><div class="hp-fill a" id="hudHpA"></div></div>
          </div>
          <div class="vs-badge" id="matchStatus">READY</div>
          <div class="hud-bot right">
            <div class="name" id="hudNameB" style="color: var(--cyan);">Spectre-9</div>
            <div class="hp-bar"><div class="hp-fill b" id="hudHpB"></div></div>
          </div>
        </div>

        <canvas id="arenaCanvas" width="800" height="500"></canvas>

        <div class="card-title" style="margin-bottom: 0;">Combat Telemetry Log</div>
        <div class="log-box" id="combatLog"></div>
      </div>

      <!-- Right: Leaderboard & Match History -->
      <div class="card">
        <div class="card-title">Leaderboard</div>
        <table>
          <thead>
            <tr>
              <th>Bot</th>
              <th>W</th>
              <th>L</th>
              <th>Win%</th>
            </tr>
          </thead>
          <tbody id="leaderboardBody"></tbody>
        </table>

        <div class="card-title">Recent Matches</div>
        <div class="history-list" id="historyList"></div>
      </div>
    </div>
  </div>

  <script>
    const STORAGE_KEY = "ai_bot_arena_data_v1";

    const PRESET_BOTS = [
      { id: "reaper", name: "Reaper-01", color: "#ff2a55", atk: 28, spd: 65, hp: 135, emp: 55, style: "aggressive" },
      { id: "spectre", name: "Spectre-9", color: "#00f0ff", atk: 22, spd: 88, hp: 115, emp: 70, style: "flanker" },
      { id: "titan", name: "Titan-MK4", color: "#ffb800", atk: 32, spd: 42, hp: 185, emp: 45, style: "bruiser" },
      { id: "pulse", name: "Pulse-V", color: "#b84dff", atk: 20, spd: 75, hp: 125, emp: 95, style: "emp_caster" }
    ];

    function loadStorage() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) return JSON.parse(raw);
      } catch (e) {}
      return {
        customBot: { id: "custom", name: "Valkyrie-X", color: "#19e68c", atk: 24, spd: 65, hp: 130, emp: 50, style: "tactical" },
        records: {},
        history: []
      };
    }

    let store = loadStorage();

    function saveStorage() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(store));
      } catch (e) {}
    }

    function getAllBots() {
      return [...PRESET_BOTS, store.customBot];
    }

    // DOM elements
    const canvas = document.getElementById("arenaCanvas");
    const ctx = canvas.getContext("2d");
    const botASelect = document.getElementById("botASelect");
    const botBSelect = document.getElementById("botBSelect");
    const combatLog = document.getElementById("combatLog");
    const leaderboardBody = document.getElementById("leaderboardBody");
    const historyList = document.getElementById("historyList");
    const matchStatus = document.getElementById("matchStatus");

    let speedMultiplier = 1;
    let paused = false;
    let matchActive = false;
    let bots = [];
    let projectiles = [];
    let pulses = [];
    let particles = [];

    function populateSelects() {
      const all = getAllBots();
      const prevA = botASelect.value || all[0].id;
      const prevB = botBSelect.value || all[1].id;

      botASelect.innerHTML = "";
      botBSelect.innerHTML = "";
      all.forEach((b) => {
        const optA = document.createElement("option");
        optA.value = b.id;
        optA.textContent = `${b.name} (${b.style})`;
        botASelect.appendChild(optA);

        const optB = document.createElement("option");
        optB.value = b.id;
        optB.textContent = `${b.name} (${b.style})`;
        botBSelect.appendChild(optB);
      });

      botASelect.value = all.some((b) => b.id === prevA) ? prevA : all[0].id;
      botBSelect.value = all.some((b) => b.id === prevB) ? prevB : all[1].id;
      syncHudNames();
    }

    function syncHudNames() {
      const all = getAllBots();
      const a = all.find((b) => b.id === botASelect.value) || all[0];
      const b = all.find((x) => x.id === botBSelect.value) || all[1];
      document.getElementById("hudNameA").textContent = a.name;
      document.getElementById("hudNameB").textContent = b.name;
      document.getElementById("hudHpA").style.width = "100%";
      document.getElementById("hudHpB").style.width = "100%";
    }

    function addLog(html) {
      const div = document.createElement("div");
      div.className = "log-entry";
      div.innerHTML = html;
      combatLog.prepend(div);
      if (combatLog.children.length > 60) {
        combatLog.removeChild(combatLog.lastChild);
      }
    }

    function createFighter(template, side) {
      const startX = side === 0 ? 150 : canvas.width - 150;
      const startY = canvas.height / 2 + (side === 0 ? -30 : 30);
      return {
        ...template,
        side,
        x: startX,
        y: startY,
        vx: 0,
        vy: 0,
        radius: 20,
        hp: template.hp,
        maxHp: template.hp,
        empCharge: 0,
        attackCooldown: 0.4 + Math.random() * 0.4,
        strafeDir: side === 0 ? 1 : -1,
        strafeTimer: 1.2,
        stunTimer: 0
      };
    }

    function startMatch() {
      const all = getAllBots();
      const tplA = all.find((b) => b.id === botASelect.value) || all[0];
      const tplB = all.find((b) => b.id === botBSelect.value) || all[1];

      bots = [createFighter(tplA, 0), createFighter(tplB, 1)];
      projectiles = [];
      pulses = [];
      particles = [];
      paused = false;
      matchActive = true;
      document.getElementById("btnPause").textContent = "Pause";
      matchStatus.textContent = "LIVE";
      combatLog.innerHTML = "";
      addLog(`Match started: <span class="tag-a">${tplA.name}</span> vs <span class="tag-b">${tplB.name}</span>`);
    }

    function spawnParticles(x, y, color, count = 12) {
      for (let i = 0; i < count; i++) {
        const angle = Math.random() * Math.PI * 2;
        const speed = 40 + Math.random() * 140;
        particles.push({
          x,
          y,
          vx: Math.cos(angle) * speed,
          vy: Math.sin(angle) * speed,
          life: 0.35 + Math.random() * 0.3,
          maxLife: 0.65,
          color
        });
      }
    }

    function recordResult(winner, loser) {
      matchActive = false;
      matchStatus.textContent = `${winner.name} WINS`;
      addLog(`<span class="win-pill">VICTORY:</span> ${winner.name} defeated ${loser.name}!`);

      if (!store.records[winner.name]) store.records[winner.name] = { w: 0, l: 0 };
      if (!store.records[loser.name]) store.records[loser.name] = { w: 0, l: 0 };
      store.records[winner.name].w += 1;
      store.records[loser.name].l += 1;

      store.history.unshift({
        winner: winner.name,
        loser: loser.name,
        time: new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" })
      });
      if (store.history.length > 20) store.history.pop();

      saveStorage();
      renderLeaderboard();
      renderHistory();
    }

    function updateSimulation(dt) {
      if (!matchActive || paused) return;

      const [a, b] = bots;
      if (!a || !b) return;

      for (let i = 0; i < bots.length; i++) {
        const self = bots[i];
        const enemy = bots[1 - i];
        const tagClass = self.side === 0 ? "tag-a" : "tag-b";

        if (self.stunTimer > 0) {
          self.stunTimer -= dt;
          continue;
        }

        const dx = enemy.x - self.x;
        const dy = enemy.y - self.y;
        const dist = Math.hypot(dx, dy) || 1;
        const nx = dx / dist;
        const ny = dy / dist;

        self.strafeTimer -= dt;
        if (self.strafeTimer <= 0) {
          self.strafeDir *= -1;
          self.strafeTimer = 0.8 + Math.random() * 1.1;
        }

        const moveSpeed = 75 + self.spd * 1.35;
        let desiredVx = 0;
        let desiredVy = 0;

        if (self.style === "bruiser") {
          desiredVx = nx * moveSpeed;
          desiredVy = ny * moveSpeed;
        } else if (self.style === "flanker") {
          const approach = dist > 140 ? 0.85 : -0.25;
          desiredVx = (nx * approach - ny * self.strafeDir * 0.85) * moveSpeed;
          desiredVy = (ny * approach + nx * self.strafeDir * 0.85) * moveSpeed;
        } else {
          const idealRange = 210;
          const push = dist > idealRange ? 0.7 : -0.35;
          desiredVx = (nx * push - ny * self.strafeDir * 0.65) * moveSpeed;
          desiredVy = (ny * push + nx * self.strafeDir * 0.65) * moveSpeed;
        }

        self.x += desiredVx * dt;
        self.y += desiredVy * dt;

        // Keep inside arena bounds
        const pad = self.radius + 14;
        self.x = Math.max(pad, Math.min(canvas.width - pad, self.x));
        self.y = Math.max(pad, Math.min(canvas.height - pad, self.y));

        // EMP charge & pulse scan
        self.empCharge += (12 + self.emp * 0.25) * dt;
        if (self.empCharge >= 100 && dist < 240) {
          self.empCharge = 0;
          enemy.stunTimer = 0.65;
          const empDmg = Math.round(self.atk * 0.55);
          enemy.hp = Math.max(0, enemy.hp - empDmg);
          pulses.push({ x: self.x, y: self.y, r: 10, maxR: 165, color: self.color });
          addLog(`<span class="tag-emp">EMP SCAN:</span> <span class="${tagClass}">${self.name}</span> shocked ${enemy.name} for ${empDmg} DMG!`);
        }

        // Standard attack
        self.attackCooldown -= dt;
        if (self.attackCooldown <= 0) {
          const cd = Math.max(0.32, 1.15 - self.spd * 0.0065);
          self.attackCooldown = cd;

          if (self.style === "bruiser" && dist < 72) {
            const dmg = Math.round(self.atk * (0.9 + Math.random() * 0.25));
            enemy.hp = Math.max(0, enemy.hp - dmg);
            spawnParticles(enemy.x, enemy.y, self.color, 10);
            addLog(`<span class="${tagClass}">${self.name}</span> slammed ${enemy.name} for ${dmg} DMG.`);
          } else {
            const projSpeed = 380 + self.spd * 2;
            projectiles.push({
              x: self.x + nx * (self.radius + 6),
              y: self.y + ny * (self.radius + 6),
              vx: nx * projSpeed,
              vy: ny * projSpeed,
              dmg: Math.round(self.atk * (0.85 + Math.random() * 0.25)),
              owner: self,
              target: enemy,
              color: self.color
            });
          }
        }
   
