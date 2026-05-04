[puente-app.html](https://github.com/user-attachments/files/27378906/puente-app.html)
# PUENTE-
PARA PAREJAS 
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Puente 🌉 — Comunicación de pareja</title>
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  :root {
    --bg: #f5f4f0;
    --surface: #ffffff;
    --surface2: #f0eeea;
    --border: rgba(0,0,0,0.12);
    --border2: rgba(0,0,0,0.22);
    --text: #1a1a18;
    --text2: #6b6a66;
    --text3: #a09f9b;
    --info-bg: #e6f1fb;
    --info-border: rgba(55,138,221,0.3);
    --info-text: #0c447c;
    --radius: 12px;
    --radius-sm: 8px;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #1c1c1a; --surface: #252522; --surface2: #2e2e2b;
      --border: rgba(255,255,255,0.1); --border2: rgba(255,255,255,0.2);
      --text: #f0efe9; --text2: #9b9a96; --text3: #6b6a66;
      --info-bg: #0c2340; --info-border: rgba(55,138,221,0.25); --info-text: #85b7eb;
    }
  }
  body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; background: var(--bg); color: var(--text); min-height: 100vh; display: flex; flex-direction: column; }
  #app { display: flex; flex-direction: column; flex: 1; max-width: 480px; margin: 0 auto; width: 100%; min-height: 100vh; }

  /* LOBBY */
  #screen-lobby { display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 1.25rem; padding: 2rem 1.25rem; flex: 1; }
  .logo-area { text-align: center; }
  .logo-area .emoji { font-size: 40px; }
  .logo-area h1 { font-size: 24px; font-weight: 600; margin-top: 6px; }
  .logo-area p { font-size: 14px; color: var(--text2); margin-top: 6px; max-width: 300px; line-height: 1.6; }
  .card { background: var(--surface); border: 0.5px solid var(--border); border-radius: var(--radius); padding: 1.5rem; width: 100%; display: flex; flex-direction: column; gap: 1rem; }
  .field label { font-size: 13px; color: var(--text2); display: block; margin-bottom: 5px; }
  input[type=text] { width: 100%; border: 0.5px solid var(--border2); border-radius: var(--radius-sm); padding: 10px 12px; font-size: 15px; font-family: inherit; background: var(--surface2); color: var(--text); outline: none; transition: border-color 0.15s; }
  input[type=text]:focus { border-color: var(--text3); }
  .color-pick { display: flex; gap: 8px; flex-wrap: wrap; }
  .color-dot { width: 28px; height: 28px; border-radius: 50%; cursor: pointer; border: 2.5px solid transparent; transition: border-color 0.15s; }
  .color-dot.selected { border-color: var(--text); }
  .divider { display: flex; align-items: center; gap: 10px; color: var(--text3); font-size: 12px; }
  .divider::before, .divider::after { content: ''; flex: 1; height: 0.5px; background: var(--border); }
  .btn-primary { width: 100%; background: var(--text); color: var(--bg); border: none; border-radius: var(--radius-sm); padding: 12px; font-size: 14px; font-weight: 500; cursor: pointer; font-family: inherit; transition: opacity 0.15s; }
  .btn-primary:disabled { opacity: 0.4; cursor: not-allowed; }
  .btn-secondary { width: 100%; background: var(--surface2); color: var(--text2); border: 0.5px solid var(--border); border-radius: var(--radius-sm); padding: 12px; font-size: 14px; cursor: pointer; font-family: inherit; }
  .room-code-box { background: var(--surface2); border: 0.5px solid var(--border); border-radius: var(--radius-sm); padding: 16px; text-align: center; }
  .room-code-box .code { font-size: 32px; font-weight: 600; letter-spacing: 0.15em; font-family: 'Courier New', monospace; }
  .room-code-box .hint { font-size: 13px; color: var(--text2); margin-top: 5px; }
  .waiting-badge { display: inline-flex; align-items: center; gap: 7px; background: #faeeda; border: 0.5px solid #f0c060; border-radius: 999px; padding: 6px 14px; font-size: 13px; color: #7a5010; }
  .dot-pulse { width: 7px; height: 7px; border-radius: 50%; background: currentColor; animation: pulse 1.2s infinite; }
  @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.25} }

  /* MAIN */
  #screen-main { display: none; flex-direction: column; flex: 1; overflow: hidden; }
  #top-bar { display: flex; align-items: center; justify-content: space-between; padding: 12px 16px; border-bottom: 0.5px solid var(--border); background: var(--surface); flex-shrink: 0; }
  #top-bar .brand { font-size: 16px; font-weight: 600; }
  #top-bar .room-pill { font-size: 12px; color: var(--text2); background: var(--surface2); border: 0.5px solid var(--border); border-radius: 999px; padding: 4px 12px; font-family: monospace; letter-spacing: 0.06em; }
  .online-status { display: flex; align-items: center; gap: 5px; font-size: 12px; color: var(--text2); }
  .online-dot { width: 7px; height: 7px; border-radius: 50%; background: #888; transition: background 0.3s; }
  .online-dot.active { background: #1D9E75; }

  #chat-area { flex: 1; overflow-y: auto; padding: 14px 14px 6px; display: flex; flex-direction: column; gap: 10px; }
  .empty-state { text-align: center; color: var(--text3); font-size: 14px; margin: auto; line-height: 1.8; }
  .msg-wrap { display: flex; flex-direction: column; gap: 3px; max-width: 82%; }
  .msg-wrap.mine { align-self: flex-end; align-items: flex-end; }
  .msg-wrap.theirs { align-self: flex-start; align-items: flex-start; }
  .msg-name { font-size: 11px; color: var(--text3); padding: 0 5px; }
  .bubble { padding: 10px 14px; border-radius: var(--radius); font-size: 15px; line-height: 1.55; border: 0.5px solid var(--border); }
  .mine .bubble { background: var(--surface); border-bottom-right-radius: 4px; }
  .theirs .bubble { background: var(--surface2); border-bottom-left-radius: 4px; }
  .insight-card { background: var(--info-bg); border: 0.5px solid var(--info-border); border-radius: var(--radius); padding: 11px 14px; font-size: 13px; color: var(--info-text); line-height: 1.55; align-self: stretch; }
  .insight-card strong { font-weight: 600; }

  #compose-wrap { padding: 10px 14px 16px; border-top: 0.5px solid var(--border); background: var(--surface); flex-shrink: 0; }
  .compose-who { font-size: 12px; color: var(--text2); margin-bottom: 6px; }
  textarea#compose-input { width: 100%; border: 0.5px solid var(--border2); border-radius: var(--radius-sm); padding: 10px 12px; font-size: 15px; font-family: inherit; resize: none; min-height: 72px; background: var(--surface2); color: var(--text); outline: none; }
  textarea#compose-input:focus { border-color: var(--text3); }
  textarea#compose-input:disabled { opacity: 0.45; }
  .compose-footer { display: flex; justify-content: space-between; align-items: center; margin-top: 8px; }
  .turn-hint { font-size: 12px; color: var(--text3); }
  #btn-analyze { background: var(--text); color: var(--bg); border: none; border-radius: var(--radius-sm); padding: 9px 18px; font-size: 13px; font-weight: 500; cursor: pointer; font-family: inherit; }
  #btn-analyze:disabled { opacity: 0.4; cursor: not-allowed; }

  /* REVIEW */
  #screen-review { display: none; flex-direction: column; flex: 1; overflow-y: auto; padding: 16px; gap: 16px; }
  .sec-label { font-size: 11px; font-weight: 600; color: var(--text2); text-transform: uppercase; letter-spacing: 0.07em; margin-bottom: 6px; }
  .original-box { background: var(--surface2); border: 0.5px solid var(--border); border-radius: var(--radius-sm); padding: 12px; font-size: 14px; color: var(--text2); line-height: 1.55; }
  .sug-card { background: var(--surface); border: 0.5px solid var(--border); border-radius: var(--radius); padding: 13px; cursor: pointer; margin-bottom: 9px; transition: border-color 0.15s; }
  .sug-card.selected { border-color: var(--text3); border-width: 1.5px; }
  .sug-text { font-size: 15px; color: var(--text); line-height: 1.55; margin-bottom: 7px; }
  .sug-why { font-size: 13px; color: var(--text2); line-height: 1.45; }
  .analysis-box { background: var(--info-bg); border: 0.5px solid var(--info-border); border-radius: var(--radius); padding: 14px; font-size: 14px; color: var(--info-text); line-height: 1.65; }
  .review-btns { display: flex; gap: 10px; padding-bottom: 2rem; }
  .review-btns .btn-back { flex: 1; background: var(--surface2); border: 0.5px solid var(--border); border-radius: var(--radius-sm); padding: 11px; font-size: 14px; cursor: pointer; color: var(--text2); font-family: inherit; }
  .review-btns .btn-send { flex: 2; background: var(--text); color: var(--bg); border: none; border-radius: var(--radius-sm); padding: 11px; font-size: 14px; font-weight: 500; cursor: pointer; font-family: inherit; }
</style>
</head>
<body>
<div id="app">

<!-- LOBBY -->
<div id="screen-lobby">
  <div class="logo-area">
    <div class="emoji">🌉</div>
    <h1>Puente</h1>
    <p>Intermediario de comunicación de pareja con inteligencia emocional.</p>
  </div>

  <div class="card" id="lobby-form">
    <div class="field">
      <label>Tu nombre</label>
      <input type="text" id="lobby-name" placeholder="Ej: Ana" />
    </div>
    <div class="field">
      <label>Tu color</label>
      <div class="color-pick" id="lobby-colors">
        <div class="color-dot selected" data-color="#1D9E75" style="background:#1D9E75;"></div>
        <div class="color-dot" data-color="#7F77DD" style="background:#7F77DD;"></div>
        <div class="color-dot" data-color="#D85A30" style="background:#D85A30;"></div>
        <div class="color-dot" data-color="#378ADD" style="background:#378ADD;"></div>
        <div class="color-dot" data-color="#D4537E" style="background:#D4537E;"></div>
      </div>
    </div>
    <button class="btn-primary" id="btn-create">Crear sala nueva →</button>
    <div class="divider">o únete a una sala existente</div>
    <div class="field">
      <label>Código de sala (6 letras)</label>
      <input type="text" id="join-code" placeholder="Ej: AMOR42" maxlength="6" style="text-transform:uppercase;font-family:monospace;letter-spacing:0.1em;" />
    </div>
    <button class="btn-secondary" id="btn-join">Unirse a sala →</button>
  </div>

  <div id="waiting-block" style="display:none;width:100%;display:none;flex-direction:column;align-items:center;gap:14px;">
    <div class="room-code-box" style="width:100%;">
      <div class="code" id="display-code">——</div>
      <div class="hint">Comparte este código con tu pareja para que se una</div>
    </div>
    <div class="waiting-badge">
      <div class="dot-pulse"></div>
      Esperando que tu pareja se una...
    </div>
    <button class="btn-secondary" id="btn-cancel">← Cancelar</button>
  </div>
</div>

<!-- MAIN CHAT -->
<div id="screen-main">
  <div id="top-bar">
    <span class="brand">Puente 🌉</span>
    <span class="room-pill" id="top-room-code">——</span>
    <div class="online-status">
      <div class="online-dot" id="online-dot"></div>
      <span id="online-label">conectando...</span>
    </div>
  </div>
  <div id="chat-area">
    <div class="empty-state">¡Los dos están conectados! 🎉<br>El creador de la sala escribe primero.</div>
  </div>
  <div id="compose-wrap">
    <div class="compose-who" id="compose-label">Tu mensaje</div>
    <textarea id="compose-input" placeholder="Escribe lo que sientes, sin filtros..."></textarea>
    <div class="compose-footer">
      <span class="turn-hint" id="turn-hint"></span>
      <button id="btn-analyze">Analizar con IA →</button>
    </div>
  </div>
</div>

<!-- REVIEW -->
<div id="screen-review"></div>

</div>

<!-- Firebase -->
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-database-compat.js"></script>

<script>
// ============================================================
// IMPORTANTE: Para usar esto con dos dispositivos reales,
// necesitas crear un proyecto gratuito en Firebase Console:
// 1. Ve a https://console.firebase.google.com
// 2. Crea un proyecto nuevo
// 3. Activa Realtime Database en modo "test"
// 4. Copia tu config aquí abajo (reemplaza los valores)
// ============================================================
const FIREBASE_CONFIG = {
  apiKey: "TU_API_KEY",
  authDomain: "TU_PROYECTO.firebaseapp.com",
  databaseURL: "https://TU_PROYECTO-default-rtdb.firebaseio.com",
  projectId: "TU_PROYECTO",
};

// ============================================================
// MODO LOCAL: Si no tienes Firebase configurado, la app
// funciona en modo simulación (mismo dispositivo / misma pestaña).
// ============================================================

let firebaseOk = false;
let db = null;

try {
  if (!FIREBASE_CONFIG.apiKey.includes('TU_')) {
    firebase.initializeApp(FIREBASE_CONFIG);
    db = firebase.database();
    firebaseOk = true;
  }
} catch(e) {}

// ---- LOCAL STORE (fallback) ----
const localStore = {};
const localSubs = {};

function localSet(path, val) {
  const parts = path.split('/').filter(Boolean);
  let o = localStore;
  for (let i = 0; i < parts.length - 1; i++) { if (!o[parts[i]]) o[parts[i]] = {}; o = o[parts[i]]; }
  o[parts[parts.length-1]] = val;
  notifyLocal(path, val);
}
function localGet(path) {
  const parts = path.split('/').filter(Boolean);
  let o = localStore;
  for (const p of parts) { if (o == null) return null; o = o[p]; }
  return o ?? null;
}
function localPush(path, val) {
  const key = 'k' + Date.now() + Math.random().toString(36).substr(2,4);
  localSet(path + '/' + key, val);
  return key;
}
function notifyLocal(path, val) {
  Object.keys(localSubs).forEach(k => {
    if (path.startsWith(k) || k.startsWith(path)) {
      localSubs[k].forEach(cb => cb({ val: () => localGet(k), key: path.split('/').pop() }));
    }
  });
}
function localOn(path, event, cb) {
  if (!localSubs[path]) localSubs[path] = [];
  localSubs[path].push(cb);
  const val = localGet(path);
  if (val !== null) setTimeout(() => cb({ val: () => val }), 0);
}

// ---- DB WRAPPERS ----
function dbSet(path, val) {
  if (firebaseOk) return db.ref(path).set(val);
  localSet(path, val); return Promise.resolve();
}
function dbUpdate(path, val) {
  if (firebaseOk) return db.ref(path).update(val);
  const ex = localGet(path) || {};
  localSet(path, {...ex, ...val}); return Promise.resolve();
}
function dbPush(path, val) {
  if (firebaseOk) { const r = db.ref(path).push(); r.set(val); return r.key; }
  return localPush(path, val);
}
function dbOn(path, event, cb) {
  if (firebaseOk) { db.ref(path).on(event, snap => cb(snap)); return; }
  localOn(path, event, cb);
}
function dbGet(path) {
  if (firebaseOk) return db.ref(path).get().then(s => s.val());
  return Promise.resolve(localGet(path));
}

// ---- STATE ----
let myId = 'u_' + Math.random().toString(36).substr(2,9);
let myName = '', myColor = '#1D9E75';
let roomCode = '', isCreator = false;
let partnerName = '', partnerColor = '', partnerId = '';
let currentTurnId = '';
let messages = [];
let reviewData = null, selectedSug = 0;
let seenMsgKeys = new Set();

const $ = id => document.getElementById(id);

// ---- COLOR PICKER ----
$('lobby-colors').addEventListener('click', e => {
  const d = e.target.closest('.color-dot'); if (!d) return;
  document.querySelectorAll('#lobby-colors .color-dot').forEach(x => x.classList.remove('selected'));
  d.classList.add('selected');
  myColor = d.dataset.color;
});

function genCode() {
  const c = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
  return Array.from({length:6}, () => c[Math.floor(Math.random()*c.length)]).join('');
}

// ---- CREATE ----
$('btn-create').addEventListener('click', async () => {
  myName = $('lobby-name').value.trim() || 'Persona A';
  roomCode = genCode();
  isCreator = true;
  await dbSet(`rooms/${roomCode}`, {
    creator: { id: myId, name: myName, color: myColor, online: true },
    turn: myId,
    ts: Date.now()
  });
  $('lobby-form').style.display = 'none';
  $('display-code').textContent = roomCode;
  $('waiting-block').style.display = 'flex';
  watchJoiner();
});

$('btn-cancel').addEventListener('click', () => {
  $('waiting-block').style.display = 'none';
  $('lobby-form').style.display = 'flex';
});

function watchJoiner() {
  dbOn(`rooms/${roomCode}/joiner`, 'value', snap => {
    const d = snap.val(); if (!d) return;
    partnerName = d.name; partnerColor = d.color; partnerId = d.id;
    currentTurnId = myId;
    enterChat();
  });
}

// ---- JOIN ----
$('btn-join').addEventListener('click', async () => {
  myName = $('lobby-name').value.trim() || 'Persona B';
  const code = $('join-code').value.trim().toUpperCase();
  if (!code || code.length < 4) { alert('Ingresa un código válido.'); return; }
  roomCode = code;
  isCreator = false;

  const roomData = await dbGet(`rooms/${roomCode}`);
  if (!roomData) { alert('Sala no encontrada. Verifica el código.'); return; }
  if (!roomData.creator) { alert('Sala inválida.'); return; }

  partnerName = roomData.creator.name;
  partnerColor = roomData.creator.color;
  partnerId = roomData.creator.id;
  currentTurnId = roomData.turn;

  await dbUpdate(`rooms/${roomCode}`, {
    joiner: { id: myId, name: myName, color: myColor, online: true }
  });

  enterChat();
});

// ---- ENTER CHAT ----
function enterChat() {
  $('screen-lobby').style.display = 'none';
  $('screen-main').style.display = 'flex';
  $('top-room-code').textContent = roomCode;

  dbOn(`rooms/${roomCode}/turn`, 'value', snap => {
    currentTurnId = snap.val();
    updateTurnUI();
  });

  const partnerKey = isCreator ? 'joiner' : 'creator';
  dbOn(`rooms/${roomCode}/${partnerKey}/online`, 'value', snap => {
    const online = !!snap.val();
    $('online-dot').classList.toggle('active', online);
    $('online-label').textContent = online ? `${partnerName} en línea` : `${partnerName} desconectado`;
  });

  dbSet(`rooms/${roomCode}/${isCreator ? 'creator' : 'joiner'}/online`, true);

  dbOn(`rooms/${roomCode}/messages`, 'child_added', snap => {
    if (seenMsgKeys.has(snap.key)) return;
    seenMsgKeys.add(snap.key);
    const msg = snap.val();
    if (msg) { messages.push({...msg, key: snap.key}); renderChat(); }
  });

  updateTurnUI();
}

function isMyTurn() { return currentTurnId === myId; }

function updateTurnUI() {
  const mine = isMyTurn();
  $('compose-input').disabled = !mine;
  $('btn-analyze').disabled = !mine;
  $('turn-hint').textContent = mine ? '' : `Esperando respuesta de ${partnerName}...`;
  $('compose-label').textContent = mine ? `Tu turno, ${myName}` : `Turno de ${partnerName}`;
  $('compose-input').placeholder = mine
    ? 'Escribe lo que sientes, sin filtros. Puente te ayudará a expresarlo mejor.'
    : `Esperando que ${partnerName} responda...`;
}

function renderChat() {
  const area = $('chat-area');
  area.innerHTML = '';
  if (!messages.length) {
    area.innerHTML = '<div class="empty-state">¡Los dos están conectados! 🎉<br>El creador de la sala escribe primero.</div>';
    return;
  }
  messages.forEach(m => {
    const mine = m.senderId === myId;
    const wrap = document.createElement('div');
    wrap.className = 'msg-wrap ' + (mine ? 'mine' : 'theirs');
    wrap.innerHTML = `<div class="msg-name">${m.senderName}</div><div class="bubble" style="border-color:${m.color}55;">${m.text}</div>`;
    area.appendChild(wrap);
    if (!mine && m.insight) {
      const banner = document.createElement('div');
      banner.className = 'insight-card';
      banner.innerHTML = `<strong>Antes de responder...</strong><br><br>${m.insight}`;
      area.appendChild(banner);
    }
  });
  area.scrollTop = area.scrollHeight;
}

// ---- ANALYZE ----
$('btn-analyze').addEventListener('click', async () => {
  const text = $('compose-input').value.trim();
  if (!text) return;
  $('btn-analyze').disabled = true;
  $('btn-analyze').textContent = 'Analizando...';

  const lastMsgs = messages.slice(-4).map(m => `${m.senderName}: "${m.text}"`).join('\n');

  const prompt = `Eres un psicólogo de pareja experto en comunicación no violenta y terapia de pareja. Estás ayudando a ${myName} a comunicarse mejor con ${partnerName}.

Contexto reciente de la conversación:
${lastMsgs || '(primer mensaje de la conversación)'}

Lo que ${myName} quiere decir (sin filtros):
"${text}"

Responde ÚNICAMENTE con JSON válido, sin markdown ni texto adicional:
{
  "suggestions": [
    {"text": "versión empática 1 del mensaje", "why": "por qué esta versión comunica mejor lo que ${myName} quiere expresar"},
    {"text": "versión empática 2 del mensaje", "why": "enfoque alternativo con diferente ángulo emocional"},
    {"text": "versión empática 3 del mensaje", "why": "tercera opción desde un ángulo diferente"}
  ],
  "analysis": "análisis psicológico profundo en 3-4 oraciones: qué emociones hay detrás de este mensaje, qué necesita realmente comunicar ${myName}, y un consejo concreto de terapeuta de pareja sobre cómo abordar esto para fortalecer la relación",
  "insight_for_receiver": "2-3 oraciones para ${partnerName}: qué puede entender sobre el estado emocional de ${myName} al leer este mensaje, y cómo escuchar y responder desde la empatía de forma constructiva"
}`;

  try {
    const res = await fetch('https://api.anthropic.com/v1/messages', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        model: 'claude-sonnet-4-20250514',
        max_tokens: 1200,
        messages: [{ role: 'user', content: prompt }]
      })
    });
    const data = await res.json();
    const raw = data.content.map(c => c.text || '').join('');
    const clean = raw.replace(/```json|```/g, '').trim();
    reviewData = { original: text, ...JSON.parse(clean) };
    selectedSug = 0;
    showReview();
  } catch(e) {
    alert('Error al conectar con la IA. Verifica tu conexión.');
    console.error(e);
  }

  $('btn-analyze').disabled = false;
  $('btn-analyze').textContent = 'Analizar con IA →';
});

