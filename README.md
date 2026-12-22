#index.html
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<title>Красная Гвардия: Полководец — 3D Игра в стиле Roblox</title>
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@500;600;700;800;900&display=swap');
​{ box-sizing: border-box; user-select: none; -webkit-user-select: none; touch-action: manipulation; }
html, body {
margin: 0; padding: 0; width: 100vw; height: 100vh; height: 100dvh; overflow: hidden;
font-family: 'Inter', system-ui, -apple-system, sans-serif;
background: #1b2230;
}
#game-canvas { position: fixed; inset: 0; width: 100%; height: 100%; display: block; z-index: 0; }
​.roblox-panel {
background: rgba(20, 24, 34, 0.86);
backdrop-filter: blur(10px);
-webkit-backdrop-filter: blur(10px);
border: 2px solid rgba(255, 255, 255, 0.14);
box-shadow: 0 10px 30px rgba(0,0,0,0.45);
}
.roblox-btn {
transition: transform 0.1s ease, filter 0.12s ease, box-shadow 0.12s ease;
box-shadow: 0 4px 0 rgba(0,0,0,0.35);
}
.roblox-btn:hover:not(:disabled) { filter: brightness(1.08); transform: translateY(-1px); }
.roblox-btn:active:not(:disabled) { transform: translateY(3px); box-shadow: 0 1px 0 rgba(0,0,0,0.35); }
.roblox-btn:disabled { opacity: 0.45; cursor: not-allowed; }
​.btn-green { background: linear-gradient(180deg, #22c55e, #15803d); color: #fff; }
.btn-red { background: linear-gradient(180deg, #ef4444, #b91c1c); color: #fff; }
.btn-gold { background: linear-gradient(180deg, #facc15, #ca8a04); color: #1e1b08; }
.btn-blue { background: linear-gradient(180deg, #3b82f6, #1d4ed8); color: #fff; }
.btn-dark { background: rgba(30, 36, 48, 0.92); color: #fff; border: 1px solid rgba(255,255,255,0.2); }
​.mode-card {
transition: transform 0.18s ease, border-color 0.18s ease, box-shadow 0.18s ease;
}
.mode-card:hover {
transform: translateY(-4px) scale(1.015);
border-color: #facc15;
box-shadow: 0 14px 32px rgba(250, 204, 21, 0.25);
}
​.cd-ring {
position: absolute; inset: 0; border-radius: 9999px;
background: rgba(0,0,0,0.62); color: #fde047;
display: flex; align-items: center; justify-content: center;
font-weight: 800; font-size: 0.85rem;
}
​#joystick-base {
width: 112px; height: 112px; border-radius: 9999px;
background: rgba(255,255,255,0.16);
border: 2px solid rgba(255,255,255,0.38);
position: relative;
touch-action: none;
}
#joystick-knob {
width: 48px; height: 48px; border-radius: 9999px;
background: radial-gradient(circle at 35% 35%, #fef08a, #d97706);
border: 2px solid #fff;
position: absolute; left: 50%; top: 50%;
transform: translate(-50%, -50%);
pointer-events: none;
box-shadow: 0 4px 12px rgba(0,0,0,0.4);
}
​@keyframes toastPop {
0% { opacity: 0; transform: translate(-50%, -12px) scale(0.92); }
14% { opacity: 1; transform: translate(-50%, 0) scale(1); }
85% { opacity: 1; transform: translate(-50%, 0) scale(1); }
100% { opacity: 0; transform: translate(-50%, -10px) scale(0.95); }
}
.toast-anim { animation: toastPop 2.4s ease forwards; }
​@keyframes pulseGlow {
0%, 100% { box-shadow: 0 0 0 0 rgba(250, 204, 21, 0.55); }
50% { box-shadow: 0 0 0 10px rgba(250, 204, 21, 0); }
}
.pulse-gold { animation: pulseGlow 2s infinite; }
​/* Floating scrollbar for modals */
.nice-scroll::-webkit-scrollbar { width: 6px; }
.nice-scroll::-webkit-scrollbar-track { background: rgba(255,255,255,0.05); border-radius: 4px; }
.nice-scroll::-webkit-scrollbar-thumb { background: rgba(250,204,21,0.45); border-radius: 4px; }
</style>
</head>
<body class="text-white select-none">
​<canvas id="game-canvas"></canvas>
​<!-- Toast Notification -->
<div id="toast-box" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 pointer-events-none flex flex-col items-center gap-2"></div>
​<!-- Top Roblox Bar (Always visible when playing or in lobby) -->
<header id="top-bar" class="fixed top-0 left-0 right-0 z-30 flex items-center justify-between gap-2 px-2.5 sm:px-4 py-2 pointer-events-none">
<!-- Left: Player Profile & Currencies -->
<div class="flex items-center gap-2 pointer-events-auto flex-wrap">
<button id="btn-home" title="В лобби" class="roblox-panel flex items-center gap-2 rounded-full pl-1 pr-3 py-1 hover:border-yellow-400 transition">
<img src="commander_avatar.jpg" alt="Полководец" class="w-8 h-8 rounded-full object-cover object-top border-2 border-yellow-400" />
<div class="text-left leading-tight hidden sm:block">
<div id="hud-name" class="text-xs font-extrabold text-white">Полководец</div>
<div id="hud-mode-label" class="text-[10px] font-semibold text-yellow-300">Лобби</div>
</div>
</button>
​<div class="roblox-panel rounded-full px-3 py-1.5 flex items-center gap-1.5 text-xs sm:text-sm font-extrabold text-yellow-300">
<span>🪙</span><span id="hud-coins">150</span>
</div>
<div class="roblox-panel rounded-full px-3 py-1.5 flex items-center gap-1.5 text-xs sm:text-sm font-extrabold text-sky-300">
<span>👑</span><span id="hud-crowns">0</span>
</div>
<div id="hud-status-pill" class="hidden roblox-panel rounded-full px-3 py-1.5 items-center gap-2 text-xs sm:text-sm font-bold">
<span id="hud-wave-text" class="text-red-300">Волна 1</span>
<span class="text-white/30">|</span>
<span id="hud-army-text" class="text-emerald-300">Армия: 3</span>
<span id="hud-hp-wrap" class="hidden items-center gap-1">
<span class="text-white/30">|</span>
<span id="hud-hp-text" class="text-rose-300">❤️ 100</span>
</span>
</div>
</div>
​<!-- Right: Quick Controls -->
<div class="flex items-center gap-1.5 pointer-events-auto">
<button id="btn-shop" class="roblox-btn btn-gold rounded-xl px-2.5 sm:px-3 py-1.5 text-xs sm:text-sm font-extrabold flex items-center gap-1">
<span>🛡️</span><span class="hidden sm:inline">Казарма</span>
</button>
<button id="btn-lb-toggle" class="roblox-btn btn-dark rounded-xl px-2.5 py-1.5 text-xs sm:text-sm font-bold flex items-center gap-1" title="Таблица лидеров">
<span>🏆</span><span class="hidden md:inline">Лидеры</span>
</button>
<button id="btn-fullscreen" class="roblox-btn btn-dark rounded-xl px-2.5 py-1.5 text-xs sm:text-sm font-bold" title="На весь экран">
<span id="fs-icon">⛶</span>
</button>
<button id="btn-mute" class="roblox-btn btn-dark rounded-xl px-2.5 py-1.5 text-xs sm:text-sm font-bold" title="Звук">
<span id="mute-icon">🔊</span>
</button>
</div>
</header>
​<!-- Live Leaderboard (Roblox-style PlayerList) -->
<aside id="leaderboard" class="fixed top-14 right-3 z-20 w-52 roblox-panel rounded-2xl p-2.5 text-xs hidden">
<div class="flex items-center justify-between mb-1.5 pb-1 border-b border-white/10">
<span class="font-extrabold text-yellow-300 tracking-wide">СЕРВЕР #1812</span>
<span class="text-[10px] px-1.5 py-0.5 rounded bg-emerald-500/25 text-emerald-300 font-bold">онлайн (боты)</span>
</div>
<div id="lb-rows" class="space-y-1"></div>
</aside>
​<!-- LOBBY OVERLAY -->
<div id="lobby-overlay" class="fixed inset-0 z-20 flex items-center justify-center p-3 sm:p-6 pt-16 overflow-y-auto nice-scroll">
<div class="w-full max-w-4xl roblox-panel rounded-3xl p-4 sm:p-6 border-2 border-yellow-400/40">
<div class="grid grid-cols-1 md:grid-cols-12 gap-4 sm:gap-6 items-center">
<!-- Commander Hero Card -->
<div class="md:col-span-4 flex flex-col items-center">
<div class="relative rounded-2xl overflow-hidden border-2 border-yellow-400 shadow-2xl w-44 sm:w-52 md:w-full max-w-[240px] aspect-[3/4.6] bg-gradient-to-b from-red-900 to-slate-900">
<img src="commander_full.jpg" alt="Полководец в красном мундире" class="w-full h-full object-cover object-top" />
<div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/90 via-black/55 to-transparent p-3 text-center">
<div class="text-[10px] font-bold uppercase tracking-widest text-yellow-300">Главный герой</div>
<div class="text-sm font-black text-white">Генерал Красной Гвардии</div>
</div>
</div>
<div class="mt-2.5 w-full max-w-[240px]">
<label class="text-[10px] uppercase tracking-wider text-white/60 font-bold block mb-1">Твой ник в игре:</label>
<input id="nick-input" type="text" maxlength="16" value="Полководец" class="w-full rounded-xl bg-black/50 border border-white/20 px-3 py-1.5 text-sm font-bold text-white focus:outline-none focus:border-yellow-400 text-center" />
</div>
</div>
​<!-- Modes Selector -->
<div class="md:col-span-8 flex flex-col gap-3">
<div>
<div class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full bg-red-600/80 text-[11px] font-extrabold uppercase tracking-wider mb-1.5">
<span>⭐</span> 3D-экшен в стиле Roblox
</div>
<h1 class="text-2xl sm:text-3xl font-black tracking-tight text-white leading-tight">
Красная Гвардия:<br /><span class="text-yellow-300">Армия Полководца</span>
</h1>
<p class="text-xs sm:text-sm text-white/75 mt-1">
Выбери режим, веди мушкетёров, гренадеров, кавалерию и пушки в бой против Синей Империи или пройди небесное обби!
</p>
</div>
​<div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 mt-1">
<!-- Mode 1: Battle -->
<div class="mode-card rounded-2xl bg-gradient-to-br from-red-900/90 to-rose-950/90 border-2 border-red-400/50 p-3 flex flex-col justify-between cursor-pointer" data-start-mode="battle">
<div>
<div class="flex items-center justify-between mb-1.5">
<span class="text-2xl">⚔️</span>
<span class="text-[10px] font-bold bg-black/40 px-1.5 py-0.5 rounded text-emerald-300">● 142</span>
</div>
<div class="font-black text-sm text-white">Битва армий</div>
<div class="text-[11px] text-white/70 mt-1 leading-snug">Тайкон + волны врагов. Нанимай войска на площадках и руби саблей!</div>
</div>
<button class="roblox-btn btn-green w-full mt-3 rounded-xl py-1.5 text-xs font-black tracking-wide" data-start-mode="battle">ИГРАТЬ</button>
</div>
​<!-- Mode 2: Tower Defense -->
<div class="mode-card rounded-2xl bg-gradient-to-br from-amber-900/90 to-orange-950/90 border-2 border-amber-400/50 p-3 flex flex-col justify-between cursor-pointer" data-start-mode="td">
<div>
<div class="flex items-center justify-between mb-1.5">
<span class="text-2xl">🏰</span>
<span class="text-[10px] font-bold bg-black/40 px-1.5 py-0.5 rounded text-emerald-300">● 98</span>
</div>
<div class="font-black text-sm text-white">Защита форта</div>
<div class="text-[11px] text-white/70 mt-1 leading-snug">Ставь солдат и пушки вдоль дороги, защити королевский флаг!</div>
</div>
<button class="roblox-btn btn-gold w-full mt-3 rounded-xl py-1.5 text-xs font-black tracking-wide" data-start-mode="td">ИГРАТЬ</button>
</div>
​<!-- Mode 3: Obby -->
<div class="mode-card rounded-2xl bg-gradient-to-br from-sky-900/90 to-indigo-950/90 border-2 border-sky-400/50 p-3 flex flex-col justify-between cursor-pointer" data-start-mode="obby">
<div>
<div class="flex items-center justify-between mb-1.5">
<span class="text-2xl">⚡</span>
<span class="text-[10px] font-bold bg-black/40 px-1.5 py-0.5 rounded text-emerald-300">● 215</span>
</div>
<div class="font-black text-sm text-white">Обби в небе</div>
<div class="text-[11px] text-white/70 mt-1 leading-snug">Прыгай по платформам, уворачивайся от балок и забери Корону!</div>
</div>
<button class="roblox-btn btn-blue w-full mt-3 rounded-xl py-1.5 text-xs font-black tracking-wide" data-start-mode="obby">ИГРАТЬ</button>
</div>
</div>
​<div class="flex flex-wrap items-center justify-between gap-2 text-[11px] text-white/60 pt-1">
<span>🎮 Управление: <b>WASD / Стрелки</b>, <b>Пробел</b> — сабля/прыжок, <b>Q</b> — сбор, <b>E</b> — залп, <b>Мышь / J·L</b> — камера</span>
<span class="text-yellow-300/80 font-semibold">Локальный 3D-сервер (симуляция онлайна)</span>
</div>
</div>
</div>
</div>
</div>
​<!-- SHOP / BARRACKS MODAL -->
<div id="shop-modal" class="fixed inset-0 z-40 hidden items-center justify-center bg-black/60 backdrop-blur-sm p-3">
<div class="w-full max-w-lg roblox-panel rounded-3xl p-4 sm:p-5 border-2 border-yellow-400/50 max-h-[88vh] overflow-y-auto nice-scroll">
<div class="flex items-center justify-between mb-3">
<div>
<h2 class="text-lg sm:text-xl font-black text-yellow-300">🛡️ Казарма и улучшения</h2>
<p class="text-[11px] text-white/65">Усиления действуют во всех режимах</p>
</div>
<button id="btn-close-shop" class="roblox-btn btn-dark rounded-xl w-9 h-9 font-black text-lg">×</button>
</div>
<div id="shop-items" class="space-y-2"></div>
</div>
</div>
​<!-- IN-GAME ACTION BAR (Battle / TD / Obby) -->
<div id="hud-bottom" class="fixed bottom-3 left-0 right-0 z-20 hidden px-3 pointer-events-none">
<div class="flex items-end justify-between gap-3 max-w-6xl mx-auto">
<!-- Left: Mobile Joystick -->
<div class="pointer-events-auto flex flex-col items-start gap-2">
<div id="joystick-base" class="md:hidden">
<div id="joystick-knob"></div>
</div>
<!-- Desktop quick recruit bar for Battle mode -->
<div id="recruit-bar" class="hidden md:flex items-center gap-1.5 roblox-panel rounded-2xl p-1.5">
<button data-recruit="musketeer" class="roblox-btn btn-red rounded-xl px-2.5 py-1.5 text-[11px] font-extrabold leading-tight">
Мушкетёр<br /><span class="text-yellow-300">🪙35</span>
</button>
<button data-recruit="grenadier" class="roblox-btn btn-red rounded-xl px-2.5 py-1.5 text-[11px] font-extrabold leading-tight">
Гренадер<br /><span class="text-yellow-300">🪙65</span>
</button>
<button data-recruit="cavalry" class="roblox-btn btn-gold rounded-xl px-2.5 py-1.5 text-[11px] font-extrabold leading-tight">
Кавалерия<br /><span class="text-slate-900">🪙110</span>
</button>
<button data-recruit="cannon" class="roblox-btn btn-dark rounded-xl px-2.5 py-1.5 text-[11px] font-extrabold leading-tight">
Пушка<br /><span class="text-yellow-300">🪙150</span>
</button>
</div>
</div>
​<!-- Center: Wave / TD Action Hint -->
<div id="mode-tip-bar" class="hidden lg:flex items-center gap-2 roblox-panel rounded-full px-4 py-1.5 text-xs font-bold text-white/90">
<span id="mode-tip-text">Подходи к жёлтым площадкам, чтобы нанимать солдат!</span>
</div>
​<!-- Right: Camera Rotate + Action Buttons (Sword / Rally / Cannon / Jump) -->
<div class="pointer-events-auto flex items-center gap-1.5 sm:gap-2">
<div class="flex flex-col gap-1 mr-0.5">
<button id="btn-cam-left" class="roblox-btn btn-dark w-8 h-8 sm:w-9 sm:h-9 rounded-full flex items-center justify-center text-sm font-black" title="Повернуть камеру влево (J)">⟲</button>
<button id="btn-cam-right" class="roblox-btn btn-dark w-8 h-8 sm:w-9 sm:h-9 rounded-full flex items-center justify-center text-sm font-black" title="Повернуть камеру вправо (L)">⟳</button>
</div>
<button id="btn-skill-q" class="relative roblox-btn btn-gold w-12 h-12 sm:w-14 sm:h-14 rounded-full flex flex-col items-center justify-center text-lg font-black leading-none" title="Трубить сбор (Q)">
<span>🎺</span>
<span class="text-[9px] mt-0.5">Q</span>
<div id="cd-q" class="cd-ring hidden">0</div>
</button>
<button id="btn-skill-e" class="relative roblox-btn btn-blue w-12 h-12 sm:w-14 sm:h-14 rounded-full flex flex-col items-center justify-center text-lg font-black leading-none" title="Залп пушек (E)">
<span>💣</span>
<span class="text-[9px] mt-0.5">E</span>
<div id="cd-e" class="cd-ring hidden">0</div>
</button>
<button id="btn-action-main" class="roblox-btn btn-red w-14 h-14 sm:w-16 sm:h-16 rounded-full flex flex-col items-center justify-center text-xl font-black leading-none pulse-gold" title="Удар саблей / Прыжок (Пробел)">
<span id="action-main-icon">⚔️</span>
<span id="action-main-sub" class="text-[9px] mt-0.5">SPACE</span>
</button>
</div>
</div>
</div>
​<!-- TD Slot Build Bar (Shown when clicking a slot or quick buttons) -->
<div id="td-panel" class="fixed bottom-20 left-1/2 -translate-x-1/2 z-20 hidden items-center gap-1.5 roblox-panel rounded-2xl p-2 pointer-events-auto flex-wrap justify-center max-w-[95vw]">
<span class="text-[11px] font-extrabold text-yellow-300 px-1.5">Построить:</span>
<button data-td-build="musketeer" class="roblox-btn btn-red rounded-xl px-2.5 py-1 text-[11px] font-extrabold">Мушкетёр 🪙40</button>
<button data-td-build="grenadier" class="roblox-btn btn-red rounded-xl px-2.5 py-1 text-[11px] font-extrabold">Гренадер 🪙75</button>
<button data-td-build="cavalry" class="roblox-btn btn-gold rounded-xl px-2.5 py-1 text-[11px] font-extrabold">Кавалерия 🪙115</button>
<button data-td-build="cannon" class="roblox-btn btn-dark rounded-xl px-2.5 py-1 text-[11px] font-extrabold">Пушка 🪙150</button>
<button id="btn-td-next-wave" class="roblox-btn btn-green rounded-xl px-3 py-1 text-[11px] font-black ml-1">▶ Волна</button>
</div>
​<!-- Mobile Quick Recruit Row (Battle mode only) -->
<div id="mobile-recruit" class="fixed top-14 left-2 z-20 hidden md:hidden flex-col gap-1 pointer-events-auto">
<button data-recruit="musketeer" class="roblox-btn btn-red rounded-lg px-2 py-1 text-[10px] font-extrabold">Мушк. 🪙35</button>
<button data-recruit="grenadier" class="roblox-btn btn-red rounded-lg px-2 py-1 text-[10px] font-extrabold">Грен. 🪙65</button>
<button data-recruit="cavalry" class="roblox-btn btn-gold rounded-lg px-2 py-1 text-[10px] font-extrabold">Кавал. 🪙110</button>
<button data-recruit="cannon" class="roblox-btn btn-dark rounded-lg px-2 py-1 text-[10px] font-extrabold">Пушка 🪙150</button>
</div>
​<!-- Game Over / Victory Modal -->
<div id="result-modal" class="fixed inset-0 z-40 hidden items-center justify-center bg-black/65 backdrop-blur-sm p-4">
<div class="w-full max-w-sm roblox-panel rounded-3xl p-6 text-center border-2 border-yellow-400">
<div id="result-emoji" class="text-5xl mb-2">🏆</div>
<h2 id="result-title" class="text-2xl font-black text-yellow-300">ПОБЕДА!</h2>
<p id="result-desc" class="text-sm text-white/80 mt-2 mb-5">Армия полководца одержала блестящую победу!</p>
<div class="flex items-center justify-center gap-2">
<button id="btn-result-retry" class="roblox-btn btn-green rounded-xl px-4 py-2.5 text-sm font-black">Ещё раз</button>
<button id="btn-result-lobby" class="roblox-btn btn-dark rounded-xl px-4 py-2.5 text-sm font-bold">В лобби</button>
</div>
</div>
</div>
​<script>
(() => {
'use strict';
​// ==================== PERSISTENT SAVE ====================
const SAVE_KEY = 'red_guard_commander_v1';
const defaultState = {
nick: 'Полководец',
coins: 180,
crowns: 0,
score: 0,
upgrades: {
saber: 1,
armyHp: 1,
reload: 1,
cannon: 1,
speed: 1
}
};
let save = JSON.parse(JSON.stringify(defaultState));
try {
const raw = localStorage.getItem(SAVE_KEY);
if (raw) {
const parsed = JSON.parse(raw);
save = Object.assign({}, defaultState, parsed, {
upgrades: Object.assign({}, defaultState.upgrades, parsed.upgrades || {})
});
}
} catch (e) {}
​function persist() {
try { localStorage.setItem(SAVE_KEY, JSON.stringify(save)); } catch (e) {}
}
​// ==================== AUDIO SYNTH (WEB AUDIO API) ====================
let audioCtx = null;
let muted = false;
​function ensureAudio() {
if (muted) return null;
if (!audioCtx) {
const AC = window.AudioContext || window.webkitAudioContext;
if (!AC) return null;
audioCtx = new AC();
}
if (audioCtx.state === 'suspended') audioCtx.resume().catch(() => {});
return audioCtx;
}
​function playTone(freq, dur, type = 'triangle', vol = 0.08, endFreq = null) {
const ctx = ensureAudio();
if (!ctx) return;
const now = ctx.currentTime;
const o = ctx.createOscillator();
const g = ctx.createGain();
o.type = type;
o.frequency.setValueAtTime(freq, now);
if (endFreq) o.frequency.exponentialRampToValueAtTime(Math.max(20, endFreq), now + dur);
g.gain.setValueAtTime(vol, now);
g.gain.exponentialRampToValueAtTime(0.001, now + dur);
o.connect(g); g.connect(ctx.destination);
o.start(now); o.stop(now + dur + 0.02);
}
​function playNoise(dur, vol = 0.12, lpFreq = 900) {
const ctx = ensureAudio();
if (!ctx) return;
const len = Math.floor(ctx.sampleRate * dur);
const buf = ctx.createBuffer(1, len, ctx.sampleRate);
const data = buf.getChannelData(0);
for (let i = 0; i < len; i++) data[i] = (Math.random() * 2 - 1) * (1 - i / len);
const src = ctx.createBufferSource();
src.buffer = buf;
const flt = ctx.createBiquadFilter();
flt.type = 'lowpass';
flt.frequency.value = lpFreq;
const g = ctx.createGain();
g.gain.value = vol;
src.connect(flt); flt.connect(g); g.connect(ctx.destination);
src.start();
}
​const SFX = {
slash: () => { playNoise(0.09, 0.09, 2400); playTone(520, 0.11, 'sawtooth', 0.04, 180); },
musket: () => { playNoise(0.11, 0.06, 1500); playTone(180, 0.07, 'square', 0.03, 60); },
cannon: () => { playNoise(0.35, 0.16, 420); playTone(110, 0.28, 'sine', 0.12, 32); },
coin: () => { playTone(880, 0.08, 'sine', 0.06); setTimeout(() => playTone(1320, 0.12, 'sine', 0.06), 60); },
rally: () => {
playTone(392, 0.14, 'sawtooth', 0.05);
setTimeout(() => playTone(523, 0.14, 'sawtooth', 0.05), 110);
setTimeout(() => playTone(659, 0.25, 'sawtooth', 0.06), 220);
},
jump: () => playTone(260, 0.15, 'triangle', 0.07, 540),
check: () => { playTone(587, 0.1, 'sine', 0.07); setTimeout(() => playTone(880, 0.18, 'sine', 0.07), 90); },
win: () => {
[523, 659, 784, 1046].forEach((f, i) => setTimeout(() => playTone(f, 0.26, 'triangle', 0.08), i * 110));
},
hit: () => playTone(140, 0.09, 'sawtooth', 0.06, 70),
buy: () => { playTone(600, 0.08, 'triangle', 0.07); setTimeout(() => playTone(900, 0.12, 'triangle', 0.07), 70); }
};
​// ==================== UI HELPERS ====================
const $ = (id) => document.getElementById(id);
function showToast(msg, color = '#fde047') {
const el = document.createElement('div');
el.className = 'toast-anim roblox-panel rounded-full px-4 py-1.5 text-xs sm:text-sm font-extrabold shadow-xl';
el.style.color = color;
el.textContent = msg;
$('toast-box').appendChild(el);
setTimeout(() => el.remove(), 2500);
}
​function updateHUD() {
$('hud-name').textContent = save.nick || 'Полководец';
$('hud-coins').textContent = Math.floor(save.coins);
$('hud-crowns').textContent = Math.floor(save.crowns);
const modeNames = { lobby: 'Лобби', battle: 'Битва армий', td: 'Защита форта', obby: 'Обби в небе' };
$('hud-mode-label').textContent = modeNames[currentMode] || 'Лобби';
}
​// ==================== SIMULATED ONLINE LEADERBOARD ====================
const bots = [
{ name: 'Sir_Alex_1812', score: 1240, crowns: 4, color: '#93c5fd' },
{ name: 'Nikita_Pro', score: 980, crowns: 3, color: '#86efac' },
{ name: 'General_Mark', score: 740, crowns: 2, color: '#fca5a5' },
{ name: 'Капитан_Игорь', score: 520, crowns: 1, color: '#fde047' },
{ name: 'Baron_Max', score: 310, crowns: 1, color: '#d8b4fe' }
];
​function renderLeaderboard() {
const list = bots.map(b => ({ name: b.name, score: b.score, crowns: b.crowns, me: false, color: b.color }));
list.push({ name: save.nick || 'Полководец', score: save.score, crowns: save.crowns, me: true, color: '#facc15' });
list.sort((a, b) => b.score - a.score);
$('lb-rows').innerHTML = list.map((p, idx) => &lt;div class=&quot;flex items-center justify-between px-1.5 py-0.5 rounded-lg ${p.me ? &#39;bg-yellow-400/20 border border-yellow-400/50&#39; : &#39;&#39;}&quot;&gt; &lt;span class=&quot;truncate font-bold&quot; style=&quot;color:${p.color}&quot;&gt;${idx + 1}. ${escapeHtml(p.name)}&lt;/span&gt; &lt;span class=&quot;font-extrabold text-white/90 ml-2&quot;&gt;${Math.floor(p.score)}&lt;/span&gt; &lt;/div&gt;).join('');
}
function escapeHtml(s) { return String(s).replace(/[&<>"']/g, c => ({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[c])); }
setInterval(() => {
const b = bots[Math.floor(Math.random() * bots.length)];
b.score += 10 + Math.floor(Math.random() * 25);
renderLeaderboard();
}, 5500);
​// ==================== SHOP / UPGRADES ====================
const UPGRADE_DEFS = [
{ key: 'saber', name: '⚔️ Сабля полководца', desc: 'Увеличивает урон удара саблей', base: 60, mult: 1.55, max: 10 },
{ key: 'armyHp', name: '🛡️ Броня гвардии', desc: '+20% здоровья всем бойцам армии', base: 70, mult: 1.6, max: 10 },
{ key: 'reload', name: '🔫 Быстрый порох', desc: 'Солдаты стреляют быстрее', base: 80, mult: 1.65, max: 8 },
{ key: 'cannon', name: '💣 Королевские ядра', desc: 'Усиление урона и радиуса пушек', base: 100, mult: 1.65, max: 8 },
{ key: 'speed', name: '👢 Сапоги генерала', desc: 'Полководец бегает и прыгает бодрее', base: 65, mult: 1.5, max: 6 }
];
​function upgradeCost(def) {
const lvl = save.upgrades[def.key] || 1;
return Math.round(def.base * Math.pow(def.mult, lvl - 1));
}
​function renderShop() {
$('shop-items').innerHTML = UPGRADE_DEFS.map(def => {
const lvl = save.upgrades[def.key] || 1;
const maxed = lvl >= def.max;
const cost = upgradeCost(def);
const canBuy = !maxed && save.coins >= cost;
return &lt;div class=&quot;flex items-center justify-between gap-2 bg-white/5 border border-white/10 rounded-2xl p-3&quot;&gt; &lt;div class=&quot;min-w-0&quot;&gt; &lt;div class=&quot;font-extrabold text-sm text-white&quot;&gt;${def.name} &lt;span class=&quot;text-yellow-300 text-xs&quot;&gt;Ур. ${lvl}/${def.max}&lt;/span&gt;&lt;/div&gt; &lt;div class=&quot;text-[11px] text-white/65&quot;&gt;${def.desc}&lt;/div&gt; &lt;/div&gt; &lt;button data-upg=&quot;${def.key}&quot; ${canBuy ? &#39;&#39; : &#39;disabled&#39;} class=&quot;roblox-btn ${maxed ? &#39;btn-dark&#39; : &#39;btn-gold&#39;} rounded-xl px-3 py-1.5 text-xs font-black whitespace-nowrap&quot;&gt; ${maxed ? &#39;МАКС&#39; :🪙 ${cost}} &lt;/button&gt; &lt;/div&gt; ;
}).join('');
$('shop-items').querySelectorAll('button[data-upg]').forEach(btn => {
btn.addEventListener('click', () => {
const key = btn.getAttribute('data-upg');
const def = UPGRADE_DEFS.find(d => d.key === key);
const cost = upgradeCost(def);
if (save.coins >= cost && save.upgrades[key] < def.max) {
save.coins -= cost;
save.upgrades[key] += 1;
save.score += 40;
SFX.buy();
persist();
updateHUD();
renderLeaderboard();
renderShop();
showToast(${def.name}: уровень ${save.upgrades[key]}!, '#86efac');
}
});
});
}
​// ==================== THREE.JS SETUP ====================
const canvas = $('game-canvas');
const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, powerPreference: 'high-performance' });
renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
​const scene = new THREE.Scene();
scene.background = new THREE.Color(0x69bfff);
scene.fog = new THREE.Fog(0x7cc8ff, 48, 125);
​const camera = new THREE.PerspectiveCamera(52, 1, 0.2, 220);
​function resize() {
const w = window.innerWidth, h = window.innerHeight;
renderer.setSize(w, h, false);
camera.aspect = w / Math.max(1, h);
camera.updateProjectionMatrix();
}
window.addEventListener('resize', resize);
resize();
​// Lighting
const hemi = new THREE.HemisphereLight(0xe0f2fe, 0x3b6e22, 0.78);
scene.add(hemi);
const sun = new THREE.DirectionalLight(0xfff7dc, 1.05);
sun.position.set(26, 46, 22);
sun.castShadow = true;
sun.shadow.mapSize.width = 1024;
sun.shadow.mapSize.height = 1024;
sun.shadow.camera.near = 5;
sun.shadow.camera.far = 110;
const d = 34;
sun.shadow.camera.left = -d; sun.shadow.camera.right = d;
sun.shadow.camera.top = d; sun.shadow.camera.bottom = -d;
scene.add(sun);
​// Procedural Roblox Stud Texture
function createStudTexture(baseHex, studHex) {
const c = document.createElement('canvas');
c.width = 128; c.height = 128;
const ctx = c.getContext('2d');
ctx.fillStyle = baseHex;
ctx.fillRect(0, 0, 128, 128);
ctx.strokeStyle = 'rgba(0,0,0,0.08)';
ctx.lineWidth = 2;
ctx.strokeRect(1, 1, 126, 126);
for (let y = 16; y < 128; y += 32) {
for (let x = 16; x < 128; x += 32) {
ctx.fillStyle = 'rgba(0,0,0,0.12)';
ctx.beginPath(); ctx.arc(x + 2, y + 2, 10, 0, Math.PI * 2); ctx.fill();
ctx.fillStyle = studHex;
ctx.beginPath(); ctx.arc(x, y, 10, 0, Math.PI * 2); ctx.fill();
ctx.fillStyle = 'rgba(255,255,255,0.22)';
ctx.beginPath(); ctx.arc(x - 3, y - 3, 4, 0, Math.PI * 2); ctx.fill();
}
}
const tex = new THREE.CanvasTexture(c);
tex.wrapS = THREE.RepeatWrapping;
tex.wrapT = THREE.RepeatWrapping;
return tex;
}
​const grassTex = createStudTexture('#45a03a', '#53b845');
grassTex.repeat.set(20, 20);
const stoneTex = createStudTexture('#94a3b8', '#cbd5e1');
stoneTex.repeat.set(3, 3);
const redTex = createStudTexture('#b91c1c', '#dc2626');
redTex.repeat.set(2, 2);
​// Clouds (persistent sky decoration)
const clouds = [];
const cloudMat = new THREE.MeshLambertMaterial({ color: 0xffffff });
for (let i = 0; i < 16; i++) {
const g = new THREE.Group();
const parts = 2 + Math.floor(Math.random() * 3);
for (let p = 0; p < parts; p++) {
const m = new THREE.Mesh(new THREE.BoxGeometry(3 + Math.random() * 4, 1.4, 2.5 + Math.random() * 2), cloudMat);
m.position.set((p - 1) * 2.5, Math.random() * 0.6, (Math.random() - 0.5) * 2);
g.add(m);
}
g.position.set((Math.random() - 0.5) * 110, 22 + Math.random() * 14, (Math.random() - 0.5) * 110);
scene.add(g);
clouds.push({ g, spd: 0.6 + Math.random() * 0.8 });
}
​// World Container (cleared when switching modes)
let worldGroup = new THREE.Group();
scene.add(worldGroup);
​function clearWorld() {
scene.remove(worldGroup);
worldGroup = new THREE.Group();
scene.add(worldGroup);
}
​// Shared Materials
const MAT = {
skin: new THREE.MeshLambertMaterial({ color: 0xffd2a8 }),
hair: new THREE.MeshLambertMaterial({ color: 0x1c1412 }),
redCoat: new THREE.MeshLambertMaterial({ color: 0xc81e1e }),
crimson: new THREE.MeshLambertMaterial({ color: 0x881337 }),
gold: new THREE.MeshLambertMaterial({ color: 0xfacc15 }),
white: new THREE.MeshLambertMaterial({ color: 0xf8fafc }),
black: new THREE.MeshLambertMaterial({ color: 0x18181b }),
brown: new THREE.MeshLambertMaterial({ color: 0x7c4a1d }),
darkWood: new THREE.MeshLambertMaterial({ color: 0x5c3415 }),
iron: new THREE.MeshLambertMaterial({ color: 0x334155 }),
blueCoat: new THREE.MeshLambertMaterial({ color: 0x1d4ed8 }),
darkBlue: new THREE.MeshLambertMaterial({ color: 0x1e3a8a }),
stone: new THREE.MeshLambertMaterial({ color: 0x94a3b8 }),
green: new THREE.MeshLambertMaterial({ color: 0x22c55e }),
horse: new THREE.MeshLambertMaterial({ color: 0x854d0e }),
cyan: new THREE.MeshLambertMaterial({ color: 0x38bdf8 })
};
​function box(w, h, d, mat, x = 0, y = 0, z = 0, cast = true) {
const m = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), mat);
m.position.set(x, y, z);
if (cast) { m.castShadow = true; m.receiveShadow = true; }
return m;
}
​// ==================== BLOCKY ROBLOX CHARACTER BUILDERS ====================
function createCommanderMesh() {
const root = new THREE.Group();
​// Legs: white trousers + tall black boots with gold trim & tassels
const legL = new THREE.Group(); legL.position.set(-0.28, 0.9, 0);
legL.add(box(0.42, 0.42, 0.42, MAT.white, 0, -0.18, 0));
legL.add(box(0.44, 0.54, 0.44, MAT.black, 0, -0.64, 0));
legL.add(box(0.47, 0.08, 0.47, MAT.gold, 0, -0.39, 0));
legL.add(box(0.1, 0.14, 0.1, MAT.gold, 0, -0.5, 0.25)); // tassel
root.add(legL);
​const legR = legL.clone(); legR.position.x = 0.28;
root.add(legR);
​// Torso: Bright red coat with gold epaulets, crimson sash, medals & gold belt
const torso = new THREE.Group(); torso.position.set(0, 1.38, 0);
torso.add(box(1.06, 1.0, 0.58, MAT.redCoat, 0, 0, 0));
// Coat tails
torso.add(box(0.98, 0.48, 0.14, MAT.redCoat, 0, -0.6, -0.26));
torso.add(box(0.86, 0.42, 0.08, MAT.white, 0, -0.6, -0.2));
// Belt & gold buckle
torso.add(box(1.1, 0.14, 0.62, MAT.crimson, 0, -0.44, 0));
torso.add(box(0.28, 0.18, 0.65, MAT.gold, 0, -0.44, 0));
// Diagonal crimson sash
const sash = box(0.22, 1.18, 0.62, MAT.crimson, 0, 0.02, 0);
sash.rotation.z = 0.65;
torso.add(sash);
// Gold buttons & Maltese cross / star medals on chest
torso.add(box(0.16, 0.16, 0.06, MAT.gold, -0.18, 0.16, 0.31)); // cross medal
torso.add(box(0.14, 0.14, 0.06, MAT.white, -0.24, -0.06, 0.31)); // star
torso.add(box(0.08, 0.08, 0.06, MAT.gold, 0.24, 0.24, 0.31)); // aiguillette pin
torso.add(box(0.1, 0.45, 0.06, MAT.gold, 0.22, 0.04, 0.31)); // gold cord
// Collar
torso.add(box(0.56, 0.16, 0.5, MAT.black, 0, 0.55, 0));
torso.add(box(0.6, 0.06, 0.54, MAT.gold, 0, 0.58, 0));
// Gold epaulets
torso.add(box(0.42, 0.16, 0.56, MAT.gold, -0.62, 0.46, 0));
torso.add(box(0.42, 0.16, 0.56, MAT.gold, 0.62, 0.46, 0));
root.add(torso);
​// Arms
const armL = new THREE.Group(); armL.position.set(-0.74, 1.72, 0);
armL.add(box(0.38, 0.85, 0.38, MAT.redCoat, 0, -0.35, 0));
armL.add(box(0.41, 0.14, 0.41, MAT.gold, 0, -0.68, 0)); // cuff braid
armL.add(box(0.34, 0.22, 0.34, MAT.skin, 0, -0.84, 0));
root.add(armL);
​const armR = new THREE.Group(); armR.position.set(0.74, 1.72, 0);
armR.add(box(0.38, 0.85, 0.38, MAT.redCoat, 0, -0.35, 0));
armR.add(box(0.41, 0.14, 0.41, MAT.gold, 0, -0.68, 0));
armR.add(box(0.34, 0.22, 0.34, MAT.skin, 0, -0.84, 0));
// Gold-hilted saber
const saber = new THREE.Group();
saber.position.set(0, -0.84, 0.2);
saber.rotation.x = Math.PI * 0.38;
saber.add(box(0.18, 0.14, 0.26, MAT.gold, 0, 0, 0)); // hilt
saber.add(box(0.08, 1.45, 0.14, MAT.white, 0, 0.78, 0)); // blade
armR.add(saber);
root.add(armR);
​// Head + Short dark hair + Smiling face + Iconic Bicorne Hat with Red-and-White Plume
const head = new THREE.Group(); head.position.set(0, 2.28, 0);
head.add(box(0.76, 0.72, 0.72, MAT.skin, 0, 0, 0));
// Hair
head.add(box(0.8, 0.24, 0.78, MAT.hair, 0, 0.28, -0.02));
head.add(box(0.8, 0.45, 0.2, MAT.hair, 0, 0.08, -0.3));
// Eyes & smile
head.add(box(0.1, 0.1, 0.05, MAT.black, -0.16, 0.04, 0.36));
head.add(box(0.1, 0.1, 0.05, MAT.black, 0.16, 0.04, 0.36));
head.add(box(0.24, 0.06, 0.05, MAT.crimson, 0, -0.16, 0.36));
// Black Bicorne hat with gold trim
head.add(box(1.38, 0.34, 0.56, MAT.black, 0, 0.52, 0));
head.add(box(0.95, 0.32, 0.46, MAT.black, 0, 0.7, 0));
head.add(box(0.12, 0.42, 0.12, MAT.gold, 0, 0.62, 0.26)); // gold cockade strap
// Red and white feather plume
head.add(box(0.26, 0.22, 0.24, MAT.redCoat, 0.1, 0.9, 0.12));
head.add(box(0.24, 0.32, 0.22, MAT.white, 0.14, 1.12, 0.14));
root.add(head);
​// Golden commander aura ring
const ring = new THREE.Mesh(
new THREE.RingGeometry(1.05, 1.32, 24),
new THREE.MeshBasicMaterial({ color: 0xfacc15, side: THREE.DoubleSide, transparent: true, opacity: 0.65 })
);
ring.rotation.x = -Math.PI / 2;
ring.position.y = 0.04;
root.add(ring);
​root.userData = { legL, legR, armL, armR, ring, saber };
return root;
}
​function createUnitMesh(type, team = 'ally') {
const g = new THREE.Group();
const isAlly = team === 'ally';
const coat = isAlly ? MAT.redCoat : (type === 'boss' ? MAT.darkBlue : MAT.blueCoat);
const pants = isAlly ? MAT.white : MAT.stone;
const scale = type === 'boss' ? 1.85 : (type === 'grenadier' ? 1.12 : 1.0);
​if (type === 'cannon') {
g.add(box(0.95, 0.4, 1.3, MAT.darkWood, 0, 0.45, 0));
g.add(box(0.18, 0.75, 0.75, MAT.brown, -0.58, 0.4, 0));
g.add(box(0.18, 0.75, 0.75, MAT.brown, 0.58, 0.4, 0));
const barrel = new THREE.Mesh(new THREE.CylinderGeometry(0.22, 0.28, 1.65, 10), MAT.iron);
barrel.rotation.x = Math.PI / 2;
barrel.position.set(0, 0.85, 0.35);
barrel.castShadow = true;
g.add(barrel);
g.userData = { barrel };
return g;
}
​let yOff = 0;
if (type === 'cavalry') {
// Blocky horse
const horse = new THREE.Group();
horse.add(box(0.75, 0.72, 1.65, MAT.horse, 0, 0.95, 0));
horse.add(box(0.45, 0.75, 0.48, MAT.horse, 0, 1.45, 0.75));
horse.add(box(0.42, 0.38, 0.6, MAT.horse, 0, 1.72, 0.95));
horse.add(box(0.2, 0.68, 0.2, MAT.horse, -0.25, 0.34, 0.55));
horse.add(box(0.2, 0.68, 0.2, MAT.horse, 0.25, 0.34, 0.55));
horse.add(box(0.2, 0.68, 0.2, MAT.horse, -0.25, 0.34, -0.55));
horse.add(box(0.2, 0.68, 0.2, MAT.horse, 0.25, 0.34, -0.55));
g.add(horse);
yOff = 0.85;
}
​const body = new THREE.Group();
body.position.y = yOff;
const legL = box(0.32, 0.65, 0.32, pants, -0.22, 0.33, 0);
const legR = box(0.32, 0.65, 0.32, pants, 0.22, 0.33, 0);
body.add(legL, legR);
body.add(box(0.84, 0.84, 0.48, coat, 0, 1.05, 0));
body.add(box(0.88, 0.12, 0.52, isAlly ? MAT.white : MAT.gold, 0, 0.78, 0));
const head = box(0.62, 0.6, 0.6, MAT.skin, 0, 1.78, 0);
body.add(head);
​if (type === 'grenadier' || type === 'boss') {
body.add(box(0.66, 0.68, 0.64, MAT.black, 0, 2.32, 0));
body.add(box(0.34, 0.16, 0.08, MAT.gold, 0, 2.15, 0.34));
} else if (type === 'cavalry') {
body.add(box(0.68, 0.26, 0.68, MAT.gold, 0, 2.18, 0));
body.add(box(0.16, 0.45, 0.16, MAT.redCoat, 0, 2.48, 0));
} else {
body.add(box(0.64, 0.42, 0.62, MAT.black, 0, 2.22, 0));
body.add(box(0.16, 0.18, 0.06, isAlly ? MAT.gold : MAT.white, 0, 2.22, 0.32));
}
​// Weapon
if (type === 'musketeer' || type === 'enemy_musk') {
body.add(box(0.12, 0.12, 1.25, MAT.darkWood, 0.52, 1.08, 0.45));
body.add(box(0.08, 0.08, 0.9, MAT.iron, 0.52, 1.14, 0.75));
} else {
body.add(box(0.1, 1.15, 0.12, type === 'boss' ? MAT.gold : MAT.white, 0.56, 1.32, 0.32));
}
​g.add(body);
g.scale.setScalar(scale);
​// Floating HP bar for enemies / boss
let hpFill = null;
if (!isAlly) {
const bg = new THREE.Mesh(new THREE.PlaneGeometry(1.1, 0.16), new THREE.MeshBasicMaterial({ color: 0x000000, side: THREE.DoubleSide }));
bg.position.y = type === 'boss' ? 3.2 : 2.9;
hpFill = new THREE.Mesh(new THREE.PlaneGeometry(1.02, 0.1), new THREE.MeshBasicMaterial({ color: type === 'boss' ? 0xfacc15 : 0xef4444, side: THREE.DoubleSide }));
hpFill.position.z = 0.01;
bg.add(hpFill);
g.add(bg);
g.userData.hpBg = bg;
g.userData.hpFill = hpFill;
}
g.userData.legL = legL;
g.userData.legR = legR;
g.userData.body = body;
return g;
}
​// ==================== SHARED GAME STATE ====================
let currentMode = 'lobby'; // 'lobby' | 'battle' | 'td' | 'obby'
let gameOver = false;
let paused = false;
​let player = null;
let playerPos = new THREE.Vector3(0, 0, 0);
let playerVelY = 0;
let playerOnGround = true;
let playerYaw = 0;
let playerHp = 100;
let playerMaxHp = 100;
let slashTimer = 0;
let rallyBuffTimer = 0;
let cdQ = 0, cdE = 0;
​let allies = [];
let enemies = [];
let projectiles = [];
let particles = [];
let coinDrops = [];
let buyPads = [];
let tdSlots = [];
let obbyPlatforms = [];
let obbySpinners = [];
let obbyCheckpoints = [];
let obbyCheckpointPos = new THREE.Vector3(0, 1, 0);
let obbyCrown = null;
​let wave = 1;
let waveActive = false;
let waveSpawnQueue = 0;
let waveSpawnTimer = 0;
let flagHp = 20;
let selectedTdSlot = null;
​// Camera orbit state
let camYaw = 0;
let camPitch = 0.52;
let camDist = 16.5;
let camRotLeft = false;
let camRotRight = false;
let isDraggingCam = false;
let lastMouseX = 0, lastMouseY = 0;
let camTouchId = null, lastTouchX = 0, lastTouchY = 0;
​// Simultaneous movement + action state
let holdMainAction = false;
let coyoteTimer = 0;
let jumpBufferTimer = 0;
​// Input state
const keys = {};
window.addEventListener('keydown', (e) => {
keys[e.code] = true;
if (e.code === 'Space' && currentMode !== 'lobby' && !gameOver) {
e.preventDefault();
holdMainAction = true;
if (currentMode === 'obby') jumpBufferTimer = 0.16;
else doSlash();
}
if (e.code === 'KeyQ' && (currentMode === 'battle' || currentMode === 'td')) doRally();
if (e.code === 'KeyE' && (currentMode === 'battle' || currentMode === 'td')) doBarrage();
});
window.addEventListener('keyup', (e) => {
keys[e.code] = false;
if (e.code === 'Space') holdMainAction = false;
});
window.addEventListener('blur', () => {
Object.keys(keys).forEach(k => keys[k] = false);
holdMainAction = false;
camRotLeft = false; camRotRight = false;
});
​// Mouse drag & wheel camera rotation on canvas
canvas.addEventListener('mousedown', (e) => {
ensureAudio();
if (currentMode === 'lobby') return;
isDraggingCam = true;
lastMouseX = e.clientX;
lastMouseY = e.clientY;
});
window.addEventListener('mousemove', (e) => {
if (!isDraggingCam || currentMode === 'lobby') return;
const dx = e.clientX - lastMouseX;
const dy = e.clientY - lastMouseY;
lastMouseX = e.clientX;
lastMouseY = e.clientY;
camYaw -= dx * 0.0068;
camPitch = Math.max(0.24, Math.min(1.08, camPitch + dy * 0.0052));
});
window.addEventListener('mouseup', () => { isDraggingCam = false; });
canvas.addEventListener('wheel', (e) => {
if (currentMode === 'lobby') return;
camDist = Math.max(8.5, Math.min(28, camDist + e.deltaY * 0.012));
}, { passive: true });
canvas.addEventListener('contextmenu', (e) => e.preventDefault());
​// Touch camera drag on canvas (independent from joystick & buttons!)
canvas.addEventListener('touchstart', (e) => {
ensureAudio();
if (currentMode === 'lobby' || camTouchId !== null) return;
const t = e.changedTouches[0];
camTouchId = t.identifier;
lastTouchX = t.clientX;
lastTouchY = t.clientY;
}, { passive: true });
canvas.addEventListener('touchmove', (e) => {
if (camTouchId === null) return;
for (const t of e.changedTouches) {
if (t.identifier === camTouchId) {
const dx = t.clientX - lastTouchX;
const dy = t.clientY - lastTouchY;
lastTouchX = t.clientX;
lastTouchY = t.clientY;
camYaw -= dx * 0.0075;
camPitch = Math.max(0.24, Math.min(1.08, camPitch + dy * 0.0055));
break;
}
}
}, { passive: true });
const endCamTouch = (e) => {
for (const t of e.changedTouches) {
if (t.identifier === camTouchId) { camTouchId = null; break; }
}
};
canvas.addEventListener('touchend', endCamTouch);
canvas.addEventListener('touchcancel', endCamTouch);
​// Virtual Joystick
let joyVec = { x: 0, y: 0 };
const joyBase = $('joystick-base');
const joyKnob = $('joystick-knob');
let joyTouchId = null;
​function updateJoystick(clientX, clientY) {
const r = joyBase.getBoundingClientRect();
const cx = r.left + r.width / 2, cy = r.top + r.height / 2;
let dx = clientX - cx, dy = clientY - cy;
const maxR = r.width / 2 - 12;
const dist = Math.hypot(dx, dy);
if (dist > maxR) { dx = dx / dist * maxR; dy = dy / dist * maxR; }
joyKnob.style.transform = translate(calc(-50% + ${dx}px), calc(-50% + ${dy}px));
joyVec.x = dx / maxR;
joyVec.y = dy / maxR;
}
joyBase.addEventListener('touchstart', (e) => {
ensureAudio();
const t = e.changedTouches[0];
joyTouchId = t.identifier;
updateJoystick(t.clientX, t.clientY);
}, { passive: true });
joyBase.addEventListener('touchmove', (e) => {
for (const t of e.changedTouches) {
if (t.identifier === joyTouchId) { updateJoystick(t.clientX, t.clientY); break; }
}
}, { passive: true });
const endJoy = (e) => {
for (const t of e.changedTouches) {
if (t.identifier === joyTouchId) {
joyTouchId = null;
joyVec.x = 0; joyVec.y = 0;
joyKnob.style.transform = 'translate(-50%, -50%)';
break;
}
}
};
joyBase.addEventListener('touchend', endJoy);
joyBase.addEventListener('touchcancel', endJoy);
​// ==================== FX & PARTICLES ====================
function spawnBurst(pos, colorHex, count = 10, spd = 6) {
const mat = new THREE.MeshBasicMaterial({ color: colorHex });
for (let i = 0; i < count; i++) {
const m = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.24, 0.24), mat);
m.position.copy(pos);
worldGroup.add(m);
particles.push({
mesh: m,
vx: (Math.random() - 0.5) * spd * 2,
vy: 2 + Math.random() * spd,
vz: (Math.random() - 0.5) * spd * 2,
life: 0.45 + Math.random() * 0.35
});
}
}
​function spawnCoin(pos, value = 12) {
const m = new THREE.Mesh(
new THREE.CylinderGeometry(0.42, 0.42, 0.14, 12),
new THREE.MeshLambertMaterial({ color: 0xfacc15, emissive: 0xca8a04, emissiveIntensity: 0.35 })
);
m.rotation.z = Math.PI / 2;
m.position.set(pos.x, 0.65, pos.z);
worldGroup.add(m);
coinDrops.push({ mesh: m, value, t: Math.random() * 6 });
}
​// ==================== BUILD SCENERY ====================
function buildFortressWall() {
const wallMat = new THREE.MeshLambertMaterial({ map: stoneTex });
// Back fortress wall & battlements
worldGroup.add(box(44, 4.5, 2.2, wallMat, 0, 2.25, -21));
for (let x = -20; x <= 20; x += 4) {
worldGroup.add(box(2, 1.4, 2.4, wallMat, x, 5.2, -21));
}
// Corner towers
[-21, 21].forEach(tx => {
worldGroup.add(box(5, 8.5, 5, wallMat, tx, 4.25, -20.5));
worldGroup.add(box(5.6, 1.2, 5.6, MAT.redCoat, tx, 9.1, -20.5));
// Banner
worldGroup.add(box(0.18, 4, 0.18, MAT.gold, tx, 11.4, -20.5));
worldGroup.add(box(2.2, 1.3, 0.12, MAT.redCoat, tx + 1.1, 12.6, -20.5));
});
// Side low fences
worldGroup.add(box(1.2, 1.6, 40, wallMat, -22, 0.8, 0));
worldGroup.add(box(1.2, 1.6, 40, wallMat, 22, 0.8, 0));
}
​// ==================== MODE 0: LOBBY PARADE ====================
function enterLobby() {
currentMode = 'lobby';
gameOver = false;
clearWorld();
allies = []; enemies = []; projectiles = []; particles = []; coinDrops = [];
buyPads = []; tdSlots = []; obbyPlatforms = []; obbySpinners = []; obbyCheckpoints = [];
​const ground = new THREE.Mesh(new THREE.PlaneGeometry(120, 120), new THREE.MeshLambertMaterial({ map: grassTex }));
ground.rotation.x = -Math.PI / 2;
ground.receiveShadow = true;
worldGroup.add(ground);
buildFortressWall();
​player = createCommanderMesh();
player.position.set(0, 0, -2);
worldGroup.add(player);
​// Honor guard parade around Commander
const parade = [
{ t: 'musketeer', x: -3.2, z: -4.5 }, { t: 'musketeer', x: 3.2, z: -4.5 },
{ t: 'grenadier', x: -5.8, z: -6.5 }, { t: 'grenadier', x: 5.8, z: -6.5 },
{ t: 'cavalry', x: -8.5, z: -3.5 }, { t: 'cavalry', x: 8.5, z: -3.5 },
{ t: 'cannon', x: -4.5, z: -9.5 }, { t: 'cannon', x: 4.5, z: -9.5 }
];
parade.forEach(p => {
const u = createUnitMesh(p.t, 'ally');
u.position.set(p.x, 0, p.z);
worldGroup.add(u);
allies.push({ mesh: u, type: p.t });
});
​$('lobby-overlay').classList.remove('hidden');
$('lobby-overlay').classList.add('flex');
$('hud-bottom').classList.add('hidden');
$('hud-status-pill').classList.add('hidden');
$('hud-status-pill').classList.remove('flex');
$('td-panel').classList.add('hidden');
$('td-panel').classList.remove('flex');
$('mobile-recruit').classList.add('hidden');
$('mobile-recruit').classList.remove('flex');
$('result-modal').classList.add('hidden');
$('result-modal').classList.remove('flex');
$('leaderboard').classList.add('hidden');
updateHUD();
}
​// ==================== RECRUITMENT STATS ====================
const UNIT_DEFS = {
musketeer: { name: 'Мушкетёр', cost: 35, hp: 55, dmg: 13, range: 11.5, cd: 1.35, spd: 3.8 },
grenadier: { name: 'Гренадер', cost: 65, hp: 115, dmg: 26, range: 2.3, cd: 0.95, spd: 4.2 },
cavalry: { name: 'Кавалерия', cost: 110, hp: 145, dmg: 32, range: 2.6, cd: 0.85, spd: 7.4 },
cannon: { name: 'Пушка', cost: 150, hp: 130, dmg: 65, range: 18, cd: 3.2, spd: 0 }
};
​function recruitAlly(type, pos = null) {
const def = UNIT_DEFS[type];
if (!def) return false;
if (save.coins < def.cost) {
showToast(Нужно 🪙${def.cost} для найма!, '#fca5a5');
return false;
}
save.coins -= def.cost;
const mesh = createUnitMesh(type, 'ally');
const spawnPos = pos ? pos.clone() : new THREE.Vector3(
playerPos.x + (Math.random() - 0.5) * 5,
0,
Math.max(-16, Math.min(2, playerPos.z - 2))
);
mesh.position.copy(spawnPos);
worldGroup.add(mesh);
const hpMult = 1 + (save.upgrades.armyHp - 1) * 0.2;
allies.push({
mesh, type, hp: def.hp * hpMult, maxHp: def.hp * hpMult,
dmg: type === 'cannon' ? def.dmg * (1 + (save.upgrades.cannon - 1) * 0.25) : def.dmg,
range: def.range, cd: def.cd, timer: 0, spd: def.spd,
home: spawnPos.clone()
});
spawnBurst(spawnPos.clone().add(new THREE.Vector3(0, 1, 0)), 0xfacc15, 10, 5);
SFX.buy();
persist();
updateHUD();
showToast(+${def.name} в строю!, '#86efac');
return true;
}
​// ==================== MODE 1: BATTLE SIMULATOR / TYCOON ====================
function startBattle() {
currentMode = 'battle';
gameOver = false;
clearWorld();
allies = []; enemies = []; projectiles = []; particles = []; coinDrops = [];
buyPads = []; tdSlots = []; obbyPlatforms = []; obbySpinners = []; obbyCheckpoints = [];
​camYaw = 0; camPitch = 0.58; camDist = 17.5;
wave = 1;
playerHp = playerMaxHp = 100 + (save.upgrades.armyHp - 1) * 20;
playerPos.set(0, 0, -6);
playerYaw = 0;
cdQ = 0; cdE = 0; rallyBuffTimer = 0;
​const ground = new THREE.Mesh(new THREE.PlaneGeometry(120, 120), new THREE.MeshLambertMaterial({ map: grassTex }));
ground.rotation.x = -Math.PI / 2;
ground.receiveShadow = true;
worldGroup.add(ground);
buildFortressWall();
​// Classic Roblox Tycoon glowing buy-pads
const pads = [
{ type: 'musketeer', x: -11, z: -13, color: 0xef4444 },
{ type: 'grenadier', x: -4, z: -13, color: 0xf97316 },
{ type: 'cavalry', x: 4, z: -13, color: 0xfacc15 },
{ type: 'cannon', x: 11, z: -13, color: 0x38bdf8 }
];
pads.forEach(p => {
const m = new THREE.Mesh(
new THREE.BoxGeometry(3.4, 0.25, 3.4),
new THREE.MeshLambertMaterial({ color: p.color, emissive: p.color, emissiveIntensity: 0.3 })
);
m.position.set(p.x, 0.12, p.z);
worldGroup.add(m);
buyPads.push({ mesh: m, type: p.type, cd: 0 });
});
​player = createCommanderMesh();
player.position.copy(playerPos);
worldGroup.add(player);
​// Starting guard squad
const startUnits = [
{ type: 'musketeer', x: -3, z: -3 },
{ type: 'musketeer', x: 3, z: -3 },
{ type: 'grenadier', x: 0, z: -1.5 }
];
startUnits.forEach(u => {
const def = UNIT_DEFS[u.type];
const mesh = createUnitMesh(u.type, 'ally');
mesh.position.set(u.x, 0, u.z);
worldGroup.add(mesh);
const hpMult = 1 + (save.upgrades.armyHp - 1) * 0.2;
allies.push({
mesh, type: u.type, hp: def.hp * hpMult, maxHp: def.hp * hpMult,
dmg: def.dmg, range: def.range, cd: def.cd, timer: 0, spd: def.spd,
home: new THREE.Vector3(u.x, 0, u.z)
});
});
​spawnBattleWave(wave);
​$('lobby-overlay').classList.add('hidden');
$('lobby-overlay').classList.remove('flex');
$('hud-bottom').classList.remove('hidden');
$('hud-status-pill').classList.remove('hidden');
$('hud-status-pill').classList.add('flex');
$('hud-hp-wrap').classList.remove('hidden');
$('hud-hp-wrap').classList.add('flex');
$('recruit-bar').classList.remove('hidden');
$('recruit-bar').classList.add('md:flex');
$('mobile-recruit').classList.remove('hidden');
$('mobile-recruit').classList.add('flex');
$('td-panel').classList.add('hidden');
$('td-panel').classList.remove('flex');
$('action-main-icon').textContent = '⚔️';
$('action-main-sub').textContent = 'SPACE';
$('btn-skill-q').classList.remove('hidden');
$('btn-skill-e').classList.remove('hidden');
$('mode-tip-text').textContent = 'Подходи к цветным площадкам у стены, чтобы нанимать армию! Space — удар саблей.';
if (window.innerWidth >= 640) $('leaderboard').classList.remove('hidden');
updateHUD();
showToast(Волна ${wave} началась! В атаку!, '#fde047');
}
​function spawnBattleWave(w) {
waveActive = true;
waveSpawnQueue = 4 + w * 2;
waveSpawnTimer = 0.4;
if (w % 3 === 0) spawnEnemy('boss', new THREE.Vector3(0, 0, 19));
}
​function spawnEnemy(kind, pos) {
const isBoss = kind === 'boss';
const mesh = createUnitMesh(isBoss ? 'boss' : 'enemy_musk', 'enemy');
mesh.position.copy(pos);
worldGroup.add(mesh);
const baseHp = isBoss ? (260 + wave * 65) : (36 + wave * 12);
enemies.push({
mesh, kind,
hp: baseHp, maxHp: baseHp,
dmg: isBoss ? (18 + wave * 2) : (6 + wave),
spd: isBoss ? 2.1 : (2.7 + Math.min(2, wave * 0.12)),
cd: isBoss ? 1.2 : 1.4,
timer: 0,
pathIdx: 0,
reward: isBoss ? 90 : (14 + wave * 2)
});
}
​// ==================== MODE 2: TOWER DEFENSE ====================
const TD_PATH = [
new THREE.Vector3(-18, 0, 14),
new THREE.Vector3(-10, 0, 14),
new THREE.Vector3(-10, 0, 2),
new THREE.Vector3(0, 0, 2),
new THREE.Vector3(0, 0, 12),
new THREE.Vector3(10, 0, 12),
new THREE.Vector3(10, 0, -6),
new THREE.Vector3(0, 0, -6),
new THREE.Vector3(0, 0, -15)
];
​function startTD() {
currentMode = 'td';
gameOver = false;
clearWorld();
allies = []; enemies = []; projectiles = []; particles = []; coinDrops = [];
buyPads = []; tdSlots = []; obbyPlatforms = []; obbySpinners = []; obbyCheckpoints = [];
​camYaw = 0; camPitch = 0.68; camDist = 20;
wave = 0; waveActive = false; waveSpawnQueue = 0;
flagHp = 20;
playerHp = playerMaxHp = 120;
playerPos.set(0, 0, -11);
selectedTdSlot = null;
​const ground = new THREE.Mesh(new THREE.PlaneGeometry(120, 120), new THREE.MeshLambertMaterial({ map: grassTex }));
ground.rotation.x = -Math.PI / 2;
ground.receiveShadow = true;
worldGroup.add(ground);
buildFortressWall();
​// Stone road segments
const roadMat = new THREE.MeshLambertMaterial({ color: 0x94a3b8 });
for (let i = 0; i < TD_PATH.length - 1; i++) {
const a = TD_PATH[i], b = TD_PATH[i + 1];
const len = a.distanceTo(b) + 2.8;
const mid = a.clone().add(b).multiplyScalar(0.5);
const isX = Math.abs(b.x - a.x) > Math.abs(b.z - a.z);
worldGroup.add(box(isX ? len : 3.2, 0.12, isX ? 3.2 : len, roadMat, mid.x, 0.06, mid.z, false));
}
​// Royal Flag at end of path
const end = TD_PATH[TD_PATH.length - 1];
worldGroup.add(box(0.35, 5.5, 0.35, MAT.gold, end.x, 2.75, end.z));
worldGroup.add(box(2.4, 1.5, 0.15, MAT.redCoat, end.x + 1.2, 4.6, end.z));
​// Defender Slots around the path
const slotCoords = [
[-14, 10], [-6, 8], [-6, -2], [4, 6], [6, 16], [14, 8], [14, -2], [6, -10], [-5, -10], [-14, 2]
];
slotCoords.forEach(([x, z], i) => {
const pad = new THREE.Mesh(
new THREE.CylinderGeometry(1.5, 1.7, 0.25, 12),
new THREE.MeshLambertMaterial({ color: 0xfacc15, emissive: 0x854d0e, emissiveIntensity: 0.2 })
);
pad.position.set(x, 0.12, z);
worldGroup.add(pad);
tdSlots.push({ id: i, x, z, mesh: pad, occupied: false });
});
selectedTdSlot = tdSlots[0];
​player = createCommanderMesh();
player.position.copy(playerPos);
worldGroup.add(player);
​$('lobby-overlay').classList.add('hidden');
$('lobby-overlay').classList.remove('flex');
$('hud-bottom').classList.remove('hidden');
$('hud-status-pill').classList.remove('hidden');
$('hud-status-pill').classList.add('flex');
$('hud-hp-wrap').classList.remove('hidden');
$('hud-hp-wrap').classList.add('flex');
$('recruit-bar').classList.add('hidden');
$('recruit-bar').classList.remove('md:flex');
$('mobile-recruit').classList.add('hidden');
$('mobile-recruit').classList.remove('flex');
$('td-panel').classList.remove('hidden');
$('td-panel').classList.add('flex');
$('action-main-icon').textContent = '⚔️';
$('action-main-sub').textContent = 'SPACE';
$('btn-skill-q').classList.remove('hidden');
$('btn-skill-e').classList.remove('hidden');
$('mode-tip-text').textContent = 'Нажми на кнопку бойца внизу, чтобы занять слот у дороги, затем «▶ Волна»!';
updateHUD();
showToast('Поставь бойцов и нажми «▶ Волна»!', '#fde047');
}
​function buildTdUnit(type) {
const slot = tdSlots.find(s => !s.occupied);
if (!slot) { showToast('Все слоты заняты!', '#fca5a5'); return; }
const def = UNIT_DEFS[type];
const cost = def.cost + 5;
if (save.coins < cost) { showToast(Нужно 🪙${cost}!, '#fca5a5'); return; }
save.coins -= cost;
slot.occupied = true;
slot.mesh.material.color.setHex(0x22c55e);
slot.mesh.material.emissive.setHex(0x14532d);
​const mesh = createUnitMesh(type, 'ally');
mesh.position.set(slot.x, 0.25, slot.z);
worldGroup.add(mesh);
allies.push({
mesh, type, hp: 999, maxHp: 999,
dmg: type === 'cannon' ? def.dmg * (1 + (save.upgrades.cannon - 1) * 0.25) : def.dmg * 1.15,
range: type === 'musketeer' ? 14 : (type === 'cannon' ? 20 : 10),
cd: def.cd, timer: 0, spd: 0, stationary: true
});
spawnBurst(new THREE.Vector3(slot.x, 1, slot.z), 0xfacc15, 10, 5);
SFX.buy();
persist();
updateHUD();
showToast(${def.name} на позиции!, '#86efac');
}
​// ==================== MODE 3: COMMANDER OBBY ====================
function startObby() {
currentMode = 'obby';
gameOver = false;
clearWorld();
allies = []; enemies = []; projectiles = []; particles = []; coinDrops = [];
buyPads = []; tdSlots = []; obbyPlatforms = []; obbySpinners = []; obbyCheckpoints = [];
​camYaw = 0; camPitch = 0.48; camDist = 13.5;
obbyCheckpointPos.set(0, 0.5, 0);
playerPos.copy(obbyCheckpointPos);
playerVelY = 0; playerOnGround = true; playerYaw = Math.PI;
​// Sky-high floating Roblox Obby course
const colors = [0xef4444, 0xfacc15, 0xf8fafc, 0x3b82f6, 0x22c55e];
const platDefs = [
{ x: 0, y: 0, z: 0, w: 7, h: 1, d: 7, c: 0x22c55e, cp: true },
{ x: 0, y: 1.2, z: -8, w: 4.5, h: 1, d: 4.5, c: colors[0] },
{ x: 0, y: 2.5, z: -15, w: 4.5, h: 1, d: 4.5, c: colors[1], spinner: true },
{ x: 4.5, y: 3.8, z: -21, w: 4.2, h: 1, d: 4.2, c: colors[2] },
{ x: 0, y: 5.0, z: -27, w: 6, h: 1, d: 6, c: 0x22c55e, cp: true },
{ x: -5, y: 6.2, z: -34, w: 4.2, h: 1, d: 4.2, c: colors[0], moveX: 4 },
{ x: 0, y: 7.4, z: -41, w: 4.5, h: 1, d: 4.5, c: colors[3], spinner: true },
{ x: 5, y: 8.6, z: -48, w: 4.2, h: 1, d: 4.2, c: colors[1], moveX: 3.5 },
{ x: 0, y: 9.8, z: -56, w: 9, h: 1.2, d: 9, c: 0xfacc15, finish: true }
];
​platDefs.forEach((p, idx) => {
const m = new THREE.Mesh(
new THREE.BoxGeometry(p.w, p.h, p.d),
new THREE.MeshLambertMaterial({ color: p.c })
);
m.position.set(p.x, p.y - p.h / 2, p.z);
m.receiveShadow = true;
worldGroup.add(m);
const plat = { mesh: m, baseX: p.x, y: p.y, w: p.w, d: p.d, z: p.z, moveX: p.moveX || 0, phase: idx * 1.1, cp: !!p.cp, finish: !!p.finish };
obbyPlatforms.push(plat);
if (p.cp) obbyCheckpoints.push(plat);
​if (p.spinner) {
const sp = new THREE.Mesh(new THREE.BoxGeometry(p.w + 2.2, 0.5, 0.55), MAT.redCoat);
sp.position.set(p.x, p.y + 0.55, p.z);
worldGroup.add(sp);
obbySpinners.push({ mesh: sp, center: new THREE.Vector3(p.x, p.y + 0.55, p.z), len: p.w + 2.2 });
}
if (p.finish) {
obbyCrown = new THREE.Group();
obbyCrown.position.set(p.x, p.y + 1.8, p.z);
obbyCrown.add(box(1.5, 0.45, 1.5, MAT.gold, 0, 0, 0));
obbyCrown.add(box(0.35, 0.65, 0.35, MAT.gold, -0.55, 0.5, 0.55));
obbyCrown.add(box(0.35, 0.65, 0.35, MAT.gold, 0.55, 0.5, 0.55));
obbyCrown.add(box(0.35, 0.65, 0.35, MAT.gold, 0, 0.7, -0.55));
obbyCrown.add(box(0.3, 0.3, 0.3, MAT.redCoat, 0, 0.35, 0.65));
worldGroup.add(obbyCrown);
}
});
​player = createCommanderMesh();
player.position.copy(playerPos);
worldGroup.add(player);
​$('lobby-overlay').classList.add('hidden');
$('lobby-overlay').classList.remove('flex');
$('hud-bottom').classList.remove('hidden');
$('hud-status-pill').classList.remove('hidden');
$('hud-status-pill').classList.add('flex');
$('hud-hp-wrap').classList.add('hidden');
$('recruit-bar').classList.add('hidden');
$('recruit-bar').classList.remove('md:flex');
$('mobile-recruit').classList.add('hidden');
$('mobile-recruit').classList.remove('flex');
$('td-panel').classList.add('hidden');
$('td-panel').classList.remove('flex');
$('action-main-icon').textContent = '⬆️';
$('action-main-sub').textContent = 'JUMP';
$('btn-skill-q').classList.add('hidden');
$('btn-skill-e').classList.add('hidden');
$('mode-tip-text').textContent = 'Прыгай на Space до Золотой Короны! Уворачивайся от красных балок.';
updateHUD();
showToast('Допрыгни до Золотой Короны!', '#fde047');
}
​// ==================== COMBAT & SKILLS ====================
function doSlash() {
if (slashTimer > 0) return;
slashTimer = 0.32;
SFX.slash();
const dmg = 26 + (save.upgrades.saber - 1) * 10;
const hitRange = 4.2;
let hits = 0;
enemies.forEach(en => {
if (en.mesh.position.distanceTo(playerPos) <= hitRange) {
en.hp -= dmg;
hits++;
spawnBurst(en.mesh.position.clone().add(new THREE.Vector3(0, 1.4, 0)), 0xfacc15, 6, 4);
}
});
if (hits > 0) SFX.hit();
}
​function doRally() {
if (cdQ > 0) return;
cdQ = 10;
rallyBuffTimer = 5;
SFX.rally();
allies.forEach(a => { a.hp = Math.min(a.maxHp, a.hp + a.maxHp * 0.35); });
playerHp = Math.min(playerMaxHp, playerHp + 25);
spawnBurst(playerPos.clone().add(new THREE.Vector3(0, 1.8, 0)), 0xfacc15, 16, 8);
showToast('🎺 ВПЕРЁД, ГВАРДИЯ! (+Скорость и лечение)', '#fde047');
}
​function doBarrage() {
if (cdE > 0) return;
cdE = 14;
SFX.cannon();
const dmg = 60 + (save.upgrades.cannon - 1) * 20;
const targets = enemies.slice(0, 5);
if (targets.length === 0) {
spawnBurst(playerPos.clone().add(new THREE.Vector3(0, 1, 8)), 0xf97316, 18, 9);
} else {
targets.forEach(t => {
spawnBurst(t.mesh.position.clone().add(new THREE.Vector3(0, 1.2, 0)), 0xf97316, 18, 9);
enemies.forEach(en => {
if (en.mesh.position.distanceTo(t.mesh.position) <= 5.5) en.hp -= dmg;
});
});
}
showToast('💣 АРТИЛЛЕРИЙСКИЙ ЗАЛП!', '#38bdf8');
}
​function doJump() {
if (playerOnGround || coyoteTimer > 0) {
playerVelY = 12.4 + (save.upgrades.speed - 1) * 0.35;
playerOnGround = false;
coyoteTimer = 0;
jumpBufferTimer = 0;
SFX.jump();
}
}
​function fireProjectile(fromPos, target, dmg, isCannon = false) {
const m = new THREE.Mesh(
new THREE.SphereGeometry(isCannon ? 0.34 : 0.14, 8, 8),
isCannon ? MAT.iron : MAT.gold
);
m.position.copy(fromPos).add(new THREE.Vector3(0, 1.2, 0));
worldGroup.add(m);
const dir = target.mesh.position.clone().sub(fromPos).normalize();
projectiles.push({
mesh: m,
vel: dir.multiplyScalar(isCannon ? 18 : 28),
dmg, isCannon, life: 1.5
});
}
​// ==================== SHOW RESULT ====================
function showResult(win, title, desc) {
gameOver = true;
$('result-emoji').textContent = win ? '👑' : '💥';
$('result-title').textContent = title;
$('result-desc').textContent = desc;
$('result-modal').classList.remove('hidden');
$('result-modal').classList.add('flex');
if (win) SFX.win();
}
​// ==================== MAIN GAME LOOP ====================
let lastTime = performance.now();
let clockT = 0;
​function animate(now) {
requestAnimationFrame(animate);
const dt = Math.min(0.05, (now - lastTime) / 1000);
lastTime = now;
clockT += dt;
​// Move clouds
clouds.forEach(c => {
c.g.position.x += c.spd * dt;
if (c.g.position.x > 60) c.g.position.x = -60;
});
​if (currentMode === 'lobby') {
// Orbit camera around Commander parade
camera.position.set(Math.sin(clockT * 0.25) * 14, 6.2, -2 + Math.cos(clockT * 0.25) * 14);
camera.lookAt(0, 2.0, -3.5);
if (player) player.rotation.y = Math.sin(clockT * 0.7) * 0.22;
renderer.render(scene, camera);
return;
}
​if (paused || gameOver) {
renderer.render(scene, camera);
return;
}
​// Cooldowns
if (cdQ > 0) {
cdQ = Math.max(0, cdQ - dt);
$('cd-q').textContent = Math.ceil(cdQ);
$('cd-q').classList.toggle('hidden', cdQ <= 0);
}
if (cdE > 0) {
cdE = Math.max(0, cdE - dt);
$('cd-e').textContent = Math.ceil(cdE);
$('cd-e').classList.toggle('hidden', cdE <= 0);
}
if (rallyBuffTimer > 0) rallyBuffTimer = Math.max(0, rallyBuffTimer - dt);
if (slashTimer > 0) {
slashTimer = Math.max(0, slashTimer - dt);
if (player && player.userData.armR) {
player.userData.armR.rotation.x = -Math.sin((slashTimer / 0.32) * Math.PI) * 1.9;
}
} else if (player && player.userData.armR) {
player.userData.armR.rotation.x = 0;
}
​// Camera keyboard/button rotation (works simultaneously with movement & actions)
if (keys['KeyJ'] || keys['BracketLeft'] || camRotLeft) camYaw += 2.1 * dt;
if (keys['KeyL'] || keys['BracketRight'] || camRotRight) camYaw -= 2.1 * dt;
​// Continuous hold-to-attack / hold-to-jump while moving
if (holdMainAction) {
if (currentMode === 'obby') {
jumpBufferTimer = 0.14;
} else {
doSlash();
}
}
​// Player movement input (camera-relative!)
let rx = joyVec.x, rz = joyVec.y;
if (keys['KeyW'] || keys['ArrowUp']) rz -= 1;
if (keys['KeyS'] || keys['ArrowDown']) rz += 1;
if (keys['KeyA'] || keys['ArrowLeft']) rx -= 1;
if (keys['KeyD'] || keys['ArrowRight']) rx += 1;
const mag = Math.hypot(rx, rz);
if (mag > 0.05) {
rx /= Math.max(1, mag);
rz /= Math.max(1, mag);
// Transform input vector by camera yaw
const sinY = Math.sin(camYaw);
const cosY = Math.cos(camYaw);
const wx = rx * cosY + rz * sinY;
const wz = -rx * sinY + rz * cosY;
​const spd = (currentMode === 'obby' ? 8.6 : 9.4) * (1 + (save.upgrades.speed - 1) * 0.1) * (rallyBuffTimer > 0 ? 1.35 : 1);
playerPos.x += wx * spd * dt;
playerPos.z += wz * spd * dt;
if (currentMode !== 'obby') {
playerPos.x = Math.max(-20, Math.min(20, playerPos.x));
playerPos.z = Math.max(-18.5, Math.min(20, playerPos.z));
}
playerYaw = Math.atan2(wx, wz);
// Walking leg swing (independent of right-arm saber swing!)
const swing = Math.sin(clockT * 12) * 0.58;
player.userData.legL.rotation.x = swing;
player.userData.legR.rotation.x = -swing;
if (player.userData.armL) player.userData.armL.rotation.x = -swing * 0.7;
} else {
player.userData.legL.rotation.x = 0;
player.userData.legR.rotation.x = 0;
if (player.userData.armL) player.userData.armL.rotation.x = 0;
}
​// Mode-specific updates
if (currentMode === 'obby') {
updateObby(dt);
} else {
updateBattleOrTD(dt);
}
​player.position.copy(playerPos);
player.rotation.y = playerYaw;
​// Camera follow with orbit yaw, pitch & zoom
const effDist = currentMode === 'obby' ? Math.min(camDist, 14.5) : camDist;
const horiz = Math.cos(camPitch) * effDist;
const vert = Math.sin(camPitch) * effDist;
const desiredCam = new THREE.Vector3(
playerPos.x + Math.sin(camYaw) * horiz,
playerPos.y + vert + 1.8,
playerPos.z + Math.cos(camYaw) * horiz
);
camera.position.lerp(desiredCam, 0.14);
camera.lookAt(playerPos.x, playerPos.y + 1.4, playerPos.z);
​// Update particles
for (let i = particles.length - 1; i >= 0; i--) {
const p = particles[i];
p.life -= dt;
p.vy -= 18 * dt;
p.mesh.position.x += p.vx * dt;
p.mesh.position.y += p.vy * dt;
p.mesh.position.z += p.vz * dt;
if (p.life <= 0) { worldGroup.remove(p.mesh); particles.splice(i, 1); }
}
​renderer.render(scene, camera);
}
​function updateObby(dt) {
// Move platforms
obbyPlatforms.forEach(p => {
if (p.moveX) {
const nx = p.baseX + Math.sin(clockT * 1.4 + p.phase) * p.moveX;
p.mesh.position.x = nx;
}
});
// Coyote time & jump buffer for buttery-smooth running jumps
if (playerOnGround) coyoteTimer = 0.14;
else coyoteTimer = Math.max(0, coyoteTimer - dt);
if (jumpBufferTimer > 0) jumpBufferTimer = Math.max(0, jumpBufferTimer - dt);
​// Gravity & platform landing
playerVelY -= 28 * dt;
const prevY = playerPos.y;
playerPos.y += playerVelY * dt;
playerOnGround = false;
​obbyPlatforms.forEach(p => {
const px = p.mesh.position.x;
if (Math.abs(playerPos.x - px) < p.w / 2 + 0.35 && Math.abs(playerPos.z - p.z) < p.d / 2 + 0.35) {
if (prevY >= p.y - 0.5 && playerPos.y <= p.y && playerVelY <= 0) {
playerPos.y = p.y;
playerVelY = 0;
playerOnGround = true;
coyoteTimer = 0.14;
if (jumpBufferTimer > 0) doJump();
if (p.cp && obbyCheckpointPos.distanceTo(new THREE.Vector3(px, p.y, p.z)) > 1.5) {
obbyCheckpointPos.set(px, p.y + 0.2, p.z);
SFX.check();
showToast('Чекпоинт сохранён!', '#86efac');
}
if (p.finish) {
save.coins += 180;
save.crowns += 1;
save.score += 300;
persist();
updateHUD();
renderLeaderboard();
spawnBurst(playerPos.clone().add(new THREE.Vector3(0, 2, 0)), 0xfacc15, 28, 10);
showResult(true, 'КОРОНА ТВОЯ!', 'Ты прошёл небесное обби полководца и получил +180 🪙 и +1 👑!');
}
}
}
});
​// Spinners collision
obbySpinners.forEach(s => {
s.mesh.rotation.y += 2.2 * dt;
const dist = Math.hypot(playerPos.x - s.center.x, playerPos.z - s.center.z);
if (dist < s.len / 2 && Math.abs(playerPos.y - (s.center.y - 0.55)) < 1.1) {
// Knockback gently to checkpoint
playerPos.copy(obbyCheckpointPos);
playerVelY = 0;
SFX.hit();
showToast('Задело балкой! Возврат на чекпоинт.', '#fca5a5');
}
});
​if (obbyCrown) obbyCrown.rotation.y += 2 * dt;
​if (playerPos.y < -12) {
playerPos.copy(obbyCheckpointPos);
playerVelY = 0;
SFX.hit();
}
​$('hud-wave-text').textContent = 'Обби';
$('hud-army-text').textContent = Высота: ${Math.max(0, Math.round(playerPos.y))}м;
}
​function updateBattleOrTD(dt) {
// Check Tycoon buy pads (Battle mode)
if (currentMode === 'battle') {
buyPads.forEach(pad => {
if (pad.cd > 0) pad.cd -= dt;
const dist = Math.hypot(playerPos.x - pad.mesh.position.x, playerPos.z - pad.mesh.position.z);
if (dist < 2.1 && pad.cd <= 0) {
pad.cd = 1.6;
recruitAlly(pad.type);
}
});
}
​// Spawn queue
if (waveActive && waveSpawnQueue > 0) {
waveSpawnTimer -= dt;
if (waveSpawnTimer <= 0) {
waveSpawnQueue--;
waveSpawnTimer = currentMode === 'td' ? 1.15 : 1.0;
if (currentMode === 'td') {
spawnEnemy('enemy_musk', TD_PATH[0].clone());
} else {
spawnEnemy('enemy_musk', new THREE.Vector3((Math.random() - 0.5) * 32, 0, 19));
}
}
}
​// Check wave completion
if (waveActive && waveSpawnQueue <= 0 && enemies.length === 0) {
waveActive = false;
const bonus = 50 + wave * 20;
save.coins += bonus;
save.score += 100 + wave * 30;
if (wave % 3 === 0) save.crowns += 1;
persist();
updateHUD();
renderLeaderboard();
SFX.win();
showToast(Волна ${wave} пройдена! +🪙${bonus}, '#86efac');
if (currentMode === 'battle') {
wave++;
setTimeout(() => { if (currentMode === 'battle' && !gameOver) spawnBattleWave(wave); }, 2000);
}
}
​const reloadMult = 1 + (save.upgrades.reload - 1) * 0.14;
const buffMult = rallyBuffTimer > 0 ? 1.35 : 1;
​// Update Allies
for (let i = allies.length - 1; i >= 0; i--) {
const a = allies[i];
if (a.hp <= 0) {
worldGroup.remove(a.mesh);
allies.splice(i, 1);
continue;
}
a.timer -= dt * reloadMult * buffMult;
// Find nearest enemy
let nearest = null, bestD = 999;
enemies.forEach(e => {
const d = a.mesh.position.distanceTo(e.mesh.position);
if (d < bestD) { bestD = d; nearest = e; }
});
​if (nearest) {
const dx = nearest.mesh.position.x - a.mesh.position.x;
const dz = nearest.mesh.position.z - a.mesh.position.z;
a.mesh.rotation.y = Math.atan2(dx, dz);
if (bestD > a.range && !a.stationary && a.spd > 0) {
a.mesh.position.x += (dx / bestD) * a.spd * buffMult * dt;
a.mesh.position.z += (dz / bestD) * a.spd * buffMult * dt;
} else if (bestD <= a.range && a.timer <= 0) {
a.timer = a.cd;
if (a.type === 'musketeer') {
fireProjectile(a.mesh.position, nearest, a.dmg, false);
SFX.musket();
} else if (a.type === 'cannon') {
fireProjectile(a.mesh.position, nearest, a.dmg, true);
SFX.cannon();
} else {
nearest.hp -= a.dmg;
spawnBurst(nearest.mesh.position.clone().add(new THREE.Vector3(0, 1.2, 0)), 0xffffff, 4, 3);
}
}
} else if (!a.stationary && a.spd > 0) {
// Follow Commander loosely
const distP = a.mesh.position.distanceTo(playerPos);
if (distP > 4.5) {
const dir = playerPos.clone().sub(a.mesh.position).normalize();
a.mesh.position.x += dir.x * a.spd * 0.85 * dt;
a.mesh.position.z += dir.z * a.spd * 0.85 * dt;
a.mesh.rotation.y = Math.atan2(dir.x, dir.z);
}
}
}
​// Update Projectiles
for (let i = projectiles.length - 1; i >= 0; i--) {
const pr = projectiles[i];
pr.life -= dt;
pr.mesh.position.addScaledVector(pr.vel, dt);
let hit = false;
for (const e of enemies) {
if (pr.mesh.position.distanceTo(e.mesh.position.clone().add(new THREE.Vector3(0, 1.2, 0))) < (pr.isCannon ? 1.8 : 1.0)) {
if (pr.isCannon) {
const rad = 4.2 + (save.upgrades.cannon - 1) * 0.4;
enemies.forEach(en => { if (en.mesh.position.distanceTo(e.mesh.position) <= rad) en.hp -= pr.dmg; });
spawnBurst(pr.mesh.position, 0xf97316, 12, 7);
} else {
e.hp -= pr.dmg;
spawnBurst(pr.mesh.position, 0xfde047, 4, 3);
}
hit = true;
break;
}
}
if (hit || pr.life <= 0) { worldGroup.remove(pr.mesh); projectiles.splice(i, 1); }
}
​// Update Enemies
for (let i = enemies.length - 1; i >= 0; i--) {
const e = enemies[i];
if (e.hp <= 0) {
spawnCoin(e.mesh.position, e.reward);
spawnBurst(e.mesh.position.clone().add(new THREE.Vector3(0, 1.2, 0)), 0x3b82f6, 8, 5);
save.score += e.kind === 'boss' ? 120 : 15;
worldGroup.remove(e.mesh);
enemies.splice(i, 1);
continue;
}
​// HP bar update
if (e.mesh.userData.hpFill) {
const ratio = Math.max(0.01, e.hp / e.maxHp);
e.mesh.userData.hpFill.scale.x = ratio;
e.mesh.userData.hpBg.lookAt(camera.position);
}
​if (currentMode === 'td') {
const wp = TD_PATH[e.pathIdx];
if (wp) {
const dx = wp.x - e.mesh.position.x, dz = wp.z - e.mesh.position.z;
const dist = Math.hypot(dx, dz);
if (dist < 0.6) {
e.pathIdx++;
} else {
e.mesh.position.x += (dx / dist) * e.spd * dt;
e.mesh.position.z += (dz / dist) * e.spd * dt;
e.mesh.rotation.y = Math.atan2(dx, dz);
}
} else {
// Reached Royal Flag!
flagHp -= e.kind === 'boss' ? 5 : 1;
worldGroup.remove(e.mesh);
enemies.splice(i, 1);
SFX.hit();
if (flagHp <= 0) {
showResult(false, 'ФОРТ ПАЛ', Ты продержался ${wave} волн! Улучши казарму и попробуй снова.);
}
}
} else {
// Battle mode: chase nearest ally or Commander
let targetPos = playerPos, targetObj = null;
let bestD = e.mesh.position.distanceTo(playerPos);
allies.forEach(a => {
const d = e.mesh.position.distanceTo(a.mesh.position);
if (d < bestD) { bestD = d; targetPos = a.mesh.position; targetObj = a; }
});
const dx = targetPos.x - e.mesh.position.x, dz = targetPos.z - e.mesh.position.z;
e.mesh.rotation.y = Math.atan2(dx, dz);
e.timer -= dt;
if (bestD > 2.2) {
e.mesh.position.x += (dx / bestD) * e.spd * dt;
e.mesh.position.z += (dz / bestD) * e.spd * dt;
} else if (e.timer <= 0) {
e.timer = e.cd;
if (targetObj) targetObj.hp -= e.dmg;
else {
playerHp -= e.dmg;
SFX.hit();
if (playerHp <= 0) {
showResult(false, 'ПОЛКОВОДЕЦ РАНЕН', Ты отразил ${wave - 1} волн! Укрепи армию в Казарме и вернись в бой!);
}
}
}
}
}
​// Coin pickups
for (let i = coinDrops.length - 1; i >= 0; i--) {
const c = coinDrops[i];
c.t += dt;
c.mesh.rotation.x += dt * 3;
c.mesh.position.y = 0.65 + Math.sin(c.t * 4) * 0.14;
const distP = c.mesh.position.distanceTo(playerPos);
if (distP < 5.2) {
// Magnet pull
const dir = playerPos.clone().sub(c.mesh.position).normalize();
c.mesh.position.addScaledVector(dir, 14 * dt);
}
if (distP < 1.8) {
save.coins += c.value;
persist();
updateHUD();
SFX.coin();
worldGroup.remove(c.mesh);
coinDrops.splice(i, 1);
}
}
​$('hud-wave-text').textContent = Волна ${wave};
$('hud-army-text').textContent = Армия: ${allies.length};
$('hud-hp-text').textContent = currentMode === 'td' ? 🚩 ${flagHp}/20 : ❤️ ${Math.max(0, Math.round(playerHp))};
}
​// ==================== UI EVENT WIRING ====================
document.querySelectorAll('[data-start-mode]').forEach(el => {
el.addEventListener('click', (e) => {
e.stopPropagation();
ensureAudio();
const m = el.getAttribute('data-start-mode');
if (m === 'battle') startBattle();
else if (m === 'td') startTD();
else if (m === 'obby') startObby();
});
});
​$('btn-home').addEventListener('click', () => { ensureAudio(); enterLobby(); });
$('btn-result-lobby').addEventListener('click', enterLobby);
$('btn-result-retry').addEventListener('click', () => {
$('result-modal').classList.add('hidden');
$('result-modal').classList.remove('flex');
if (currentMode === 'battle') startBattle();
else if (currentMode === 'td') startTD();
else if (currentMode === 'obby') startObby();
});
​$('btn-shop').addEventListener('click', () => {
ensureAudio();
renderShop();
$('shop-modal').classList.remove('hidden');
$('shop-modal').classList.add('flex');
});
$('btn-close-shop').addEventListener('click', () => {
$('shop-modal').classList.add('hidden');
$('shop-modal').classList.remove('flex');
});
​$('btn-lb-toggle').addEventListener('click', () => {
$('leaderboard').classList.toggle('hidden');
});
​$('btn-mute').addEventListener('click', () => {
muted = !muted;
$('mute-icon').textContent = muted ? '🔇' : '🔊';
});
​$('nick-input').value = save.nick || 'Полководец';
$('nick-input').addEventListener('input', (e) => {
save.nick = e.target.value.trim() || 'Полководец';
persist();
updateHUD();
renderLeaderboard();
});
​// Fullscreen + Landscape horizontal lock helper
$('btn-fullscreen').addEventListener('click', async () => {
ensureAudio();
const docEl = document.documentElement;
try {
if (!document.fullscreenElement && !document.webkitFullscreenElement) {
if (docEl.requestFullscreen) await docEl.requestFullscreen();
else if (docEl.webkitRequestFullscreen) docEl.webkitRequestFullscreen();
if (screen.orientation && screen.orientation.lock) {
screen.orientation.lock('landscape').catch(() => {});
}
showToast('Полный экран включён!', '#86efac');
} else {
if (document.exitFullscreen) await document.exitFullscreen();
else if (document.webkitExitFullscreen) document.webkitExitFullscreen();
}
} catch (e) {
showToast('Разверни окно или поверни экран горизонтально!', '#fde047');
}
setTimeout(resize, 150);
});
​// Camera rotate buttons (holdable, works simultaneously with movement!)
const bindHold = (el, onDown, onUp) => {
el.addEventListener('pointerdown', (e) => { e.stopPropagation(); ensureAudio(); onDown(); });
el.addEventListener('pointerup', onUp);
el.addEventListener('pointercancel', onUp);
el.addEventListener('pointerleave', onUp);
};
bindHold((&#39;btn-cam-left&#39;), () =&gt; { camRotLeft = true; }, () =&gt; { camRotLeft = false; });
bindHold(('btn-cam-right'), () => { camRotRight = true; }, () => { camRotRight = false; });
​// Main action button (multi-touch safe + holdable while running!)
bindHold($('btn-action-main'), () => {
holdMainAction = true;
if (currentMode === 'obby') { jumpBufferTimer = 0.16; doJump(); }
else doSlash();
}, () => { holdMainAction = false; });
​$('btn-skill-q').addEventListener('pointerdown', (e) => { e.stopPropagation(); ensureAudio(); doRally(); });
$('btn-skill-e').addEventListener('pointerdown', (e) => { e.stopPropagation(); ensureAudio(); doBarrage(); });
​document.querySelectorAll('[data-recruit]').forEach(btn => {
btn.addEventListener('click', () => { ensureAudio(); recruitAlly(btn.getAttribute('data-recruit')); });
});
document.querySelectorAll('[data-td-build]').forEach(btn => {
btn.addEventListener('click', () => { ensureAudio(); buildTdUnit(btn.getAttribute('data-td-build')); });
});
$('btn-td-next-wave').addEventListener('click', () => {
ensureAudio();
if (waveActive) { showToast('Волна уже идёт!', '#fde047'); return; }
wave++;
waveActive = true;
waveSpawnQueue = 5 + wave * 2;
waveSpawnTimer = 0.2;
if (wave % 3 === 0) spawnEnemy('boss', TD_PATH[0].clone());
showToast(Волна ${wave} пошла!, '#fde047');
});
​// Start
window.onload = () => {
updateHUD();
renderLeaderboard();
enterLobby();
requestAnimationFrame(animate);
};
})();
</script>
</body>
</html>