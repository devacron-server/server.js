// Servidor multiplayer genérico do Devacron (Node.js + WebSocket)
// Funciona com qualquer engine que consiga abrir uma conexão WebSocket.

const http = require("http");
const { WebSocketServer } = require("ws");

const PORT = process.env.PORT || 8080;
const TICK_RATE = 20;          // envios de snapshot por segundo
const MAX_PLAYERS_PER_ROOM = 16;
const MAX_MESSAGE_BYTES = 2048;
const MAX_HP = 200;
// Tabela de armas (igual à do jogo): cd = tempo entre tiros (s), hb/hh = dano corpo/cabeça, pel = projéteis, spr = dispersão
const WP = [
  { cd: .3, hb: 22, hh: 44, pel: 1, spr: .01 }, { cd: .11, hb: 50, hh: 80, pel: 1, spr: .06 },
  { cd: .085, hb: 40, hh: 60, pel: 1, spr: .035 }, { cd: .55, hb: 50, hh: 200, pel: 1, spr: .012 },
  { cd: .85, hb: 60, hh: 100, pel: 8, spr: .11 }, { cd: 1.5, hb: 130, hh: 260, pel: 1, spr: 0 },
];
const ok3 = (a) => Array.isArray(a) && a.length === 3 && a.every((v) => Number.isFinite(v));
const SKINS = ["Beta Clássica", "Beta Tática", "Beta Premium"];

// rooms: Map<nomeDaSala, Map<idDoJogador, jogador>>
const rooms = new Map();
let nextId = 1;

// HTTP simples (serve para o Render/Railway checarem se o servidor está vivo)
const server = http.createServer((req, res) => {
  if (req.url === "/health") {
    res.writeHead(200, { "Content-Type": "application/json" });
    res.end(JSON.stringify({ ok: true, rooms: rooms.size }));
    return;
  }
  res.writeHead(200, { "Content-Type": "text/plain; charset=utf-8" });
  res.end("Servidor Devacron online");
});

const wss = new WebSocketServer({ server, maxPayload: MAX_MESSAGE_BYTES });

function send(ws, obj) {
  if (ws.readyState === ws.OPEN) ws.send(JSON.stringify(obj));
}

function broadcast(room, obj, exceptId = null) {
  const data = JSON.stringify(obj);
  for (const p of room.values()) {
    if (p.id !== exceptId && p.ws.readyState === p.ws.OPEN) p.ws.send(data);
  }
}

function num(v, fallback = 0) {
  return typeof v === "number" && Number.isFinite(v) ? v : fallback;
}

function publicInfo(p) {
  return {
    id: p.id, name: p.name, skin: p.skin,
    x: p.x, y: p.y, z: p.z, ry: p.ry, anim: p.anim,
  };
}

function leaveRoom(ws) {
  const p = ws.player;
  if (!p) return;
  const room = rooms.get(p.room);
  if (room) {
    room.delete(p.id);
    broadcast(room, { type: "player_left", id: p.id });
    if (room.size === 0) rooms.delete(p.room);
  }
  ws.player = null;
}