function showReview() {
  $('screen-main').style.display = 'none';
  const r = $('screen-review');
  r.style.display = 'flex';
  const d = reviewData;
  r.innerHTML = `
    <p style="font-size:13px;color:var(--text2);">Sugerencias para <strong>${myName}</strong></p>
    <div>
      <div class="sec-label">Lo que escribiste</div>
      <div class="original-box">${d.original}</div>
    </div>
    <div>
      <div class="sec-label">Elige cómo decirlo</div>
      ${d.suggestions.map((s,i) => `
        <div class="sug-card ${i===0?'selected':''}" data-idx="${i}" onclick="selSug(${i})">
          <div class="sug-text">${s.text}</div>
          <div class="sug-why">💡 ${s.why}</div>
        </div>`).join('')}
    </div>
    <div>
      <div class="sec-label">Análisis psicológico</div>
      <div class="analysis-box">${d.analysis}</div>
    </div>
    <div class="review-btns">
      <button class="btn-back" onclick="backToChat()">← Editar</button>
      <button class="btn-send" onclick="sendMsg()">Enviar mensaje →</button>
    </div>
  `;
}

window.selSug = function(i) {
  selectedSug = i;
  document.querySelectorAll('.sug-card').forEach((c,j) => c.classList.toggle('selected', i===j));
};

window.backToChat = function() {
  $('screen-review').style.display = 'none';
  $('screen-main').style.display = 'flex';
};

window.sendMsg = async function() {
  const sug = reviewData.suggestions[selectedSug];
  const msgData = {
    senderId: myId,
    senderName: myName,
    color: myColor,
    text: sug.text,
    insight: reviewData.insight_for_receiver,
    ts: Date.now()
  };

  dbPush(`rooms/${roomCode}/messages`, msgData);

  // Pass turn to partner
  const partnerKey = isCreator ? 'joiner' : 'creator';
  const partnerData = await dbGet(`rooms/${roomCode}/${partnerKey}`);
  const nextId = partnerData?.id || partnerId;
  await dbSet(`rooms/${roomCode}/turn`, nextId);

  $('compose-input').value = '';
  reviewData = null;
  $('screen-review').style.display = 'none';
  $('screen-main').style.display = 'flex';
};
</script>
</body>
</html>