wss.on("connection", (ws) => {
  ws.isAlive = true;
  ws.player = null;
  ws.lastChat = 0;

  ws.on("pong", () => { ws.isAlive = true; });

  ws.on("message", (raw) => {
    let msg;
    try { msg = JSON.parse(raw.toString()); } catch { return; }
    if (!msg || typeof msg.type !== "string") return;

    // ---- ENTRAR NA SALA ----
    if (msg.type === "join") {
      if (ws.player) return;
      const roomName = String(msg.room || "publica").slice(0, 32);
      const room = rooms.get(roomName) || new Map();
      if (room.size >= MAX_PLAYERS_PER_ROOM) {
        return send(ws, { type: "error", message: "Sala cheia" });
      }
      const player = {
        id: nextId++,
        ws,
        room: roomName,
        name: String(msg.name || "Jogador").slice(0, 20),
        skin: SKINS.includes(msg.skin) ? msg.skin : SKINS[0],
        x: 0, y: 0, z: 0, ry: 0, anim: "idle", alive: true, hp: MAX_HP, lastDmg: 0, hasState: false,
      };
      room.set(player.id, player);
      rooms.set(roomName, room);
      ws.player = player;

      send(ws, {
        type: "welcome",
        id: player.id,
        room: roomName,
        players: [...room.values()].filter((p) => p.id !== player.id).map(publicInfo),
      });
      broadcast(room, { type: "player_joined", player: publicInfo(player) }, player.id);
      return;
    }

    const p = ws.player;
    if (!p) return; // precisa dar "join" antes

    // ---- ATUALIZAR POSIÇÃO / ANIMAÇÃO ----
    if (msg.type === "state") {
      // anti-teleporte: limita a distância que o jogador pode andar entre duas mensagens
      const nowS = Date.now(), dtS = Math.max(.02, Math.min(1, (nowS - (p.lastState || nowS)) / 1000));
      p.lastState = nowS;
      let nx = num(msg.x, p.x), ny = num(msg.y, p.y), nz = num(msg.z, p.z);
      if (p.hasState) {
        const dd = Math.hypot(nx - p.x, ny - p.y, nz - p.z), maxd = 45 * dtS + 2;
        if (dd > maxd) { const k = maxd / dd; nx = p.x + (nx - p.x) * k; ny = p.y + (ny - p.y) * k; nz = p.z + (nz - p.z) * k; }
      }
      p.hasState = true; p.x = nx; p.y = ny; p.z = nz;
      p.ry = num(msg.ry, p.ry);
      if (typeof msg.anim === "string") p.anim = msg.anim.slice(0, 24);
      if (p.alive && msg.alive === false) { p.alive = false; p.diedAt = Date.now(); } // quem morreu só volta pelo pedido "respawn"
      return;
    }

    // ---- TIRO: o servidor calcula se acertou, quanto de dano e quem morreu ----
    if (msg.type === "fire") {
      const now = Date.now(), w = WP[msg.w | 0];
      if (!w || !p.alive || now - (p.lastFire || 0) < w.cd * 800) return;
      const o = msg.o, d = msg.d;
      if (!ok3(o) || !ok3(d)) return;
      const len = Math.hypot(d[0], d[1], d[2]);
      if (len < .5 || len > 1.5) return;
      if (Math.hypot(o[0] - p.x, o[1] - (p.y + 1.4), o[2] - p.z) > 12) return; // origem precisa estar perto de onde o jogador está
      p.lastFire = now;
      const room = rooms.get(p.room);
      if (!room) return;
      const dx = d[0] / len, dy = d[1] / len, dz = d[2] / len, range = (msg.w | 0) === 5 ? 110 : 70;
      let best = null;
      for (const v of room.values()) {
        if (v.id === p.id || !v.alive) continue;
        const tt = (v.x - o[0]) * dx + (v.y + 1.1 - o[1]) * dy + (v.z - o[2]) * dz;
        if (tt < 0 || tt > range) continue;
        const px = o[0] + dx * tt, py = o[1] + dy * tt, pz = o[2] + dz * tt;
        if (Math.hypot(px - v.x, py - (v.y + 1.1), pz - v.z) > 1 + w.spr * tt * .5) continue;
        if (!best || tt < best.tt) best = { v, tt, head: py > v.y + 1.6 };
      }
      if (!best) return;
      let dmg = best.head ? w.hh : w.hb;
      if (w.pel > 1) dmg *= Math.max(.25, 1 - best.tt / range); // escopeta perde força com a distância
      dmg = Math.round(dmg);
      const v = best.v;
      v.hp -= dmg; v.lastDmg = now;
      send(v.ws, { type: "damage", from: p.id, name: p.name, dmg });
      send(ws, { type: "hitconf", head: best.head, dmg, target: v.id });
      if (v.hp <= 0 && v.alive) {
        v.alive = false; v.diedAt = now;
        send(v.ws, { type: "dead", killer: p.id });
        broadcast(room, { type: "kill", killer: p.id, killerName: p.name, victim: v.id, victimName: v.name });
      }
      return;
    }

    // ---- NOVA RODADA / RENASCER (o jogo reposiciona o jogador no início de cada rodada) ----
    if (msg.type === "respawn") {
      const now = Date.now();
      if (now - (p.lastRespawn || 0) < 3000) return;
      const hp = Math.min(MAX_HP, Math.max(50, num(msg.hp, 100)));
      if (!p.alive) {
        if (now - (p.diedAt || 0) < 1500) return; // precisa ter ficado morto um tempo
        p.alive = true; p.hp = hp;
      } else if (hp < p.hp) p.hp = hp; // vivo só pode ter a vida reduzida, nunca aumentada
      p.lastRespawn = now; p.lastDmg = now; p.hasState = false; // aceita a nova posição de nascimento
      return;
    }

    // ---- KIT MÉDICO (no máximo 1 a cada 2 segundos) ----
    if (msg.type === "heal") {
      const now = Date.now();
      if (now - (p.lastHeal || 0) < 2000 || !p.alive) return;
      p.lastHeal = now; p.hp = Math.min(MAX_HP, p.hp + 50);
      return;
    }

    // ---- RASTRO DE TIRO e ITEM PEGO: só repassa para os outros da sala ----
    if (msg.type === "shot" || msg.type === "pick") {
      const now = Date.now();
      ws.evLog = (ws.evLog || []).filter((t) => now - t < 1000);
      if (ws.evLog.length >= 40) return;
      ws.evLog.push(now);
      const room = rooms.get(p.room);
      if (!room) return;
      if (msg.type === "pick") {
        if (typeof msg.k !== "string" || msg.k.length > 40) return;
        return broadcast(room, { type: "pick", k: msg.k }, p.id);
      }
      const ok = (a) => Array.isArray(a) && a.length === 3 && a.every((v) => Number.isFinite(v));
      if (!ok(msg.f) || !ok(msg.t)) return;
      return broadcast(room, { type: "shot", f: msg.f, t: msg.t, c: Number.isFinite(msg.c) ? msg.c : 0 }, p.id);
    }

    // ---- TROCAR SKIN ----
    if (msg.type === "skin" && SKINS.includes(msg.skin)) {
      p.skin = msg.skin;
      const room = rooms.get(p.room);
      if (room) broadcast(room, { type: "skin", id: p.id, skin: p.skin });
      return;
    }

    // ---- CHAT (1 mensagem por segundo no máximo) ----
    if (msg.type === "chat") {
      const now = Date.now();
      if (now - ws.lastChat < 1000) return;
      ws.lastChat = now;
      const text = String(msg.text || "").slice(0, 200).trim();
      if (!text) return;
      const room = rooms.get(p.room);
      if (room) broadcast(room, { type: "chat", id: p.id, name: p.name, text });
    }
  });

  ws.on("close", () => leaveRoom(ws));
  ws.on("error", () => leaveRoom(ws));
});

// Envia a posição de todos para todos, várias vezes por segundo
setInterval(() => {
  const nowR = Date.now();
  for (const room of rooms.values()) {
    for (const q of room.values()) if (q.alive && q.hp < MAX_HP && nowR - q.lastDmg > 6000) q.hp = Math.min(MAX_HP, q.hp + 2 / TICK_RATE);
    const players = [...room.values()].map((p) => ({
      id: p.id, x: p.x, y: p.y, z: p.z, ry: p.ry, anim: p.anim, alive: p.alive,
    }));
    broadcast(room, { type: "snapshot", players });
  }
}, 1000 / TICK_RATE);

// Derruba conexões "mortas" a cada 30 segundos
setInterval(() => {
  for (const ws of wss.clients) {
    if (!ws.isAlive) { ws.terminate(); continue; }
    ws.isAlive = false;
    ws.ping();
  }
}, 30000);

server.listen(PORT, () => console.log(`Servidor Devacron rodando na porta ${PORT}`));
