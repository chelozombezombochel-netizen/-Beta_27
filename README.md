<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>Комбинация фигур</title>
<style>
  :root {
    /* Запасное значение на случай, если JS не подхватится */
    --cell: 34px;
  }

  html, body {
    height: 100%;
  }
  body {
    font-family: Arial, sans-serif;
    background: #1a1a2e;
    color: #fff;
    display: flex;
    flex-direction: column;
    align-items: center;
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    touch-action: manipulation;
    -webkit-tap-highlight-color: transparent;
  }

  /* ===== Эффекты на фоне главного меню ===== */
  #menu-anim {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 0;
    overflow: hidden;
  }
  #menu-anim .fl {
    position: absolute;
    opacity: 0.85;
  }
  #menu-anim .dot {
    position: absolute;
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: #ffd54f;
    animation: twinkle 4s ease-in-out infinite;
  }

  .fl-x {
    color: #e94560;
    font-size: 64px;
    font-weight: bold;
    top: 20%; left: 16%;
    animation: drift 13s ease-in-out infinite;
  }
  .fl-o {
    color: #4fc3f7;
    font-size: 72px;
    font-weight: bold;
    top: 58%; left: 7%;
    animation: driftAlt 16s ease-in-out infinite;
    animation-delay: -4s;
  }
  .fl-t { top: 72%; left: 26%; width: 64px; height: 64px; animation: drift 14s ease-in-out infinite; animation-delay: -7s; }
  .fl-s { top: 10%; left: 5%;  width: 56px; height: 56px; animation: driftAlt 15s ease-in-out infinite; animation-delay: -9s; }
  .fl-t svg polygon { fill: none; stroke: #2e7d32; stroke-width: 2.5; }
  .fl-s svg rect    { fill: none; stroke: #9c27b0; stroke-width: 2.5; }

  .fl-d { top: 34%; right: 28%; width: 44px; height: 44px; animation: driftAlt 18s ease-in-out infinite; animation-delay: -5s; }
  .fl-d svg polygon { fill: #0b0b0b; stroke: #39ff14; stroke-width: 2.5; }

  .fl-p { top: 12%; left: 30%; width: 48px; height: 48px; animation: drift 17s ease-in-out infinite; animation-delay: -3s; }

  .fl-x2 {
    color: #e94560;
    font-size: 30px;
    font-weight: bold;
    top: 14%; right: 8%;
    opacity: 0.55;
    animation: pulse 7s ease-in-out infinite;
  }
  .fl-o2 {
    color: #4fc3f7;
    font-size: 26px;
    font-weight: bold;
    bottom: 18%; right: 14%;
    opacity: 0.5;
    animation: pulse 9s ease-in-out infinite;
    animation-delay: -3s;
  }
  .fl-t2 { top: 40%; right: 6%; width: 34px; height: 34px; opacity: 0.55; animation: driftAlt 11s ease-in-out infinite; animation-delay: -2s; }
  .fl-s2 { bottom: 8%; left: 12%; width: 30px; height: 30px; opacity: 0.5; animation: drift 12s ease-in-out infinite; animation-delay: -5s; }
  .fl-t2 svg polygon { fill: none; stroke: #2e7d32; stroke-width: 2.5; }
  .fl-s2 svg rect    { fill: none; stroke: #9c27b0; stroke-width: 2.5; }

  .fl-s-big { top: 30%; right: 22%; width: 200px; height: 200px; opacity: 0.06; animation: driftAlt 30s ease-in-out infinite; }
  .fl-s-big svg rect { fill: none; stroke: #9c27b0; stroke-width: 1; }

  .d1 { top: 25%; left: 40%; animation-delay: 0s; }
  .d2 { top: 65%; left: 48%; animation-delay: 1.2s; }
  .d3 { top: 35%; right: 30%; animation-delay: 2.1s; }
  .d4 { top: 80%; left: 60%; animation-delay: 0.7s; }
  .d5 { top: 10%; left: 55%; animation-delay: 2.8s; }
  .d6 { bottom: 30%; right: 40%; animation-delay: 1.8s; }
  .d7 { top: 50%; left: 2%;  animation-delay: 3.4s; }

  @keyframes drift {
    0%   { transform: translate(0, 0) rotate(0deg) scale(1); }
    25%  { transform: translate(30px, -25px) rotate(90deg) scale(1.08); }
    50%  { transform: translate(-15px, 30px) rotate(180deg) scale(0.95); }
    75%  { transform: translate(-35px, -15px) rotate(270deg) scale(1.05); }
    100% { transform: translate(0, 0) rotate(360deg) scale(1); }
  }
  @keyframes driftAlt {
    0%   { transform: translate(0, 0) rotate(0deg) scale(1); }
    25%  { transform: translate(-28px, 22px) rotate(-90deg) scale(1.06); }
    50%  { transform: translate(20px, -30px) rotate(-180deg) scale(0.94); }
    75%  { transform: translate(32px, 18px) rotate(-270deg) scale(1.04); }
    100% { transform: translate(0, 0) rotate(-360deg) scale(1); }
  }
  @keyframes pulse {
    0%, 100% { transform: scale(1) translateY(0); opacity: 0.5; }
    50%      { transform: scale(1.25) translateY(-14px); opacity: 0.9; }
  }
  @keyframes twinkle {
    0%, 100% { opacity: 0.1; transform: scale(0.6); }
    50%      { opacity: 0.9; transform: scale(1.3); }
  }

  /* ===== Аккаунт ===== */
  #account {
    display: none;
    text-align: center;
    margin: auto;
    padding: 0 12px;
    box-sizing: border-box;
  }
  #account h2 { font-size: 26px; margin: 0 0 12px; }
  #account .acc-device {
    font-size: 13px;
    color: #7f8ab0;
    margin-bottom: 20px;
    max-width: 360px;
  }
  #acc-name {
    width: 260px;
    max-width: 86vw;
    padding: 12px 14px;
    font-size: 18px;
    font-family: Arial, sans-serif;
    background: #0f1830;
    color: #fff;
    border: 2px solid #24356b;
    border-radius: 10px;
    outline: none;
    box-sizing: border-box;
    text-align: center;
  }
  #acc-name:focus { border-color: #e94560; }
  #acc-err {
    font-size: 14px;
    color: #ff8a80;
    height: 20px;
    margin-top: 8px;
  }
  #acc-hello {
    font-size: 15px;
    color: #ffd54f;
    margin: 14px 0 4px;
    height: 20px;
  }
  #acc-id {
    font-size: 12px;
    color: #5a637a;
    margin-top: 6px;
  }

  /* ===== Главное меню ===== */
  #menu {
    text-align: center;
    margin: auto;
    position: relative;
    z-index: 1;
    padding: 20px 0;
  }
  #menu h1 { font-size: 32px; margin: 0 0 8px; }
  #acc-info {
    font-size: 15px;
    color: #aab6d4;
    margin-bottom: 4px;
  }
  #acc-info b { color: #ffd54f; }
  #acc-info button {
    background: none;
    border: none;
    color: #4fc3f7;
    font-size: 14px;
    cursor: pointer;
    text-decoration: underline;
    padding: 0;
    margin-left: 8px;
    font-family: Arial, sans-serif;
  }
  #wallet-info {
    font-size: 16px;
    color: #ffd54f;
    margin-bottom: 24px;
  }
  #wallet-info .buy-hint {
    font-size: 13px;
    color: #7f8ab0;
    margin-top: 3px;
  }

  .menu-btn {
    display: block;
    width: 280px;
    margin: 0 auto 14px;
    padding: 14px 0;
    font-size: 18px;
    font-family: Arial, sans-serif;
    border: none;
    border-radius: 10px;
    background: #16213e;
    color: #fff;
    cursor: pointer;
    transition: background 0.15s, transform 0.1s;
  }
  .menu-btn:hover { background: #24356b; transform: scale(1.03); }
  .menu-btn:active { transform: scale(0.98); }
  .menu-btn.primary { background: #e94560; }
  .menu-btn.primary:hover { background: #ff6b81; }
  .menu-btn.shop { background: #5c3d10; }
  .menu-btn.shop:hover { background: #8a5a12; }
  /* Маленькая кнопка для неигровых вещей */
  .menu-btn.mini {
    width: 160px;
    padding: 8px 0;
    font-size: 14px;
    margin-bottom: 10px;
  }

  #menu-msg {
    margin-top: 14px;
    font-size: 15px;
    color: #ffd54f;
    height: 20px;
  }

  /* ===== Экраны настройки ===== */
  .setup-screen {
    display: none;
    text-align: center;
    margin: auto;
    padding: 20px 12px;
    box-sizing: border-box;
  }
  .setup-screen h2 { font-size: 26px; margin: 0 0 20px; }
  .setup-label { font-size: 18px; margin: 10px 0 8px; color: #aab6d4; }

  .count-btn {
    width: 70px;
    padding: 10px 0;
    margin: 0 6px;
    font-size: 18px;
    font-family: Arial, sans-serif;
    border: none;
    border-radius: 8px;
    background: #16213e;
    color: #fff;
    cursor: pointer;
    transition: background 0.15s;
    white-space: nowrap;
  }
  .count-btn[data-diff] {
    width: 130px;
    margin: 0 8px;
  }
  .count-btn:hover { background: #24356b; }
  .count-btn.active { background: #e94560; }
  .count-btn.active:hover { background: #ff6b81; }

  .player-row {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    margin: 10px 0;
    font-size: 18px;
    flex-wrap: wrap;
  }
  .player-row .who-bot { color: #4fc3f7; }
  .player-row .who-you { color: #ffd54f; }
  .player-name {
    width: 130px;
    padding: 7px 10px;
    font-size: 15px;
    font-family: Arial, sans-serif;
    background: #0f1830;
    color: #fff;
    border: 1px solid #24356b;
    border-radius: 8px;
    outline: none;
  }
  .player-name:focus { border-color: #e94560; }

  .fig-btn {
    width: 46px;
    height: 46px;
    padding: 0;
    border: 2px solid #16213e;
    border-radius: 8px;
    background: #16213e;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: border-color 0.15s, background 0.15s;
    position: relative;
  }
  .fig-btn:hover { background: #24356b; }
  .fig-btn.active { border-color: #ffd54f; background: #24356b; }
  .fig-btn svg { width: 24px; height: 24px; }
  .fig-btn.x { color: #e94560; font-size: 20px; font-weight: bold; }
  .fig-btn.o { color: #4fc3f7; font-size: 20px; font-weight: bold; }
  .fig-btn.t svg polygon { fill: none; stroke: #2e7d32; stroke-width: 3; }
  .fig-btn.s svg rect { fill: none; stroke: #9c27b0; stroke-width: 3; }

  /* Ромб: чёрный с ярко-зелёной обводкой, везде */
  svg.diamond polygon {
    fill: #0b0b0b;
    stroke: #39ff14;
    stroke-width: 2.5;
  }

  /* Пятиугольник: оранжевая обводка, везде */
  svg.pent polygon {
    fill: none;
    stroke: #ff9800;
    stroke-width: 2.5;
  }

  .fig-btn.locked {
    opacity: 0.35;
    cursor: not-allowed;
  }
  .fig-btn.locked::after {
    content: '🔒';
    position: absolute;
    right: -4px;
    top: -6px;
    font-size: 12px;
  }

  .setup-btns { margin-top: 24px; }
  #you-note { margin-top: 6px; font-size: 15px; color: #ffd54f; height: 20px; }
  #setup-err {
    font-size: 14px;
    color: #ff8a80;
    height: 20px;
    margin-top: 10px;
  }

  /* ===== Экран кодов ===== */
  #codes-input {
    width: 280px;
    max-width: 86vw;
    padding: 12px 14px;
    font-size: 18px;
    font-family: Arial, sans-serif;
    background: #0f1830;
    color: #fff;
    border: 2px solid #24356b;
    border-radius: 10px;
    outline: none;
    box-sizing: border-box;
    text-align: center;
  }
  #codes-input:focus { border-color: #e94560; }
  #codes-msg {
    font-size: 15px;
    color: #ff8a80;
    height: 20px;
    margin-top: 10px;
  }
  #codes-msg.good { color: #81c784; }

  /* ===== Экран настроек ===== */
  .set-row {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 12px;
    margin: 14px 0;
    font-size: 17px;
  }
  .set-row input[type="checkbox"] {
    width: 22px;
    height: 22px;
    accent-color: #e94560;
    cursor: pointer;
  }
  .set-desc { font-size: 14px; color: #7f8ab0; max-width: 380px; margin: 4px auto 0; }
  .settings-divider {
    width: 320px;
    max-width: 80vw;
    height: 1px;
    background: #24356b;
    margin: 22px auto;
  }

  /* Ползунки громкости */
  .vol-row {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    margin: 6px 0 14px;
    font-size: 15px;
    color: #aab6d4;
  }
  .vol-row input[type="range"] {
    width: 180px;
    max-width: 50vw;
    accent-color: #e94560;
    cursor: pointer;
  }
  .vol-row .vol-val {
    width: 44px;
    text-align: right;
    color: #ffd54f;
    font-weight: bold;
  }

  /* ===== Магазин ===== */
  #shop-balance {
    font-size: 20px;
    color: #ffd54f;
    margin-bottom: 18px;
  }
  .shop-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 14px;
    width: 340px;
    max-width: 88vw;
    margin: 0 auto 14px;
    padding: 14px 16px;
    background: #16213e;
    border: 1px solid #24356b;
    border-radius: 12px;
    box-sizing: border-box;
  }
  .shop-item .si-left {
    display: flex;
    align-items: center;
    gap: 14px;
  }
  .shop-item .si-fig {
    width: 44px;
    height: 44px;
    background: #0f1830;
    border-radius: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .shop-item .si-fig svg { width: 24px; height: 24px; }
  .shop-item .si-name {
    font-size: 17px;
  }
  .shop-item .si-price {
    font-size: 14px;
    color: #ffd54f;
    margin-top: 3px;
  }
  .shop-item .si-desc {
    font-size: 12px;
    color: #7f8ab0;
    margin-top: 2px;
  }
  .shop-buy {
    padding: 9px 18px;
    font-size: 15px;
    font-family: Arial, sans-serif;
    border: none;
    border-radius: 8px;
    background: #e94560;
    color: #fff;
    cursor: pointer;
    white-space: nowrap;
    transition: background 0.15s;
  }
  .shop-buy:hover { background: #ff6b81; }
  .shop-buy.owned {
    background: #2e7d5a;
    cursor: default;
  }
  .shop-buy.nocash {
    background: #4a4e69;
    cursor: not-allowed;
  }

  /* ===== Игровой экран ===== */
  #game {
    display: none;
    width: 100%;
    min-height: 100vh;
    flex-direction: column;
    align-items: center;
    box-sizing: border-box;
  }
  #game h1 { font-size: 24px; margin: 10px 0 8px; }
  #status {
    font-size: 18px;
    margin-bottom: 8px;
    height: 24px;
    display: flex;
    align-items: center;
    gap: 6px;
  }
  #status svg { width: 18px; height: 18px; }
  #status .sym-x { color: #e94560; font-weight: bold; }
  #status .sym-o { color: #4fc3f7; font-weight: bold; }
  #status .sym-t svg polygon { fill: none; stroke: #2e7d32; stroke-width: 3; }
  #status .sym-s svg rect { fill: none; stroke: #9c27b0; stroke-width: 3; }

  #combos {
    display: flex;
    justify-content: center;
    gap: 16px;
    margin-bottom: 8px;
    flex-wrap: wrap;
    padding: 0 10px;
  }
  .combo { display: flex; align-items: center; gap: 8px; font-size: 14px; color: #aab6d4; }
  .combo-grids { display: flex; gap: 10px; align-items: center; }
  .combo-grid { display: grid; gap: 2px; }
  .combo-cell { width: 14px; height: 14px; border-radius: 3px; background: #0f1830; }
  .combo-cell.on {
    background: transparent; display: flex; align-items: center;
    justify-content: center; font-size: 11px; font-weight: bold;
  }
  .combo-cell.on svg { width: 12px; height: 12px; }
  .combo-cell.on.x { color: #e94560; }
  .combo-cell.on.o { color: #4fc3f7; }
  .combo-cell.on.t svg polygon { fill: none; stroke: #2e7d32; stroke-width: 3; }
  .combo-cell.on.s svg rect { fill: none; stroke: #9c27b0; stroke-width: 3; }

  #board-wrap {
    flex: 1;
    overflow: auto;
    padding: 0 15px;
    width: 100%;
    display: flex;
    justify-content: center;
    -webkit-overflow-scrolling: touch;
  }

  #board,
  #editor-board {
    display: grid;
    grid-template-columns: repeat(20, var(--cell));
    grid-auto-rows: var(--cell);
    grid-gap: 2px;
    margin: 0 auto;
  }

  .cell {
    width: var(--cell);
    height: var(--cell);
    background: #16213e;
    border-radius: 4px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    user-select: none;
    -webkit-user-select: none;
    transition: background 0.1s;
    flex-shrink: 0;
  }
  .cell:hover { background: #24356b; }

  svg {
    display: block;
    width: 80%;
    height: 80%;
  }

  .cell.x { color: #e94560; font-size: calc(var(--cell) * 0.65); font-weight: bold; }
  .cell.o { color: #4fc3f7; font-size: calc(var(--cell) * 0.65); font-weight: bold; }

  .cell.s svg rect {
    fill: none;
    stroke: #9c27b0;
    stroke-width: 3;
  }
  .cell.t svg polygon {
    fill: none;
    stroke: #2e7d32;
    stroke-width: 3;
  }

  .cell.win { background: #2e7d32 !important; }

  .cell.wall {
    background: #4a4e69;
    cursor: not-allowed;
  }
  .cell.wall:hover { background: #4a4e69; }

  /* ===== События ===== */
  .cell.meteor-warning {
    background: #5a1f2b !important;
    animation: meteorPulse 0.6s ease-in-out infinite;
  }
  @keyframes meteorPulse {
    0%, 100% { box-shadow: inset 0 0 0 2px #ff5252; filter: brightness(1); }
    50%      { box-shadow: inset 0 0 0 2px #ff5252; filter: brightness(1.6); }
  }
  .cell.crater {
    background: #3a2f28 !important;
    animation: craterFade 1.6s ease-out forwards;
  }
  @keyframes craterFade {
    from { filter: brightness(2.2); }
    to   { filter: brightness(1); }
  }
  .cell.edge-warning {
    animation: edgeFlash 0.5s ease-in-out infinite;
  }
  @keyframes edgeFlash {
    0%, 100% { background: #16213e; }
    50%      { background: #7a2b2b; }
  }

  .cell.smoke-pre {
    animation: smokePulse 0.5s ease-in-out infinite;
  }
  @keyframes smokePulse {
    0%, 100% { background: #16213e; }
    50%      { background: #2e7d5a; }
  }
  .cell.smoke {
    background: #14352a !important;
  }
  .cell.smoke:hover { background: #1d4436; }
  .cell.weak {
    outline: 2px dashed #66bb6a;
    outline-offset: -2px;
    filter: brightness(0.75) saturate(0.6);
  }

  .cell.fog-pre {
    animation: fogPulse 0.6s ease-in-out infinite;
  }
  @keyframes fogPulse {
    0%, 100% { background: #16213e; }
    50%      { background: #5a637a; }
  }
  .cell.fog {
    background: #3a4356 !important;
    color: transparent !important;
  }
  .cell.fog svg { visibility: hidden; }
  .cell.fog.weak {
    outline: none;
    filter: none;
  }

  #event-line {
    font-size: 16px;
    color: #ff8a80;
    height: 22px;
    margin-bottom: 2px;
    padding: 0 10px;
    text-align: center;
  }
  #event-line.green { color: #81c784; }
  #event-line.gray  { color: #b0b8cc; }

  /* ===== Способности ===== */
  #ability-line {
    font-size: 15px;
    color: #ffd54f;
    height: 20px;
    margin-bottom: 2px;
    padding: 0 10px;
    text-align: center;
  }
  #board.ability-aim .cell { cursor: crosshair; }
  .cell.ability-preview {
    box-shadow: inset 0 0 0 3px #ff5252;
    filter: brightness(1.5);
  }

  /* Головокружение: поле медленно крутится */
  #board.spinning {
    animation: slowSpin 8s linear infinite;
  }
  @keyframes slowSpin {
    from { transform: rotate(0deg); }
    to   { transform: rotate(360deg); }
  }

  /* Нюх на победу: подсветка клеток-угроз */
  .cell.danger-cell {
    box-shadow: inset 0 0 0 3px #ffb300;
    animation: dangerPulse 0.8s ease-in-out infinite;
  }
  @keyframes dangerPulse {
    0%, 100% { filter: brightness(1); }
    50%      { filter: brightness(1.8); }
  }

  /* Панель способностей слева снизу */
  #ability-panel {
    position: fixed;
    left: 10px;
    bottom: 70px;
    z-index: 5;
    display: flex;
    flex-direction: column;
    gap: 8px;
    max-width: 230px;
  }
  #ability-panel.horizontal {
    flex-direction: row;
    flex-wrap: wrap;
    max-width: 60vw;
  }
  .ability-card {
    background: #0f1830;
    border: 2px solid #24356b;
    border-radius: 10px;
    padding: 7px 10px;
    font-size: 13px;
    line-height: 1.35;
    box-shadow: 0 4px 14px rgba(0, 0, 0, 0.45);
    cursor: pointer;
  }
  .ability-card:active { filter: brightness(1.4); }
  .ability-card.ready { border-color: #66bb6a; }
  .ability-card.current { box-shadow: 0 0 0 2px #ffd54f, 0 4px 14px rgba(0, 0, 0, 0.45); }
  .ability-card .ab-title { font-weight: bold; color: #ffd54f; }
  .ability-card .ab-title svg,
  .ability-card .ab-title span {
    display: inline-block;
    vertical-align: middle;
  }
  .ability-card .ab-title svg { width: 14px; height: 14px; }
  .ability-card .ab-key { color: #aab6d4; }
  .ability-card .ab-key b { color: #4fc3f7; }
  .ability-card .ab-state { margin-top: 2px; }

  #bottom-bar {
    position: sticky;
    bottom: 0;
    width: 100%;
    padding: 12px 0;
    display: flex;
    justify-content: center;
    gap: 14px;
    background: #1a1a2e;
    box-shadow: 0 -4px 12px rgba(0, 0, 0, 0.4);
    box-sizing: border-box;
  }

  .game-btn {
    padding: 10px 28px;
    font-size: 16px;
    font-family: Arial, sans-serif;
    border: none;
    border-radius: 8px;
    background: #e94560;
    color: #fff;
    cursor: pointer;
    transition: background 0.15s;
  }
  .game-btn:hover { background: #ff6b81; }
  .game-btn.secondary { background: #16213e; }
  .game-btn.secondary:hover { background: #24356b; }

  /* ===== Редактор карты ===== */
  #editor {
    display: none;
    width: 100%;
    min-height: 100vh;
    flex-direction: column;
    align-items: center;
    box-sizing: border-box;
  }
  #editor h1 { font-size: 24px; margin: 10px 0 8px; }
  #editor-hint { font-size: 15px; color: #aab6d4; margin-bottom: 8px; padding: 0 10px; text-align: center; }

  #palette {
    display: flex;
    gap: 10px;
    margin-bottom: 10px;
    flex-wrap: wrap;
    justify-content: center;
  }
  .pal-btn {
    width: 46px;
    height: 46px;
    padding: 0;
    border: 2px solid #16213e;
    border-radius: 8px;
    background: #16213e;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 20px;
    font-weight: bold;
    transition: border-color 0.15s, background 0.15s;
  }
  .pal-btn:hover { background: #24356b; }
  .pal-btn.active { border-color: #ffd54f; background: #24356b; }
  .pal-btn.eraser { font-size: 24px; color: #aab6d4; }
  .pal-btn.wall { background: #4a4e69; color: #fff; font-size: 22px; }

  /* ===== Локальная сеть ===== */
  #lan textarea {
    width: 320px;
    max-width: 90vw;
    height: 90px;
    background: #0f1830;
    color: #dfe6ff;
    border: 1px solid #24356b;
    border-radius: 8px;
    font-size: 11px;
    font-family: monospace;
    padding: 6px;
    box-sizing: border-box;
    resize: vertical;
    display: block;
    margin: 0 auto 8px;
  }
  #lan .lan-panel { margin-bottom: 16px; }
  #lan-status { font-size: 15px; color: #ffd54f; margin: 10px 0; min-height: 20px; }
  #lan-status-guest { font-size: 15px; color: #ffd54f; margin: 10px 0; min-height: 20px; }

  /* Кнопки выбора числа игроков — чуть приподняты */
  #lan-start .count-btn {
    margin-bottom: 18px;
    transform: translateY(-4px);
  }

  /* Слот приглашения для одного гостя */
  .lan-slot {
    border: 1px solid #24356b;
    border-radius: 10px;
    padding: 10px 14px;
    margin: 12px auto;
    max-width: 380px;
  }
  .lan-slot.ready { border-color: #2e7d5a; }
  .lan-slot .slot-title {
    font-size: 15px;
    color: #ffd54f;
    margin-bottom: 6px;
  }
  .lan-slot .slot-title .ok {
    color: #81c784;
    font-weight: bold;
  }

  /* ===== Мобильная версия ===== */
  @media (max-width: 700px) {
    #ability-panel {
      left: 6px;
      bottom: 64px;
      max-width: 148px;
      gap: 6px;
    }
    #ability-panel.horizontal { max-width: 94vw; }
    .ability-card { padding: 6px 8px; font-size: 11px; }
    #status { font-size: 15px; height: 20px; }
    #event-line, #ability-line { font-size: 14px; }
    .menu-btn { width: 250px; padding: 12px 0; }
    .menu-btn.mini { width: 150px; padding: 9px 0; }
    .count-btn { margin: 0 4px; }
    #game h1 { font-size: 18px; margin: 6px 0 4px; }
    #combos { gap: 10px; margin-bottom: 6px; }
    .game-btn { padding: 12px 22px; }
    .lan-slot { max-width: 94vw; }
    #lan textarea { width: 94vw; }
    .setup-label { font-size: 16px; }
    .set-row { font-size: 15px; }
    .set-desc { font-size: 13px; padding: 0 8px; }
  }
</style>
</head>
<body>

  <!-- Эффекты на фоне главного меню -->
  <div id="menu-anim">
    <span class="fl fl-x">X</span>
    <span class="fl fl-o">O</span>
    <span class="fl fl-t"><svg viewBox="0 0 24 24"><polygon points="12,2.5 22,21.5 2,21.5"/></svg></span>
    <span class="fl fl-s"><svg viewBox="0 0 24 24"><rect x="2.5" y="2.5" width="19" height="19"/></svg></span>
    <span class="fl fl-d"><svg viewBox="0 0 24 24" class="diamond"><polygon points="12,2 22,12 12,22 2,12"/></svg></span>
    <span class="fl fl-p"><svg viewBox="0 0 24 24" class="pent"><polygon points="12,2 21.5,8.9 17.9,20.1 6.1,20.1 2.5,8.9"/></svg></span>
    <span class="fl fl-x2">X</span>
    <span class="fl fl-o2">O</span>
    <span class="fl fl-t2"><svg viewBox="0 0 24 24"><polygon points="12,2.5 22,21.5 2,21.5"/></svg></span>
    <span class="fl fl-s2"><svg viewBox="0 0 24 24"><rect x="2.5" y="2.5" width="19" height="19"/></svg></span>
    <span class="fl fl-s-big"><svg viewBox="0 0 24 24" style="width:100%;height:100%"><rect x="2.5" y="2.5" width="19" height="19"/></svg></span>
    <span class="dot d1"></span>
    <span class="dot d2"></span>
    <span class="dot d3"></span>
    <span class="dot d4"></span>
    <span class="dot d5"></span>
    <span class="dot d6"></span>
    <span class="dot d7"></span>
  </div>

  <!-- Аккаунт: нужно имя, чтобы играть -->
  <div id="account">
    <h2>Ваше имя игрока</h2>
    <div class="acc-device">Аккаунт привязан к этому устройству. Имя закрепляется за вами: соперник по сети не сможет взять его себе.</div>
    <input type="text" id="acc-name" maxlength="16" placeholder="Придумайте имя">
    <div id="acc-err"></div>
    <button class="game-btn" onclick="saveAccount()">Сохранить и играть</button>
    <div id="acc-hello"></div>
    <div id="acc-id"></div>
  </div>

  <!-- Главное меню -->
  <div id="menu">
    <h1>Комбинация фигур</h1>
    <div id="acc-info"></div>
    <div id="wallet-info"></div>
    <button class="menu-btn primary" onclick="openSetup()">Играть против друга</button>
    <button class="menu-btn primary" onclick="openCompSetup()">Играть против компьютера</button>
    <button class="menu-btn primary" onclick="openEditor()">Свободная игра</button>
    <button class="menu-btn primary" onclick="openLan()">Играть по локальной сети</button>
    <button class="menu-btn shop" onclick="openShop()">🛒 Магазин</button>
    <button class="menu-btn" onclick="openSettings()">Настройки</button>
    <button class="menu-btn mini" onclick="openCodes()">Коды</button>
    <div id="menu-msg"></div>
  </div>

  <!-- Экран кодов -->
  <div id="codes" class="setup-screen">
    <h2>🔑 Коды</h2>
    <div class="setup-label">Если у тебя есть секретное слово — введи его здесь.</div>
    <input type="text" id="codes-input" maxlength="32" placeholder="Секретное слово">
    <div id="codes-msg"></div>
    <div class="setup-btns">
      <button class="game-btn" onclick="checkCode()">Применить</button>
      <button class="game-btn secondary" onclick="backToMenu()">Назад</button>
    </div>
  </div>

  <!-- Настройка игры с другом -->
  <div id="setup" class="setup-screen">
    <h2>Игра с другом</h2>

    <div class="setup-label">Сколько игроков будет играть?</div>
    <div>
      <button class="count-btn" data-count="2" onclick="setCount(2)">2</button>
      <button class="count-btn" data-count="3" onclick="setCount(3)">3</button>
      <button class="count-btn" data-count="4" onclick="setCount(4)">4</button>
    </div>

    <div class="setup-label">Имена и фигуры игроков</div>
    <div id="player-list"></div>
    <div id="setup-err"></div>

    <div class="setup-btns">
      <button class="game-btn" onclick="startFriendGame()">Начать игру</button>
      <button class="game-btn secondary" onclick="backToMenu()">Назад</button>
    </div>
  </div>

  <!-- Настройка игры с компьютером -->
  <div id="setup-comp" class="setup-screen">
    <h2>Игра против компьютера</h2>

    <div class="setup-label">Сколько ботов будет играть?</div>
    <div>
      <button class="count-btn" data-count="1" onclick="setBots(1)">1</button>
      <button class="count-btn" data-count="2" onclick="setBots(2)">2</button>
      <button class="count-btn" data-count="3" onclick="setBots(3)">3</button>
    </div>

    <div class="setup-label">Уровень сложности</div>
    <div>
      <button class="count-btn" data-diff="easy" onclick="setDifficulty('easy')">Лёгкий</button>
      <button class="count-btn" data-diff="medium" onclick="setDifficulty('medium')">Средний</button>
      <button class="count-btn" data-diff="hard" onclick="setDifficulty('hard')">Сложный</button>
    </div>

    <div class="setup-label">Выберите фигуры</div>
    <div id="comp-player-list"></div>
    <div id="you-note"></div>

    <div class="setup-btns">
      <button class="game-btn" onclick="startComputerGame()">Начать игру</button>
      <button class="game-btn secondary" onclick="backToMenu()">Назад</button>
    </div>
  </div>

  <!-- Магазин -->
  <div id="shop" class="setup-screen">
    <h2>🛒 Магазин фигур</h2>
    <div id="shop-balance"></div>
    <div id="shop-items"></div>
    <div class="setup-label" style="max-width:380px; font-size:14px">
      Фигурки зарабатываются только против компьютера и по локальной сети.
      Против ботов: лёгкий — 0,1; средний — 5; сложный — 10 за победу.
      Два соперника дают ×1,5, три — ×2,0. Поражение — половина суммы.
      Игра с другом на одном устройстве фигурок не приносит.
      Цены: треугольник и квадрат — по 25, пятиугольник — 100, ромб — 500.
    </div>
    <div class="setup-btns">
      <button class="game-btn secondary" onclick="backToMenu()">Назад</button>
    </div>
  </div>

  <!-- Настройки игры -->
  <div id="settings" class="setup-screen">
    <h2>Настройки</h2>

    <div class="setup-label">Звук</div>

    <div class="set-row">
      <input type="checkbox" id="set-sfx" checked onchange="onSoundChange()">
      <label for="set-sfx">🔊 Звуки</label>
    </div>
    <div class="set-desc">Шаги фигур, события, победа и поражение.</div>
    <div class="vol-row">
      <span>Громкость:</span>
      <input type="range" id="vol-sfx" min="0" max="100" step="5" value="70" oninput="onSfxVol()">
      <span class="vol-val" id="vol-sfx-val">70%</span>
    </div>

    <div class="set-row">
      <input type="checkbox" id="set-music" checked onchange="onMusicChange()">
      <label for="set-music">🎵 Музыка</label>
    </div>
    <div class="set-desc">Спокойная фоновая мелодия в меню и во время игры.</div>
    <div class="vol-row">
      <span>Громкость:</span>
      <input type="range" id="vol-music" min="0" max="100" step="5" value="40" oninput="onMusicVol()">
      <span class="vol-val" id="vol-music-val">40%</span>
    </div>

    <div class="settings-divider"></div>

    <div class="setup-label">Способности фигур</div>

    <div class="set-row">
      <input type="checkbox" id="set-abilities" checked onchange="onSettingChange()">
      <label for="set-abilities">⚡ Способности в игре</label>
    </div>
    <div class="set-desc">Крестовый удар (E), локальный туман (R), головокружение (T), нюх на победу (S), удар пера (M) и зона комфорта (Z). Выключи, если хочешь чистую партию без способностей.</div>

    <div class="settings-divider"></div>

    <div class="setup-label">Случайные события во время игры</div>

    <div class="set-row">
      <input type="checkbox" id="set-meteor" checked onchange="onSettingChange()">
      <label for="set-meteor">☄️ Метеорит</label>
    </div>
    <div class="set-desc">В случайный ход метеорит предупреждает о зоне 3×3, а затем уничтожает все фигуры в ней.</div>

    <div class="set-row">
      <input type="checkbox" id="set-smoke" checked onchange="onSettingChange()">
      <label for="set-smoke">💨 Дым слабости</label>
    </div>
    <div class="set-desc">Один раз за партию область 6×6 накрывает зелёный дым: фигуры в нём ослабевают, враг может уничтожить одну (на её месте останется стена), а комбинация целиком внутри дыма победы не приносит.</div>

    <div class="set-row">
      <input type="checkbox" id="set-fog" checked onchange="onSettingChange()">
      <label for="set-fog">☁️ Туман</label>
    </div>
    <div class="set-desc">Один раз за партию область 8×8 накрывает туман: фигуры в нём скрыты, рассчитывай на память. Через 10 ходов туман рассеивается.</div>

    <div class="set-row">
      <input type="checkbox" id="set-shrink" checked onchange="onSettingChange()">
      <label for="set-shrink">📉 Сужение поля</label>
    </div>
    <div class="set-desc">В конце игры окраина поля обваливается: фигуры на краю исчезают, край становится стеной.</div>

    <div class="setup-btns">
      <button class="game-btn secondary" onclick="backToMenu()">Готово</button>
    </div>
  </div>

  <!-- Локальная сеть -->
  <div id="lan" class="setup-screen">
    <h2>Играть по локальной сети</h2>
    <div id="editor-hint">Все игроки должны быть в одной Wi-Fi-сети и открыть этот же файл. Играть можно вдвоём, втроём и вчетвером. Имена игроков должны различаться.</div>

    <div id="lan-start" class="lan-panel">
      <div class="setup-label">Сколько игроков будет играть?</div>
      <div>
        <button class="count-btn" data-lancount="2" onclick="setLanCount(2)">2</button>
        <button class="count-btn" data-lancount="3" onclick="setLanCount(3)">3</button>
        <button class="count-btn" data-lancount="4" onclick="setLanCount(4)">4</button>
      </div>
      <button class="menu-btn primary" onclick="lanCreate()">Создать игру</button>
      <button class="menu-btn primary" onclick="lanJoinShow()">Присоединиться</button>
    </div>

    <!-- Панель владельца игры -->
    <div id="lan-host" class="lan-panel" style="display:none">
      <div class="setup-label">Правила и события в игре (настраивает владелец)</div>

      <div class="set-row">
        <input type="checkbox" id="lan-set-abilities" onchange="onLanEventChange()">
        <label for="lan-set-abilities">⚡ Способности в игре</label>
      </div>

      <div class="set-row">
        <input type="checkbox" id="lan-set-meteor" onchange="onLanEventChange()">
        <label for="lan-set-meteor">☄️ Метеорит</label>
      </div>
      <div class="set-row">
        <input type="checkbox" id="lan-set-smoke" onchange="onLanEventChange()">
        <label for="lan-set-smoke">💨 Дым слабости</label>
      </div>
      <div class="set-row">
        <input type="checkbox" id="lan-set-fog" onchange="onLanEventChange()">
        <label for="lan-set-fog">☁️ Туман</label>
      </div>
      <div class="set-row">
        <input type="checkbox" id="lan-set-shrink" onchange="onLanEventChange()">
        <label for="lan-set-shrink">📉 Сужение поля</label>
      </div>

      <div class="settings-divider"></div>

      <div class="setup-label">Фигуры игроков (выбирает владелец)</div>
      <div id="lan-figs"></div>

      <div class="settings-divider"></div>

      <div id="lan-slots"></div>

      <div id="lan-status"></div>
      <button class="game-btn" id="lan-force-start" style="display:none" onclick="lanForceStart()">
        Начать с теми, кто подключился
      </button>
    </div>

    <!-- Панель гостя -->
    <div id="lan-guest" class="lan-panel" style="display:none">
      <div class="setup-label">1. Вставь сюда код пригласившего:</div>
      <textarea id="guest-offer"></textarea>
      <button class="game-btn" onclick="lanMakeAnswer()">Создать ответ</button>
      <div class="setup-label">2. Отправь этот код пригласившему:</div>
      <textarea id="guest-answer" readonly></textarea>
      <button class="game-btn secondary" onclick="copyField('guest-answer')">Копировать код</button>
    </div>

    <div id="lan-status-guest"></div>
    <button class="game-btn secondary" onclick="backToMenu()">Назад</button>
  </div>

  <!-- Игровой экран -->
  <div id="game">
    <h1>Комбинация фигур: собери свою комбинацию</h1>
    <div id="event-line"></div>
    <div id="status"></div>
    <div id="ability-line"></div>
    <div id="combos"></div>
    <div id="board-wrap">
      <div id="board"></div>
    </div>
    <div id="ability-panel"></div>
    <div id="bottom-bar">
      <button class="game-btn" onclick="restart()">Играть заново</button>
      <button class="game-btn secondary" onclick="backToMenu()">В меню</button>
    </div>
  </div>

  <!-- Редактор карты -->
  <div id="editor">
    <h1>Редактор карты</h1>
    <div id="editor-hint">Кисть ставит стены, ластик стирает. Нарисуй карту и нажми «Играть на этой карте».</div>
    <div id="palette">
      <button class="pal-btn wall active" data-tool="W" onclick="setTool('W')">🧱</button>
      <button class="pal-btn eraser" data-tool="E" onclick="setTool('E')">⌫</button>
    </div>
    <div id="board-wrap">
      <div id="editor-board"></div>
    </div>
    <div id="bottom-bar">
      <button class="game-btn" onclick="playOnMap()">Играть на этой карте</button>
      <button class="game-btn secondary" onclick="clearEditor()">Очистить</button>
      <button class="game-btn secondary" onclick="backToMenu()">В меню</button>
    </div>
  </div>

<script>
const ALL_FIGURES = ['X', 'O', 'T', 'S', 'P', 'D'];
const FIG_NAME = {
  X: 'крестик', O: 'нолик', T: 'треугольник',
  S: 'квадрат', P: 'пятиугольник', D: 'ромб'
};

const SVG_SHAPES = {
  T: '<svg viewBox="0 0 24 24"><polygon points="12,2.5 22,21.5 2,21.5"/></svg>',
  S: '<svg viewBox="0 0 24 24"><rect x="2.5" y="2.5" width="19" height="19"/></svg>',
  P: '<svg viewBox="0 0 24 24" class="pent"><polygon points="12,2 21.5,8.9 17.9,20.1 6.1,20.1 2.5,8.9"/></svg>',
  D: '<svg viewBox="0 0 24 24" class="diamond"><polygon points="12,2 22,12 12,22 2,12"/></svg>'
};

function figHTML(fig) {
  if (SVG_SHAPES[fig]) return SVG_SHAPES[fig];
  return '<span class="sym-' + fig.toLowerCase() + '">' + fig + '</span>';
}

const SIZE = 20;
const BOT_DELAY = 600;

// Тач-устройство: способности вызываются тапом по карточке, а не клавишей
const IS_TOUCH = ('ontouchstart' in window) || navigator.maxTouchPoints > 0;

// ===== Размер клетки: считаем в JS, чтобы не зависеть от min/max/calc в CSS =====
function applyCellSize() {
  const px = Math.max(18, Math.min(34, Math.floor((window.innerWidth - 68) / 20)));
  document.documentElement.style.setProperty('--cell', px + 'px');
}
applyCellSize();
window.addEventListener('resize', applyCellSize);

// ===== Победные комбинации =====
// У фигуры может быть несколько вариантов: PATTERNS[fig] — массив паттернов
const PATTERNS = {
  X: [
    [[0,0],[0,2],[2,0],[2,2]]
  ],
  O: [
    [[0,1],[1,0],[1,2],[2,1]]
  ],
  T: [
    [[0,1],[1,0],[1,1],[1,2]]
  ],
  S: [
    [[0,0],[0,1],[1,0],[1,1]]
  ],
  // Ромб: 1) 4 вершины + центр; 2) лёгкий вариант — 4 вершины без центра
  D: [
    [[0,1],[1,0],[1,1],[1,2],[2,1]],
    [[0,1],[1,0],[1,2],[2,1]]
  ],
  // Пятиугольник: вертикальная палка, обрывающаяся вверху и разделяющаяся на 2 части
  P: [
    [[0,0],[0,2],[1,1],[2,1],[3,1]]
  ]
};

// ===== Настройки (события и способности). По сети их задаёт владелец игры =====
const settings = {
  abilities: true,
  meteorite: true,
  smoke: true,
  fog: true,
  shrink: true
};

// ===== Параметры событий =====
const METEOR_CHANCE = 0.07;
const METEOR_WARN_MS = 2500;
const SMOKE_CHANCE = 0.10;
const SMOKE_SIZE = 6;
const SMOKE_WARN_MS = 2000;
const FOG_CHANCE = 0.08;
const FOG_SIZE = 8;
const FOG_DURATION = 10;
const FOG_WARN_MS = 2000;
const SHRINK_START_RATIO = 0.55;
const SHRINK_CHANCE = 0.15;
const SHRINK_WARN_MS = 2000;

// ===== Способности фигур =====
// Ромб: 0 = перезарядки нет вообще
const ABILITY_COOLDOWN = { X: 30, O: 35, T: 30, S: 15, P: 30, D: 0 };
const SPIN_MOVES = 5; // головокружение длится 5 ходов

// Удар пера: злость 3–5 — откид на 1 клетку, 5–10 — на 3, 10–15 — на 5
const RAGE_MAX = 15;
const RAGE_PER_BLOCK = 2; // ромб получает 2 очка злости за каждое перекрытие

// ===== Магазин и валюта =====
const FIG_PRICES = { T: 25, S: 25, P: 100, D: 500 };

const REWARD_EASY = 0.1;
const REWARD_MEDIUM = 5;
const REWARD_HARD = 10;
const REWARD_MULT = [1, 1.5, 2];
const REWARD_PART_RATE = 0.5;
const MIN_MOVES_FOR_REWARD = 4;

let wallet = 0;
try {
  wallet = Math.round((parseFloat(localStorage.getItem('ttt_wallet')) || 0) * 10) / 10;
} catch (e) {}

function fmtCoins(n) {
  return Number.isInteger(n) ? String(n) : n.toFixed(1);
}

let shopOwned = { X: true, O: true, T: false, S: false, P: false, D: false };
try {
  const rawShop = localStorage.getItem('ttt_shop');
  if (rawShop) {
    const p = JSON.parse(rawShop);
    if (p) {
      if (typeof p.T === 'boolean') shopOwned.T = p.T;
      if (typeof p.S === 'boolean') shopOwned.S = p.S;
      if (typeof p.P === 'boolean') shopOwned.P = p.P;
      if (typeof p.D === 'boolean') shopOwned.D = p.D;
    }
  }
} catch (e) {}

function saveShop() {
  localStorage.setItem('ttt_shop', JSON.stringify(shopOwned));
}

function saveWallet() {
  localStorage.setItem('ttt_wallet', String(wallet));
}

function ownedFigures() {
  return ALL_FIGURES.filter(f => shopOwned[f]);
}

// ===== Секретные коды =====
const SECRET_CODES = {
  'Forgotisame!': { coins: 500 }
};
let usedCodes = [];
try {
  const raw = localStorage.getItem('ttt_used_codes');
  if (raw) usedCodes = JSON.parse(raw) || [];
} catch (e) {}

function saveUsedCodes() {
  localStorage.setItem('ttt_used_codes', JSON.stringify(usedCodes));
}

// ===== Звук =====
const audioCfg = (() => {
  let cfg = { sound: true, music: true, sfxVol: 70, musicVol: 40 };
  try {
    const raw = localStorage.getItem('ttt_audio');
    if (raw) {
      const p = JSON.parse(raw);
      if (p) {
        if (typeof p.sound === 'boolean') cfg.sound = p.sound;
        if (typeof p.music === 'boolean') cfg.music = p.music;
        if (typeof p.sfxVol === 'number') cfg.sfxVol = p.sfxVol;
        if (typeof p.musicVol === 'number') cfg.musicVol = p.musicVol;
      }
    }
  } catch (e) {}
  return cfg;
})();

function saveAudioCfg() {
  localStorage.setItem('ttt_audio', JSON.stringify(audioCfg));
}

let actx = null;
let masterGain = null;
let musicGain = null;
let musicTimer = null;
let musicBarIndex = 0;

function ensureAudio() {
  if (actx) return true;
  const AC = window.AudioContext || window.webkitAudioContext;
  if (!AC) return false;
  actx = new AC();
  masterGain = actx.createGain();
  masterGain.gain.value = audioCfg.sound ? audioCfg.sfxVol / 100 : 0;
  masterGain.connect(actx.destination);
  musicGain = actx.createGain();
  musicGain.gain.value = audioCfg.music ? audioCfg.musicVol / 100 * 0.4 : 0;
  musicGain.connect(actx.destination);
  return true;
}

function playTone(freq, dur, type = 'sine', vol = 0.2, when = 0, dest = null, endFreq = null) {
  if (!actx) return;
  const t = actx.currentTime + when;
  const o = actx.createOscillator();
  const g = actx.createGain();
  o.type = type;
  o.frequency.setValueAtTime(freq, t);
  if (endFreq) o.frequency.exponentialRampToValueAtTime(endFreq, t + dur);
  g.gain.setValueAtTime(0.0001, t);
  g.gain.exponentialRampToValueAtTime(vol, t + 0.015);
  g.gain.exponentialRampToValueAtTime(0.0001, t + dur);
  o.connect(g);
  g.connect(dest || masterGain);
  o.start(t);
  o.stop(t + dur + 0.05);
}

function playNoise(dur, vol, when = 0, cutoff = 800) {
  if (!actx) return;
  const t = actx.currentTime + when;
  const len = Math.max(1, Math.floor(actx.sampleRate * dur));
  const buf = actx.createBuffer(1, len, actx.sampleRate);
  const d = buf.getChannelData(0);
  for (let i = 0; i < len; i++) d[i] = (Math.random() * 2 - 1) * (1 - i / len);
  const src = actx.createBufferSource();
  src.buffer = buf;
  const f = actx.createBiquadFilter();
  f.type = 'lowpass';
  f.frequency.value = cutoff;
  const g = actx.createGain();
  g.gain.setValueAtTime(vol, t);
  g.gain.exponentialRampToValueAtTime(0.0001, t + dur);
  src.connect(f);
  f.connect(g);
  g.connect(masterGain);
  src.start(t);
}

const FIG_FREQ = { X: 520, O: 440, T: 660, S: 580, P: 740, D: 300 };

function sfxClick() {
  if (!audioCfg.sound || !ensureAudio()) return;
  playTone(620, 0.06, 'square', 0.07);
}
function sfxPlace(fig) {
  if (!audioCfg.sound || !ensureAudio()) return;
  const f = FIG_FREQ[fig] || 500;
  playTone(f, 0.12, 'triangle', 0.16);
  playTone(f * 1.5, 0.08, 'sine', 0.07, 0.03);
}
function sfxAttack() {
  if (!audioCfg.sound || !ensureAudio()) return;
  playTone(700, 0.3, 'sawtooth', 0.14, 0, null, 180);
  playNoise(0.18, 0.2, 0.02, 1200);
}
// Режущий звук крестового удара
function sfxSlice() {
  if (!audioCfg.sound || !ensureAudio()) return;
  playTone(2400, 0.3, 'sawtooth', 0.2, 0, null, 280);
  playNoise(0.22, 0.3, 0.02, 4500);
}
// Тяжёлый удар молота для удара пера
function sfxHammer() {
  if (!audioCfg.sound || !ensureAudio()) return;
  playTone(70, 0.45, 'sine', 0.4, 0, null, 45);
  playNoise(0.35, 0.4, 0.02, 300);
}
// Звук «падение арматуры»: металлический лязг с эхом — играет при любой способности
function sfxRebar() {
  if (!audioCfg.sound || !ensureAudio()) return;
  // металлический удар: негармоничные обертоны, как у прутьев
  playTone(1150, 0.45, 'square', 0.12, 0, null, 860);
  playTone(1730, 0.32, 'triangle', 0.1, 0.02);
  playTone(2390, 0.22, 'triangle', 0.07, 0.03);
  // глухой удар о пол
  playTone(160, 0.3, 'sawtooth', 0.16, 0.06, null, 90);
  playNoise(0.28, 0.22, 0.05, 2600);
  // отзвук-эхо
  playTone(1150, 0.3, 'triangle', 0.05, 0.28, null, 900);
  playNoise(0.2, 0.09, 0.3, 1600);
}
// Спокойный выдох «зоны комфорта»
function sfxComfort() {
  if (!audioCfg.sound || !ensureAudio()) return;
  playTone(392, 0.7, 'sine', 0.12, 0, null, 523);
  playTone(659, 0.5, 'sine', 0.07, 0.15);
  playNoise(0.5, 0.05, 0.1, 900);
}
function sfxWin() {
  if (!audioCfg.sound || !ensureAudio()) return;
  [523, 659, 784, 1047].forEach((f, i) => playTone(f, 0.3, 'triangle', 0.18, i * 0.13));
  playTone(1047, 0.8, 'sine', 0.13, 0.55);
}
function sfxDraw() {
  if (!audioCfg.sound || !ensureAudio()) return;
  playTone(330, 0.25, 'triangle', 0.14);
  playTone(262, 0.4, 'triangle', 0.14, 0.25);
}
function sfxMeteorWarn() {
  if (!audioCfg.sound || !ensureAudio()) return;
  for (let i = 0; i < 4; i++) playTone(880, 0.14, 'square', 0.1, i * 0.45);
}
function sfxMeteorHit() {
  if (!audioCfg.sound || !ensureAudio()) return;
  playNoise(0.6, 0.45, 0, 700);
  playTone(90, 0.5, 'sine', 0.35);
}
function sfxSmoke() {
  if (!audioCfg.sound || !ensureAudio()) return;
  playTone(300, 1.2, 'sine', 0.1, 0, null, 150);
  playNoise(1.0, 0.08, 0.1, 500);
}
function sfxFog() {
  if (!audioCfg.sound || !ensureAudio()) return;
  playTone(220, 1.6, 'sine', 0.1);
  playTone(277, 1.6, 'sine', 0.06, 0.2);
}
function sfxFogClear() {
  if (!audioCfg.sound || !ensureAudio()) return;
  playTone(880, 0.3, 'sine', 0.12);
  playTone(1175, 0.5, 'sine', 0.1, 0.2);
}
function sfxShrinkWarn() {
  if (!audioCfg.sound || !ensureAudio()) return;
  playNoise(1.6, 0.22, 0, 200);
  playTone(60, 1.4, 'sine', 0.3);
}
function sfxConnect() {
  if (!audioCfg.sound || !ensureAudio()) return;
  playTone(660, 0.12, 'triangle', 0.14);
  playTone(880, 0.2, 'triangle', 0.14, 0.12);
}
function sfxBuy() {
  if (!audioCfg.sound || !ensureAudio()) return;
  playTone(784, 0.12, 'triangle', 0.14);
  playTone(988, 0.12, 'triangle', 0.14, 0.1);
  playTone(1319, 0.35, 'triangle', 0.14, 0.2);
}
function sfxCoin() {
  if (!audioCfg.sound || !ensureAudio()) return;
  playTone(1047, 0.08, 'square', 0.08);
  playTone(1319, 0.2, 'square', 0.08, 0.08);
}

// ===== Музыка: зацикленная мелодия (Am F C G) =====
const MUSIC_BPM = 90;
const STEP = 60 / MUSIC_BPM / 2;
const CHORDS = [45, 41, 48, 43];
const PENTA = [69, 72, 74, 76, 79, 81];

function nf(m) { return 440 * Math.pow(2, (m - 69) / 12); }

function musicBar() {
  if (!actx || !audioCfg.music) return;
  const chord = CHORDS[musicBarIndex % CHORDS.length];
  playTone(nf(chord), STEP * 8 * 0.95, 'sine', 0.14, 0, musicGain);
  playTone(nf(chord + 12), STEP * 8 * 0.95, 'sine', 0.05, 0, musicGain);
  for (let i = 0; i < 8; i++) {
    if (i === 3 && musicBarIndex % 2 === 0) continue;
    const n = PENTA[(musicBarIndex * 2 + i * 3) % PENTA.length];
    playTone(nf(n), STEP * 0.9, 'triangle', 0.09, i * STEP, musicGain);
  }
  musicBarIndex++;
}

function musicStart() {
  if (!ensureAudio()) return;
  if (musicTimer) return;
  musicBarIndex = 0;
  musicTimer = setInterval(musicBar, 8 * STEP * 1000);
  musicBar();
}

function musicStop() {
  if (musicTimer) {
    clearInterval(musicTimer);
    musicTimer = null;
  }
}

function applyVolumes() {
  if (!actx) return;
  masterGain.gain.value = audioCfg.sound ? audioCfg.sfxVol / 100 : 0;
  musicGain.gain.value = audioCfg.music ? audioCfg.musicVol / 100 * 0.4 : 0;
}

document.addEventListener('click', e => {
  if (!ensureAudio()) return;
  if (actx.state === 'suspended') actx.resume();
  if (audioCfg.music) musicStart();
  const btn = e.target.closest('button');
  if (btn && btn.type !== 'checkbox' && audioCfg.sound) sfxClick();
});

// ===== Аккаунт по устройству =====
let deviceId = localStorage.getItem('ttt_device_id');
if (!deviceId) {
  deviceId = 'dev-' + Math.random().toString(36).slice(2, 10) +
    Date.now().toString(36);
  localStorage.setItem('ttt_device_id', deviceId);
}

function normName(n) {
  return (n || '').trim().toLowerCase();
}

let account = null;
try {
  const raw = localStorage.getItem('ttt_account');
  if (raw) {
    const parsed = JSON.parse(raw);
    if (parsed && parsed.deviceId === deviceId && parsed.name) {
      account = parsed;
    }
  }
} catch (e) {}

function saveAccount() {
  const input = document.getElementById('acc-name');
  const err = document.getElementById('acc-err');
  const name = input.value.trim();
  if (name.length < 2) {
    err.textContent = 'Имя должно быть от 2 символов.';
    return;
  }
  account = { name: name, deviceId: deviceId };
  localStorage.setItem('ttt_account', JSON.stringify(account));
  document.getElementById('acc-hello').textContent = 'Готово, ' + name + '! Открываем меню...';
  afterSession(900, () => {
    backToMenu();
  });
}

function renameAccount(newName) {
  account = { name: newName, deviceId: deviceId };
  localStorage.setItem('ttt_account', JSON.stringify(account));
  renderAccInfo();
}

function requireAccount(next) {
  if (!account) {
    showOnly(accountEl);
    document.getElementById('acc-name').focus();
    return false;
  }
  return true;
}

// ===== Состояние =====
let mode = 'friend';
let playerCount = 2;
let chosenFigures = ['X', 'O'];
let playerNames = ['Игрок 1', 'Игрок 2'];

let botCount = 1;
let difficulty = 'medium';
let compPlayers = [
  { role: 'you', fig: 'X' },
  { role: 'bot', fig: 'O' }
];

let SYMBOLS = ['X', 'O'];
let isBot = [false, true];
let board = [];
let turn = 0;
let gameOver = false;
let gameSession = 0;
let movesPlayed = 0;
let shrinkUsed = false;
let smokeUsed = false;
let fogUsed = false;
let rewardGiven = false;

let mapWalls = null;
let playOnCustomMap = false;

let editorTool = 'W';
let editorPainting = false;

let smokeActive = false;
let smokeSet = new Set();
let weakSet = new Set();

let fogActive = false;
let fogSet = new Set();
let fogEndMove = 0;

// ===== Способности: состояние =====
let abilityReady = Object.assign({}, ABILITY_COOLDOWN);
let abilityTargeting = null;
let abilityFogActive = false;
let abilityFogSet = new Set();
let abilityFogEndMove = 0;
let spinMovesLeft = 0;

// Злость ромба: копится за перекрытие победных клеток врага
let rageCount = 0;

// ===== Сетевая игра =====
let lanCount = 2;
let lanSlots = [];
let lanNames = ['Игрок 1', 'Игрок 2'];
let lanFigs = [];
// Имена, уже занятые игроками в этой сессии: хост запоминает их,
// даже если игрок вышел. Освобождаются только при закрытии вкладки.
let lanReservedNames = new Set();

let pc = null;
let channel = null;
let isHost = false;
let myIndex = 0;
let lanConnected = false;

const boardEl = document.getElementById('board');
const statusEl = document.getElementById('status');
const eventLineEl = document.getElementById('event-line');
const abilityLineEl = document.getElementById('ability-line');
const menuEl = document.getElementById('menu');
const accountEl = document.getElementById('account');
const setupEl = document.getElementById('setup');
const setupCompEl = document.getElementById('setup-comp');
const settingsEl = document.getElementById('settings');
const shopEl = document.getElementById('shop');
const codesEl = document.getElementById('codes');
const gameEl = document.getElementById('game');
const editorEl = document.getElementById('editor');
const editorBoardEl = document.getElementById('editor-board');
const lanEl = document.getElementById('lan');
const lanStatus = document.getElementById('lan-status');
const lanStatusGuest = document.getElementById('lan-status-guest');
const menuAnim = document.getElementById('menu-anim');
const menuMsg = document.getElementById('menu-msg');
const playerList = document.getElementById('player-list');
const compPlayerList = document.getElementById('comp-player-list');
const youNote = document.getElementById('you-note');
const accInfo = document.getElementById('acc-info');
const walletInfo = document.getElementById('wallet-info');

function afterSession(ms, fn) {
  const s = gameSession;
  setTimeout(() => {
    if (s === gameSession) fn();
  }, ms);
}

// ===== Переключение экранов =====
function showOnly(el) {
  menuEl.style.display = 'none';
  accountEl.style.display = 'none';
  setupEl.style.display = 'none';
  setupCompEl.style.display = 'none';
  settingsEl.style.display = 'none';
  shopEl.style.display = 'none';
  codesEl.style.display = 'none';
  gameEl.style.display = 'none';
  editorEl.style.display = 'none';
  lanEl.style.display = 'none';
  el.style.display = 'block';
  menuAnim.style.display = (el === menuEl) ? 'block' : 'none';
}

function renderAccInfo() {
  if (account) {
    accInfo.innerHTML = 'Играешь как: <b>' + escapeHTML(account.name) +
      '</b> <button onclick="editAccount()">сменить имя</button>';
  } else {
    accInfo.innerHTML = 'Имя не задано — игра требует аккаунт.';
  }
  renderWallet();
}

function renderWallet() {
  const owned = ownedFigures();
  if (owned.length < ALL_FIGURES.length) {
    walletInfo.innerHTML =
      '💰 Фигурки: <b>' + fmtCoins(wallet) + '</b>' +
      '<div class="buy-hint">Купи новые фигуры в магазине — откроется игра втроём и вчетвером!</div>';
  } else {
    walletInfo.innerHTML = '💰 Фигурки: <b>' + fmtCoins(wallet) + '</b>';
  }
}

function editAccount() {
  showOnly(accountEl);
  document.getElementById('acc-hello').textContent = '';
  document.getElementById('acc-err').textContent = '';
  document.getElementById('acc-name').value = account ? account.name : '';
  document.getElementById('acc-name').focus();
}

function escapeHTML(s) {
  return s.replace(/[&<>"']/g, c => ({
    '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
  }[c]));
}

// ===== Экран кодов =====
function openCodes() {
  if (!requireAccount(() => openCodes())) return;
  showOnly(codesEl);
  const input = document.getElementById('codes-input');
  const msg = document.getElementById('codes-msg');
  input.value = '';
  msg.textContent = '';
  msg.className = '';
  input.focus();
}

function checkCode() {
  const input = document.getElementById('codes-input');
  const msg = document.getElementById('codes-msg');
  const code = input.value.trim();

  if (!code) {
    msg.textContent = 'Введи секретное слово.';
    msg.className = '';
    return;
  }

  const found = Object.keys(SECRET_CODES).find(k =>
    k.toLowerCase() === code.toLowerCase());

  if (!found) {
    msg.textContent = 'Такого кода нет.';
    msg.className = '';
    return;
  }

  if (usedCodes.includes(found)) {
    msg.textContent = 'Этот код уже использован на этом устройстве.';
    msg.className = '';
    return;
  }

  const reward = SECRET_CODES[found];
  wallet = Math.round((wallet + reward.coins) * 10) / 10;
  saveWallet();
  usedCodes.push(found);
  saveUsedCodes();
  sfxCoin();

  msg.textContent = 'Код принят! +' + reward.coins + ' фигурок. Всего: ' + fmtCoins(wallet);
  msg.className = 'good';
  renderWallet();
  input.value = '';
}

// Enter в поле кода применяет его
document.getElementById('codes-input').addEventListener('keydown', e => {
  if (e.key === 'Enter') {
    e.preventDefault();
    checkCode();
  }
});

function openSetup() {
  if (!requireAccount(() => openSetup())) return;
  mode = 'friend';
  playOnCustomMap = false;
  showOnly(setupEl);
  document.getElementById('setup-err').textContent = '';
  playerNames[0] = account.name;
  for (let i = 1; i < playerNames.length; i++) {
    if (!playerNames[i] || playerNames[i].startsWith('Игрок ')) {
      playerNames[i] = 'Игрок ' + (i + 1);
    }
  }
  if (playerCount > ownedFigures().length) playerCount = ownedFigures().length;
  chosenFigures.length = Math.min(chosenFigures.length, playerCount);
  renderSetup();
}

function openCompSetup() {
  if (!requireAccount(() => openCompSetup())) return;
  mode = 'computer';
  playOnCustomMap = false;
  showOnly(setupCompEl);
  const maxPlayers = ownedFigures().length;
  if (1 + botCount > maxPlayers) botCount = maxPlayers - 1;
  compPlayers.length = Math.min(compPlayers.length, 1 + botCount);
  renderCompSetup();
}

// ===== Магазин =====
function openShop() {
  if (!requireAccount(() => openShop())) return;
  showOnly(shopEl);
  renderShop();
}

function renderShop() {
  document.getElementById('shop-balance').textContent =
    '💰 Твои фигурки: ' + fmtCoins(wallet);

  const items = document.getElementById('shop-items');
  items.innerHTML = '';

  for (const fig of ['T', 'S', 'P', 'D']) {
    const price = FIG_PRICES[fig];
    const box = document.createElement('div');
    box.className = 'shop-item';

    const left = document.createElement('div');
    left.className = 'si-left';
    const figBox = document.createElement('div');
    figBox.className = 'si-fig';
    figBox.innerHTML = SVG_SHAPES[fig];
    const info = document.createElement('div');
    info.innerHTML = '<div class="si-name">' + FIG_NAME[fig] + '</div>' +
      '<div class="si-price">💰 ' + price + ' фигурок</div>' +
      '<div class="si-desc">' +
        (fig === 'D'
          ? 'Способность «Удар пера»: молот без перезарядки'
          : fig === 'P'
            ? 'Способность «Зона комфорта»'
            : 'Новая фигура для игры') +
      '</div>';
    left.appendChild(figBox);
    left.appendChild(info);
    box.appendChild(left);

    const btn = document.createElement('button');
    btn.className = 'shop-buy';
    if (shopOwned[fig]) {
      btn.classList.add('owned');
      btn.textContent = 'Куплено ✓';
    } else if (wallet < price) {
      btn.classList.add('nocash');
      btn.textContent = 'Мало фигурок';
    } else {
      btn.textContent = 'Купить';
      btn.addEventListener('click', () => buyFigure(fig));
    }
    box.appendChild(btn);
    items.appendChild(box);
  }
}

function buyFigure(fig) {
  if (shopOwned[fig]) return;
  const price = FIG_PRICES[fig];
  if (wallet < price) return;
  wallet -= price;
  shopOwned[fig] = true;
  saveWallet();
  saveShop();
  sfxBuy();
  renderShop();
  renderWallet();
  while (chosenFigures.length < playerCount &&
         chosenFigures.length < ownedFigures().length) {
    const free = ownedFigures().find(f => !chosenFigures.includes(f));
    if (!free) break;
    chosenFigures.push(free);
  }
}

function openSettings() {
  showOnly(settingsEl);
  document.getElementById('set-sfx').checked = audioCfg.sound;
  document.getElementById('set-music').checked = audioCfg.music;
  document.getElementById('vol-sfx').value = audioCfg.sfxVol;
  document.getElementById('vol-sfx-val').textContent = audioCfg.sfxVol + '%';
  document.getElementById('vol-music').value = audioCfg.musicVol;
  document.getElementById('vol-music-val').textContent = audioCfg.musicVol + '%';
  document.getElementById('set-abilities').checked = settings.abilities;
  document.getElementById('set-meteor').checked = settings.meteorite;
  document.getElementById('set-smoke').checked = settings.smoke;
  document.getElementById('set-fog').checked = settings.fog;
  document.getElementById('set-shrink').checked = settings.shrink;
}

function onSoundChange() {
  audioCfg.sound = document.getElementById('set-sfx').checked;
  saveAudioCfg();
  applyVolumes();
}

function onMusicChange() {
  audioCfg.music = document.getElementById('set-music').checked;
  saveAudioCfg();
  if (audioCfg.music) {
    ensureAudio();
    if (actx.state === 'suspended') actx.resume();
    applyVolumes();
    musicStart();
  } else {
    musicStop();
  }
}

function onSfxVol() {
  audioCfg.sfxVol = +document.getElementById('vol-sfx').value;
  document.getElementById('vol-sfx-val').textContent = audioCfg.sfxVol + '%';
  saveAudioCfg();
  applyVolumes();
  if (audioCfg.sound) sfxPlace('O');
}

function onMusicVol() {
  audioCfg.musicVol = +document.getElementById('vol-music').value;
  document.getElementById('vol-music-val').textContent = audioCfg.musicVol + '%';
  saveAudioCfg();
  applyVolumes();
}

function onSettingChange() {
  settings.abilities = document.getElementById('set-abilities').checked;
  settings.meteorite = document.getElementById('set-meteor').checked;
  settings.smoke = document.getElementById('set-smoke').checked;
  settings.fog = document.getElementById('set-fog').checked;
  settings.shrink = document.getElementById('set-shrink').checked;
}

function openEditor() {
  showOnly(editorEl);
  editorEl.style.display = 'flex';
  initEditorBoard();
}

function openLan() {
  if (!requireAccount(() => openLan())) return;
  showOnly(lanEl);
  document.getElementById('lan-start').style.display = 'block';
  document.getElementById('lan-host').style.display = 'none';
  document.getElementById('lan-guest').style.display = 'none';
  lanStatus.textContent = '';
  lanStatusGuest.textContent = '';
  closeLan();
}

function backToMenu() {
  gameSession++;
  editorPainting = false;
  closeLan();
  renderAccInfo();
  showOnly(menuEl);
  menuMsg.textContent = '';
}

// ===== Локальная сеть: владелец игры =====
function setLanCount(n) {
  lanCount = n;
  document.querySelectorAll('#lan-start .count-btn').forEach(b =>
    b.classList.toggle('active', +b.dataset.lancount === lanCount));
}

function showCodeFor(aPc, textareaId) {
  const ta = document.getElementById(textareaId);
  const fill = () => {
    if (ta.value) return;
    try { ta.value = btoa(JSON.stringify(aPc.localDescription)); } catch (e) {}
  };
  aPc.onicegatheringstatechange = () => {
    if (aPc.iceGatheringState === 'complete') fill();
  };
  setTimeout(fill, 1500);
}

// Выбор фигур в локальной сети: владелец назначает фигуру каждому игроку
function renderLanFigs() {
  const wrap = document.getElementById('lan-figs');
  wrap.innerHTML = '';
  lanFigs.length = lanCount;
  for (let i = 0; i < lanCount; i++) {
    if (!lanFigs[i]) {
      const free = ownedFigures().find(f => !lanFigs.slice(0, i).includes(f));
      lanFigs[i] = free || 'X';
    }
    const label = i === 0 ? 'Ты (владелец)' : 'Игрок ' + (i + 1);
    wrap.appendChild(makeFigRow(label, lanFigs[i], fig => pickLanFig(i, fig)));
  }
}

function pickLanFig(idx, fig) {
  if (!shopOwned[fig]) return;
  if (lanFigs[idx] === fig) return;
  const other = lanFigs.indexOf(fig);
  if (other !== -1) lanFigs[other] = lanFigs[idx];
  lanFigs[idx] = fig;
  renderLanFigs();
}

// Слот = место одного гостя. У каждого свой код приглашения и свой ответ.
function makeLanSlot(slotIdx) {
  const div = document.createElement('div');
  div.className = 'lan-slot';
  div.id = 'lan-slot-' + slotIdx;
  div.innerHTML =
    '<div class="slot-title">Игрок ' + (slotIdx + 1) +
    ' <span class="ok" id="lan-slot-ok-' + slotIdx + '" style="display:none">✓ подключён</span></div>' +
    '<div class="setup-label" style="font-size:14px">Отправь игроку ' + (slotIdx + 1) + ' этот код:</div>' +
    '<textarea id="lan-code-' + slotIdx + '" readonly></textarea>' +
    '<button class="game-btn secondary" onclick="copyField(\'lan-code-' + slotIdx + '\')">Копировать код</button>' +
    '<div class="setup-label" style="font-size:14px">Вставь сюда ответ игрока ' + (slotIdx + 1) + ':</div>' +
    '<textarea id="lan-answer-' + slotIdx + '"></textarea>' +
    '<button class="game-btn" onclick="lanAcceptSlot(' + slotIdx + ')">Подключить игрока ' + (slotIdx + 1) + '</button>';

  const aPc = new RTCPeerConnection();
  const ch = aPc.createDataChannel('game' + slotIdx);
  ch.onopen = () => {
    lanSlots[slotIdx - 1].ready = true;
    sfxConnect();
    updateLanStatus();
  };
  ch.onmessage = e => handleLanMsg(slotIdx, e);
  ch.onclose = () => {
    lanSlots[slotIdx - 1].ready = false;
    if (gameEl.style.display !== 'none' && gameEl.style.display) {
      gameOver = true;
      const gone = lanSlots[slotIdx - 1] && lanSlots[slotIdx - 1].name
        ? lanSlots[slotIdx - 1].name
        : 'Игрок ' + (slotIdx + 1);
      statusEl.textContent = gone + ' отключился 😔';
    }
    updateLanStatus();
  };

  aPc.createOffer()
    .then(o => aPc.setLocalDescription(o))
    .then(() => showCodeFor(aPc, 'lan-code-' + slotIdx));

  lanSlots.push({ pc: aPc, channel: ch, ready: false, name: null });
  return div;
}

function lanCreate() {
  const maxPlayers = ownedFigures().length;
  if (lanCount > maxPlayers) {
    lanStatus.textContent = 'Для игры с ' + lanCount + ' игроками нужно ' + lanCount +
      ' фигур, а у тебя куплено только ' + maxPlayers + '. Загляни в магазин!';
    return;
  }

  closeLan();
  isHost = true;
  myIndex = 0;
  lanSlots = [];
  lanFigs = ownedFigures().slice(0, lanCount).concat();

  document.getElementById('lan-start').style.display = 'none';
  document.getElementById('lan-guest').style.display = 'none';
  document.getElementById('lan-host').style.display = 'block';
  document.getElementById('lan-force-start').style.display = 'none';

  document.getElementById('lan-set-abilities').checked = settings.abilities;
  document.getElementById('lan-set-meteor').checked = settings.meteorite;
  document.getElementById('lan-set-smoke').checked = settings.smoke;
  document.getElementById('lan-set-fog').checked = settings.fog;
  document.getElementById('lan-set-shrink').checked = settings.shrink;

  renderLanFigs();

  const slotsEl = document.getElementById('lan-slots');
  slotsEl.innerHTML = '';
  for (let i = 1; i < lanCount; i++) {
    slotsEl.appendChild(makeLanSlot(i));
  }
  updateLanStatus();
}

function onLanEventChange() {
  settings.abilities = document.getElementById('lan-set-abilities').checked;
  settings.meteorite = document.getElementById('lan-set-meteor').checked;
  settings.smoke = document.getElementById('lan-set-smoke').checked;
  settings.fog = document.getElementById('lan-set-fog').checked;
  settings.shrink = document.getElementById('lan-set-shrink').checked;
}

function lanAcceptSlot(slotIdx) {
  const ta = document.getElementById('lan-answer-' + slotIdx);
  try {
    const desc = JSON.parse(atob(ta.value.trim()));
    lanSlots[slotIdx - 1].pc.setRemoteDescription(desc);
    lanStatus.textContent = 'Подключаем игрока ' + (slotIdx + 1) + '...';
  } catch (e) {
    lanStatus.textContent = 'Код не читается — проверь, что вставлен целиком.';
  }
}

function updateLanStatus() {
  if (!isHost) return;
  const total = lanSlots.length;
  const ready = lanSlots.filter(s => s.ready && s.name).length;
  lanStatus.textContent = total === 0
    ? 'Игра на одного? Тогда используй другой режим 🙂'
    : 'Подключено: ' + ready + ' из ' + total + '. Ожидаем игроков...';
  document.getElementById('lan-force-start').style.display =
    ready >= 1 && ready < total ? 'block' : 'none';
}

function buildLanNames() {
  lanNames = [account.name];
  for (const s of lanSlots) lanNames.push(s.name || 'Игрок');
}

function lanStartGameAll() {
  buildLanNames();
  SYMBOLS = lanFigs.slice(0, lanNames.length);
  isBot = SYMBOLS.map(() => false);
  playOnCustomMap = false;

  lanSlots.forEach((s, i) => {
    if (s.channel && s.channel.readyState === 'open') {
      s.channel.send(JSON.stringify({
        type: 'init',
        symbols: SYMBOLS,
        names: lanNames,
        events: settings,
        you: i + 1
      }));
    }
  });

  mode = 'lan';
  launch();
}

function tryStartLanAll() {
  if (!isHost) return;
  if (lanSlots.every(s => s.ready && s.name)) {
    lanStartGameAll();
  }
}

function lanForceStart() {
  if (!isHost) return;
  const readySlots = lanSlots.filter(s => s.ready && s.name);
  lanSlots.forEach(s => {
    if (!(s.ready && s.name)) {
      try { s.channel.close(); } catch (e) {}
      try { s.pc.close(); } catch (e) {}
    }
  });
  lanSlots = readySlots;
  lanStartGameAll();
}

function closeLan() {
  for (const s of lanSlots) {
    try { s.channel.close(); } catch (e) {}
    try { s.pc.close(); } catch (e) {}
  }
  lanSlots = [];
  if (channel) { try { channel.close(); } catch (e) {} }
  if (pc) { try { pc.close(); } catch (e) {} }
  pc = null;
  channel = null;
  lanConnected = false;
  isHost = false;
}

function sendAll(obj) {
  const text = JSON.stringify(obj);
  for (const s of lanSlots) {
    if (s.channel && s.channel.readyState === 'open') {
      s.channel.send(text);
    }
  }
}

function sendAllExcept(slotIdx, obj) {
  const text = JSON.stringify(obj);
  for (let i = 0; i < lanSlots.length; i++) {
    if (i === slotIdx - 1) continue;
    const s = lanSlots[i];
    if (s.channel && s.channel.readyState === 'open') s.channel.send(text);
  }
}

function send(obj) {
  if (channel && channel.readyState === 'open') {
    channel.send(JSON.stringify(obj));
  }
}

// ===== Локальная сеть: гость =====
function lanJoinShow() {
  closeLan();
  isHost = false;
  myIndex = 1;
  document.getElementById('lan-start').style.display = 'none';
  document.getElementById('lan-host').style.display = 'none';
  document.getElementById('lan-guest').style.display = 'block';
  lanStatusGuest.textContent = '';
}

function lanMakeAnswer() {
  const ta = document.getElementById('guest-offer');
  try {
    const desc = JSON.parse(atob(ta.value.trim()));
    pc = new RTCPeerConnection();
    channel = null;
    pc.ondatachannel = e => {
      channel = e.channel;
      channel.onopen = () => {
        lanConnected = true;
        sfxConnect();
        send({ type: 'hello', name: account.name });
        lanStatusGuest.textContent = 'Подключено! Представляемся...';
      };
      channel.onmessage = ev => handleLanMsg(null, ev);
      channel.onclose = () => {
        lanConnected = false;
        if (gameEl.style.display !== 'none' && gameEl.style.display) {
          gameOver = true;
          statusEl.textContent = 'Связь потеряна 😔';
        }
      };
    };
    pc.setRemoteDescription(desc)
      .then(() => pc.createAnswer())
      .then(a => pc.setLocalDescription(a))
      .then(() => {
        lanStatusGuest.textContent = 'Готовим ответный код...';
        showCodeFor(pc, 'guest-answer');
      });
  } catch (e) {
    lanStatusGuest.textContent = 'Код не читается — проверь, что вставлен целиком.';
  }
}

function copyField(id) {
  const el = document.getElementById(id);
  el.select();
  try { document.execCommand('copy'); } catch (e) {}
}
// ===== Общие обработчики сообщений =====
function handleLanMsg(slotIdx, e) {
  let data;
  try { data = JSON.parse(e.data); } catch (err) { return; }

  if (isHost) {
    handleHostMsg(slotIdx, data);
  } else {
    handleGuestMsg(data);
  }
}

function handleHostMsg(slotIdx, data) {
  const slot = lanSlots[slotIdx - 1];
  if (!slot) return;

  if (data.type === 'hello') {
    const name = (data.name || '').trim() || 'Игрок';
    const nameKey = normName(name);

    // Имя занято, если его взял кто-то из текущей игры
    // или если оно уже засветилось у нас в этой сессии
    const taken = lanNames.some(n => normName(n) === nameKey) ||
      lanSlots.some((s, i) =>
        i !== slotIdx - 1 && s.name && normName(s.name) === nameKey) ||
      lanReservedNames.has(nameKey);

    if (taken) {
      slot.channel.send(JSON.stringify({ type: 'nametaken', takenBy: account.name }));
      return;
    }

    slot.name = name;
    lanReservedNames.add(nameKey);
    sfxConnect();
    updateLanStatus();
    tryStartLanAll();
    return;
  }

  if (data.type === 'move') {
    if (data.by === turn) {
      doMove(data.r, data.c);
      sendAllExcept(slotIdx, data);
    }
  } else if (data.type === 'attack') {
    if (data.by === turn) {
      doAttack(data.r, data.c);
      sendAllExcept(slotIdx, data);
    }
  } else if (data.type === 'ability') {
    if (data.by !== turn) return;
    if (data.kind === 'spin') {
      // головокружение адресное: уходит только жертве
      routeSpin(data);
    } else if (data.kind === 'hammer') {
      // удар пера: злость у всех сбрасывается после удара
      applyHammer(data.r, data.c, data.power);
      rageCount = 0;
      sendAllExcept(slotIdx, data);
    } else {
      applyLanAbility(data);
      sendAllExcept(slotIdx, data);
    }
  } else if (data.type === 'restart') {
    restart(true);
    sendAllExcept(slotIdx, data);
  }
}

function handleGuestMsg(data) {
  if (data.type === 'nametaken') {
    const oldName = account.name;
    let newName = '';
    let ok = false;
    while (!ok) {
      newName = prompt('Имя «' + oldName + '» уже занято в этой игре. Введите другое имя:');
      if (newName === null) {
        lanStatusGuest.textContent = 'Имя не сменено. Нажмите «В меню» и попробуйте снова.';
        return;
      }
      newName = (newName || '').trim();
      if (newName.length < 2) { alert('Имя должно быть от 2 символов.'); continue; }
      if (normName(newName) === normName(oldName)) {
        alert('Это имя занято. Придумайте другое.');
        continue;
      }
      ok = true;
    }
    renameAccount(newName);
    lanStatusGuest.textContent = 'Имя сменено. Представляемся снова...';
    send({ type: 'hello', name: account.name });
    return;
  }

  if (data.type === 'init') {
    SYMBOLS = data.symbols;
    lanNames = data.names;
    myIndex = data.you;
    if (data.events) Object.assign(settings, data.events);
    startLanGame();
  } else if (data.type === 'move') {
    if (data.by === turn) doMove(data.r, data.c);
  } else if (data.type === 'attack') {
    if (data.by === turn) doAttack(data.r, data.c);
  } else if (data.type === 'ability') {
    if (data.kind === 'spin') {
      if (data.target === myIndex) startSpin(SPIN_MOVES);
    } else if (data.kind === 'hammer') {
      applyHammer(data.r, data.c, data.power);
      rageCount = 0;
    } else if (data.by === turn) {
      applyLanAbility(data);
    }
  } else if (data.type === 'restart') {
    restart(true);
  } else if (data.type === 'event') {
    if (data.kind === 'meteor') showMeteorWarning(data.r, data.c);
    else if (data.kind === 'smoke') showSmokeWarning(data.r, data.c);
    else if (data.kind === 'fog') showFogWarning(data.r, data.c);
    else if (data.kind === 'shrink') showShrinkWarning();
  }
}

function startLanGame() {
  mode = 'lan';
  isBot = SYMBOLS.map(() => false);
  playOnCustomMap = false;
  launch();
}

// ===== Редактор карты =====
for (let r = 0; r < SIZE; r++) {
  for (let c = 0; c < SIZE; c++) {
    const cell = document.createElement('div');
    cell.className = 'cell';
    cell.dataset.r = r;
    cell.dataset.c = c;
    cell.addEventListener('mousedown', editorPaintStart);
    cell.addEventListener('mouseover', editorPaintMove);
    cell.addEventListener('touchstart', editorTouchStart, { passive: false });
    cell.addEventListener('touchmove', editorTouchMove, { passive: false });
    editorBoardEl.appendChild(cell);
  }
}
document.addEventListener('mouseup', () => { editorPainting = false; });
document.addEventListener('touchend', () => { editorPainting = false; });

function setTool(tool) {
  editorTool = tool;
  document.querySelectorAll('#palette .pal-btn').forEach(b =>
    b.classList.toggle('active', b.dataset.tool === tool));
}

function initEditorBoard() {
  if (!mapWalls) mapWalls = Array.from({ length: SIZE }, () => Array(SIZE).fill(false));
  for (let r = 0; r < SIZE; r++) {
    for (let c = 0; c < SIZE; c++) {
      const cell = editorBoardEl.children[r * SIZE + c];
      cell.className = 'cell';
      cell.innerHTML = '';
      if (mapWalls[r][c]) cell.classList.add('wall');
    }
  }
}

function editorPut(cell) {
  const r = +cell.dataset.r;
  const c = +cell.dataset.c;

  if (editorTool === 'E') {
    mapWalls[r][c] = false;
    cell.classList.remove('wall');
  } else {
    mapWalls[r][c] = true;
    cell.classList.add('wall');
  }
}

function editorPaintStart(e) {
  editorPainting = true;
  editorPut(e.target);
}

function editorPaintMove(e) {
  if (!editorPainting) return;
  editorPut(e.target);
}

// Рисование пальцем: ведём кисть по клеткам под касанием
function editorTouchStart(e) {
  e.preventDefault();
  editorPainting = true;
  if (e.target.classList.contains('cell')) editorPut(e.target);
}

function editorTouchMove(e) {
  if (!editorPainting) return;
  e.preventDefault();
  const t = document.elementFromPoint(e.touches[0].clientX, e.touches[0].clientY);
  if (t && t.classList.contains('cell')) editorPut(t);
}

function clearEditor() {
  mapWalls = Array.from({ length: SIZE }, () => Array(SIZE).fill(false));
  for (const cell of editorBoardEl.children) {
    cell.classList.remove('wall');
  }
}

function playOnMap() {
  if (!requireAccount(() => playOnMap())) return;
  playOnCustomMap = true;
  const choice = prompt('На этой карте играть: 1 — с другом, 2 — с компьютером? Введи 1 или 2');
  if (choice === '2') {
    mode = 'computer';
    showOnly(setupCompEl);
    renderCompSetup();
  } else {
    mode = 'friend';
    showOnly(setupEl);
    renderSetup();
  }
}

// ===== Настройка игры с другом =====
function setCount(n) {
  const maxPlayers = ownedFigures().length;
  if (n > maxPlayers) {
    document.getElementById('setup-err').textContent =
      'Для игры с ' + n + ' игроками нужно ' + n + ' фигур. Купи их в магазине!';
    return;
  }
  document.getElementById('setup-err').textContent = '';
  playerCount = n;
  while (chosenFigures.length < n) {
    const free = ownedFigures().find(f => !chosenFigures.includes(f));
    chosenFigures.push(free);
  }
  chosenFigures.length = n;
  while (playerNames.length < n) {
    playerNames.push('Игрок ' + (playerNames.length + 1));
  }
  playerNames.length = n;
  playerNames[0] = account.name;
  renderSetup();
}

function pickFigure(playerIdx, fig) {
  if (!shopOwned[fig]) {
    document.getElementById('setup-err').textContent =
      'Фигура «' + FIG_NAME[fig] + '» не куплена. Загляни в магазин!';
    return;
  }
  if (chosenFigures[playerIdx] === fig) return;
  const other = chosenFigures.indexOf(fig);
  if (other !== -1) chosenFigures[other] = chosenFigures[playerIdx];
  chosenFigures[playerIdx] = fig;
  renderSetup();
}

function setPlayerName(playerIdx, value) {
  playerNames[playerIdx] = value;
  document.getElementById('setup-err').textContent = '';
}

function renderSetup() {
  document.querySelectorAll('#setup .count-btn').forEach(b =>
    b.classList.toggle('active', +b.dataset.count === playerCount));

  playerList.innerHTML = '';
  for (let i = 0; i < playerCount; i++) {
    playerList.appendChild(makeFigRow(
      'Игрок ' + (i + 1), chosenFigures[i],
      fig => pickFigure(i, fig),
      playerNames[i], v => setPlayerName(i, v)
    ));
  }
}

// Строка игрока: имя (если editable) + кнопки фигур.
// Не купленные фигуры показываются заблокированными с замком.
function makeFigRow(label, activeFig, onPick, name, onName) {
  const row = document.createElement('div');
  row.className = 'player-row';
  if (onName) {
    const input = document.createElement('input');
    input.type = 'text';
    input.className = 'player-name';
    input.maxLength = 16;
    input.value = name;
    input.placeholder = label;
    input.addEventListener('input', () => onName(input.value));
    row.appendChild(input);
  } else {
    const nameEl = document.createElement('span');
    nameEl.textContent = label + ':';
    row.appendChild(nameEl);
  }
  for (const fig of ALL_FIGURES) {
    const btn = document.createElement('button');
    btn.className = 'fig-btn ' + fig.toLowerCase();
    btn.innerHTML = figHTML(fig);
    if (activeFig === fig) btn.classList.add('active');
    if (!shopOwned[fig]) {
      btn.classList.add('locked');
      btn.title = 'Фигура не куплена — купи в магазине';
      btn.addEventListener('click', () => {
        document.getElementById('setup-err').textContent =
          'Фигура «' + FIG_NAME[fig] + '» не куплена. Загляни в магазин!';
      });
    } else {
      btn.addEventListener('click', () => onPick(fig));
    }
    row.appendChild(btn);
  }
  return row;
}

// ===== Настройка игры с компьютером =====
function setBots(n) {
  const maxPlayers = ownedFigures().length;
  if (1 + n > maxPlayers) {
    youNote.textContent = 'Для ' + (1 + n) + ' участников нужно ' + (1 + n) +
      ' фигур. Купи их в магазине!';
    return;
  }
  youNote.textContent = '';
  botCount = n;
  while (compPlayers.length < 1 + botCount) {
    const free = ownedFigures().find(f => !compPlayers.some(p => p.fig === f));
    compPlayers.push({ role: 'bot', fig: free });
  }
  compPlayers.length = 1 + botCount;
  renderCompSetup();
}

function setDifficulty(d) {
  difficulty = d;
  renderCompSetup();
}

function pickCompFigure(playerIdx, fig) {
  if (!shopOwned[fig]) {
    youNote.textContent = 'Фигура «' + FIG_NAME[fig] + '» не куплена. Загляни в магазин!';
    return;
  }
  if (compPlayers[playerIdx].fig === fig) return;
  const other = compPlayers.findIndex(p => p.fig === fig);
  if (other !== -1) compPlayers[other].fig = compPlayers[playerIdx].fig;
  compPlayers[playerIdx].fig = fig;
  renderCompSetup();
}

function renderCompSetup() {
  document.querySelectorAll('#setup-comp .count-btn').forEach(b => {
    if (b.dataset.count) b.classList.toggle('active', +b.dataset.count === botCount);
    if (b.dataset.diff) b.classList.toggle('active', b.dataset.diff === difficulty);
  });

  compPlayerList.innerHTML = '';
  compPlayers.forEach((p, i) => {
    const label = p.role === 'you' ? account.name : 'Бот ' + i;
    const row = makeFigRow(label, p.fig, fig => pickCompFigure(i, fig));
    const nameSpan = row.firstChild;
    if (p.role === 'bot') nameSpan.classList.add('who-bot');
    else nameSpan.classList.add('who-you');
    compPlayerList.appendChild(row);
  });

  if (!youNote.textContent) {
    const base = difficulty === 'easy' ? REWARD_EASY
      : difficulty === 'medium' ? REWARD_MEDIUM : REWARD_HARD;
    const mult = REWARD_MULT[botCount - 1] || 1;
    const win = Math.round(base * mult * 10) / 10;
    const part = Math.round(base * mult * REWARD_PART_RATE * 10) / 10;
    youNote.textContent = 'Победа: +' + fmtCoins(win) +
      ', поражение: +' + fmtCoins(part) + ' фигурок.';
  }
}

// ===== Запуск партий =====
function startFriendGame() {
  if (playerCount > ownedFigures().length) {
    document.getElementById('setup-err').textContent =
      'Нужно ' + playerCount + ' фигур, а куплено только ' +
      ownedFigures().length + '. Загляни в магазин!';
    return;
  }
  const trimmed = playerNames.map(n => (n || '').trim());
  for (let i = 0; i < trimmed.length; i++) {
    if (!trimmed[i]) trimmed[i] = 'Игрок ' + (i + 1);
  }
  const dupIdx = trimmed.findIndex((n, i) =>
    trimmed.findIndex(m => normName(m) === normName(n)) !== i);
  if (dupIdx !== -1) {
    document.getElementById('setup-err').textContent =
      'Имя «' + trimmed[dupIdx] + '» уже занято другим игроком. Придумайте разные имена.';
    return;
  }
  mode = 'friend';
  playerNames = trimmed;
  SYMBOLS = chosenFigures.slice();
  isBot = SYMBOLS.map(() => false);
  launch();
}

function startComputerGame() {
  mode = 'computer';
  SYMBOLS = compPlayers.map(p => p.fig);
  isBot = compPlayers.map(p => p.role === 'bot');
  launch();
}

function launch() {
  showOnly(gameEl);
  gameEl.style.display = 'flex';
  restart();
  renderAbilityPanel();
}

function turnLabel() {
  if (mode === 'computer') return isBot[turn] ? 'бот' : account.name;
  if (mode === 'lan') return lanNames[turn];
  return playerNames[turn];
}

function winnerText(fig) {
  const winner = mode === 'computer'
    ? (isBot[turn] ? 'Бот' : account.name)
    : (mode === 'lan' ? lanNames[turn] : playerNames[turn]);
  return 'Победил ' + winner + ' (' + FIG_NAME[fig] + ')';
}

// ===== Награда фигурками за партию =====
function grantReward(winnerIdx) {
  if (rewardGiven) return;
  if (movesPlayed < MIN_MOVES_FOR_REWARD) return;
  rewardGiven = true;

  let earn = 0;

  if (mode === 'computer') {
    const base = difficulty === 'easy' ? REWARD_EASY
      : difficulty === 'medium' ? REWARD_MEDIUM : REWARD_HARD;
    const mult = REWARD_MULT[botCount - 1] || 1;
    const iWon = winnerIdx !== -1 && !isBot[winnerIdx];
    earn = base * mult * (iWon ? 1 : REWARD_PART_RATE);
  } else if (mode === 'lan') {
    const opponents = lanNames.length - 1;
    const mult = REWARD_MULT[opponents - 1] || 1;
    const iWon = winnerIdx !== -1 && turn === myIndex;
    earn = REWARD_MEDIUM * mult * (iWon ? 1 : REWARD_PART_RATE);
  }

  if (!earn) return;
  earn = Math.round(earn * 10) / 10;
  wallet = Math.round((wallet + earn) * 10) / 10;
  saveWallet();
  sfxCoin();

  eventLineEl.className = 'green';
  eventLineEl.textContent = '💰 +' + fmtCoins(earn) + ' фигурок! Всего: ' + fmtCoins(wallet);
  afterSession(4000, () => { eventLineEl.textContent = ''; eventLineEl.className = ''; });
}

// ===== Игровая логика =====
for (let r = 0; r < SIZE; r++) {
  for (let c = 0; c < SIZE; c++) {
    const cell = document.createElement('div');
    cell.className = 'cell';
    cell.dataset.r = r;
    cell.dataset.c = c;
    cell.addEventListener('click', makeMove);
    boardEl.appendChild(cell);
  }
}

// ===== Способности фигур =====
const ABILITY_NAME = {
  X: 'Крестовый удар',
  O: 'Локальный туман',
  T: 'Головокружение',
  S: 'Нюх на победу',
  P: 'Зона комфорта',
  D: 'Удар пера'
};
const ABILITY_KEY = { X: 'E', O: 'R', T: 'T', S: 'S', P: 'Z', D: 'M' };

// Клетки крестового удара из центра (r, c): центр + 4 диагонали
function abilityCells(r, c) {
  const cells = [[r, c]];
  [[1, 1], [1, -1], [-1, 1], [-1, -1]].forEach(([dr, dc]) => {
    if (inBoard(r + dr, c + dc)) cells.push([r + dr, c + dc]);
  });
  return cells;
}

// Зона тумана 3x3 с центром (r, c), прижатая к краям поля
function fogCellsFor(r, c) {
  const r0 = Math.max(0, Math.min(SIZE - 3, r - 1));
  const c0 = Math.max(0, Math.min(SIZE - 3, c - 1));
  const cells = [];
  for (let dr = 0; dr < 3; dr++) {
    for (let dc = 0; dc < 3; dc++) {
      cells.push([r0 + dr, c0 + dc]);
    }
  }
  return cells;
}

// 8 соседей клетки (r, c)
function aroundCells(r, c) {
  const cells = [];
  for (let dr = -1; dr <= 1; dr++) {
    for (let dc = -1; dc <= 1; dc++) {
      if (dr === 0 && dc === 0) continue;
      if (inBoard(r + dr, c + dc)) cells.push([r + dr, c + dc]);
    }
  }
  return cells;
}

// Мощность удара пера от злости: 3–5 → 1 клетка, 5–10 → 3, 10–15 → 5
function hammerPower(rage) {
  if (rage >= 10) return 5;
  if (rage >= 5) return 3;
  return 1;
}

function pluralMoves(n) {
  const m10 = n % 10, m100 = n % 100;
  if (m10 === 1 && m100 !== 11) return 'ход';
  if (m10 >= 2 && m10 <= 4 && (m100 < 12 || m100 > 14)) return 'хода';
  return 'ходов';
}

function showAbilityLine(text) {
  abilityLineEl.textContent = text;
}

// ===== Панель способностей (слева снизу) =====
function renderAbilityPanel() {
  const panel = document.getElementById('ability-panel');
  panel.style.display = settings.abilities ? 'flex' : 'none';
  panel.classList.toggle('horizontal', mode === 'lan');
  panel.innerHTML = '';
  for (const fig of SYMBOLS) {
    const card = document.createElement('div');
    card.className = 'ability-card';
    card.id = 'ab-card-' + fig;
    // Тап по карточке = вызов способности (главный способ на телефоне)
    card.addEventListener('click', () => attemptAbility(fig));
    panel.appendChild(card);
  }
  updateAbilityPanel();
}

function updateAbilityPanel() {
  const panel = document.getElementById('ability-panel');
  panel.style.display = settings.abilities ? 'flex' : 'none';
  for (const fig of SYMBOLS) {
    const card = document.getElementById('ab-card-' + fig);
    if (!card) continue;
    const isBotOwner = mode === 'computer' && isBot[SYMBOLS.indexOf(fig)];
    const isCurrent = !gameOver && SYMBOLS[turn] === fig && !isBotOwner;

    card.classList.toggle('current', isCurrent);

    let state;
    if (fig === 'D') {
      card.classList.toggle('ready', rageCount >= 3);
      state = '⚔️ Злость: ' + rageCount + '/' + RAGE_MAX +
        (rageCount >= 3
          ? ' — откид ' + hammerPower(rageCount) + '!'
          : ' (нужно 3+)');
    } else {
      const left = abilityReady[fig] - movesPlayed;
      card.classList.toggle('ready', left <= 0);
      state = left <= 0
        ? '✅ Готова!'
        : '⏳ через ' + left + ' ' + pluralMoves(left);
    }

    card.innerHTML =
      '<div class="ab-title">' + figHTML(fig) + ' ' + ABILITY_NAME[fig] +
        (isBotOwner ? ' (бот)' : '') + '</div>' +
      '<div class="ab-key">' +
        (IS_TOUCH
          ? 'Нажми карточку'
          : 'Клавиша: <b>' + ABILITY_KEY[fig] + '</b>') +
      '</div>' +
      '<div class="ab-state">' + state + '</div>';
  }
}

// Постоянная подсказка: готова ли способность у текущего игрока
function updateAbilityLine() {
  updateAbilityPanel();
  if (!settings.abilities) { abilityLineEl.textContent = ''; return; }
  if (gameOver) { abilityLineEl.textContent = ''; return; }
  if (isBot[turn]) { abilityLineEl.textContent = ''; return; }
  const fig = SYMBOLS[turn];
  const key = ABILITY_KEY[fig];

  if (fig === 'D') {
    abilityLineEl.textContent = rageCount >= 3
      ? '⚔️ Удар пера готов — злость ' + rageCount + ', откид на ' + hammerPower(rageCount) + '!'
      : '⚔️ Злость ' + rageCount + '/' + RAGE_MAX + ' — перекрывай победные клетки врага!';
    return;
  }

  const left = abilityReady[fig] - movesPlayed;
  if (left <= 0) {
    abilityLineEl.textContent = '⚡ ' + ABILITY_NAME[fig] + ' готова — нажми ' +
      (IS_TOUCH ? 'карточку слева' : key) + '!';
  } else {
    abilityLineEl.textContent = '⚡ ' + ABILITY_NAME[fig] + ' через ' +
      left + ' ' + pluralMoves(left);
  }
}

function clearAbilityPreview() {
  for (const cell of boardEl.children) cell.classList.remove('ability-preview');
}

function cancelAbilityTargeting() {
  abilityTargeting = null;
  boardEl.classList.remove('ability-aim');
  clearAbilityPreview();
  updateAbilityLine();
}

// Вызов способности (клавиша на ПК, тап по карточке на телефоне)
function attemptAbility(fig) {
  if (gameOver) return;
  if (gameEl.style.display !== 'flex') return;
  if (isBot[turn]) return;
  if (mode === 'lan' && turn !== myIndex) return;

  // Способности выключены настройкой
  if (!settings.abilities) {
    showAbilityLine('⚡ Способности выключены в настройках.');
    afterSession(2200, updateAbilityLine);
    return;
  }

  if (SYMBOLS[turn] !== fig) {
    showAbilityLine('⚡ Это способность «' + FIG_NAME[fig] +
      '» — сейчас ход другой фигуры.');
    afterSession(2200, updateAbilityLine);
    return;
  }

  if (abilityTargeting === fig) {
    cancelAbilityTargeting();
    return;
  }

  if (fig === 'D') {
    // У пера нет перезарядки, но злости должно хватать хотя бы на 1 клетку
    if (rageCount < 3) {
      showAbilityLine('⚔️ Мало злости: ' + rageCount + '/' + RAGE_MAX +
        '. Нужно минимум 3 — перекрывай победные клетки врага!');
      afterSession(2600, updateAbilityLine);
      return;
    }
    abilityTargeting = fig;
    boardEl.classList.add('ability-aim');
    showAbilityLine('⚔️ Удар пера: выбери точку удара молота (ещё раз — отмена)');
    return;
  }

  if (movesPlayed < abilityReady[fig]) {
    const left = abilityReady[fig] - movesPlayed;
    showAbilityLine('⚡ ' + ABILITY_NAME[fig] + ' будет готова через ' +
      left + ' ' + pluralMoves(left) + '...');
    afterSession(2200, updateAbilityLine);
    return;
  }

  if (fig === 'S') {
    useSAbility();
    return;
  }

  abilityTargeting = fig;
  boardEl.classList.add('ability-aim');
  showAbilityLine('⚡ ' + ABILITY_NAME[fig] + ': выбери цель (ещё раз — отмена)');
}

// ===== Удар пера: молот отбрасывает ВСЕ фигуры от выбранной точки =====
function applyHammer(r0, c0, power) {
  r0 = +r0; c0 = +c0;
  power = +power;
  abilityTargeting = null;
  boardEl.classList.remove('ability-aim');
  clearAbilityPreview();

  // Считаем все перемещения заранее, чтобы фигуры не наезжали друг на друга
  const moves = [];
  const destroyed = [];

  for (let r = 0; r < SIZE; r++) {
    for (let c = 0; c < SIZE; c++) {
      const v = board[r][c];
      if (v === '' || v === 'W') continue;
      if (r === r0 && c === c0) {
        destroyed.push([r, c, v]);
        continue;
      }
      const dr = r - r0, dc = c - c0;
      const sr = Math.sign(dr), sc = Math.sign(dc);
      let nr = r + sr * power;
      let nc = c + sc * power;
      let destroyedToo = false;
      if (!inBoard(nr, nc)) {
        nr = r; nc = c;
        destroyedToo = true;
      }
      moves.push({ r, c, v, nr, nc, destroyedToo });
    }
  }

  // Фигуры, которых отбросило на занятую клетку или стену, разбиваются
  for (const m of moves) {
    const target = board[m.nr][m.nc];
    const isOtherFigure = target !== '' && target !== 'W';
    if (m.destroyedToo || isOtherFigure) {
      destroyed.push([m.r, m.c, m.v]);
    }
  }

  const destroyedIdx = new Set(destroyed.map(d => d[0] * SIZE + d[1]));

  // Сначала освобождаем исходные клетки
  for (let r = 0; r < SIZE; r++) {
    for (let c = 0; c < SIZE; c++) {
      const idx = r * SIZE + c;
      const v = board[r][c];
      if (v === '' || v === 'W') continue;
      const cell = boardEl.children[idx];
      board[r][c] = '';
      cell.innerHTML = '';
      cell.className = 'cell';
      if (smokeActive && smokeSet.has(idx)) cell.classList.add('smoke');
      if (fogActive && fogSet.has(idx)) cell.classList.add('fog');
      weakSet.delete(idx);
      if (destroyedIdx.has(idx)) cell.classList.add('crater');
    }
  }

  // Затем ставим уцелевшие на новые места
  for (const m of moves) {
    if (destroyedIdx.has(m.r * SIZE + m.c)) continue;
    const idx = m.nr * SIZE + m.nc;
    const cell = boardEl.children[idx];
    board[m.nr][m.nc] = m.v;
    cell.classList.add(m.v.toLowerCase());
    if (SVG_SHAPES[m.v]) {
      cell.innerHTML = SVG_SHAPES[m.v];
    } else {
      cell.textContent = m.v;
    }
    if (smokeActive && smokeSet.has(idx)) {
      weakSet.add(idx);
      cell.classList.add('weak');
    }
  }

  // Звук падения арматуры + тяжёлый удар молота
  sfxRebar();
  sfxHammer();
  const pushers = destroyed.length
    ? ', разбито: ' + destroyed.length
    : '';
  eventLineEl.textContent = '⚔️ ' + turnLabel() + ' обрушил молот! Откид на ' +
    power + ' клетку' + (power === 1 ? '' : 'и') + pushers + '.';
  afterSession(3200, () => { eventLineEl.textContent = ''; });
}

// Злость ромба: перекрыл победную клетку врага — злость растёт на 2 за клетку
function addRage(r, c) {
  const me = SYMBOLS[turn];
  let gained = 0;
  for (const o of SYMBOLS) {
    if (o === me) continue;
    // 1e7 = если фигура o встанет сюда, её комбинация соберётся сразу
    if (patternScore(r, c, o) >= 1e7) gained++;
  }
  if (!gained) return;
  const before = rageCount;
  rageCount = Math.min(RAGE_MAX, rageCount + gained * RAGE_PER_BLOCK);
  sfxCoin();
  if (rageCount !== before) {
    eventLineEl.className = 'green';
    eventLineEl.textContent = '⚔️ Злость растёт: ' + rageCount + '/' + RAGE_MAX + ' (+' +
      (gained * RAGE_PER_BLOCK) + ')!';
    afterSession(2500, () => { eventLineEl.textContent = ''; eventLineEl.className = ''; });
  }
}

// ===== Зона комфорта: ставим фигуру, вокруг исчезают все 8 соседей =====
function applyComfort(r, c) {
  r = +r; c = +c;
  abilityReady.P = movesPlayed + ABILITY_COOLDOWN.P;
  abilityTargeting = null;
  boardEl.classList.remove('ability-aim');
  clearAbilityPreview();

  let removed = 0;
  for (const [rr, cc] of aroundCells(r, c)) {
    const idx = rr * SIZE + cc;
    const v = board[rr][cc];
    if (v === '' || v === 'W') continue;
    const cell = boardEl.children[idx];
    board[rr][cc] = '';
    cell.innerHTML = '';
    cell.className = 'cell';
    if (smokeActive && smokeSet.has(idx)) cell.classList.add('smoke');
    if (fogActive && fogSet.has(idx)) cell.classList.add('fog');
    weakSet.delete(idx);
    cell.classList.add('crater');
    afterSession(1600, ((el, i2) => () => {
      el.classList.remove('crater');
      if (smokeActive && smokeSet.has(i2)) el.classList.add('smoke');
      if (fogActive && fogSet.has(i2)) el.classList.add('fog');
    })(el, i2));
    removed++;
  }

  // Ставим свою фигуру в центр зоны
  const player = SYMBOLS[turn];
  const idx = r * SIZE + c;
  const cell = boardEl.children[idx];
  board[r][c] = player;
  cell.classList.add(player.toLowerCase());
  if (SVG_SHAPES[player]) cell.innerHTML = SVG_SHAPES[player];
  else cell.textContent = player;

  movesPlayed++;
  sfxRebar();
  sfxComfort();

  eventLineEl.className = 'gray';
  eventLineEl.textContent = '🛋 ' + turnLabel() + ' создал «Зону комфорта»! Вокруг исчезло фигур: ' + removed + '.';
  afterSession(3200, () => { eventLineEl.textContent = ''; eventLineEl.className = ''; });

  // Ставка фигуры может собрать комбинацию — проверяем победу
  const winLine = checkWin(r, c, player);
  if (winLine) {
    if (smokeActive && winLine.every(([rr, cc]) => smokeSet.has(rr * SIZE + cc))) {
      eventLineEl.className = 'green';
      eventLineEl.textContent = '💨 Дым слабости! Комбинация в дыму не считается победой.';
      afterSession(3000, () => { eventLineEl.textContent = ''; eventLineEl.className = ''; });
    } else {
      gameOver = true;
      showStatus(winnerText(player) + '! 🎉', player);
      winLine.forEach(([rr, cc]) =>
        boardEl.children[rr * SIZE + cc].classList.add('win'));
      sfxWin();
      grantReward(turn);
      return;
    }
  }

  endAction();
}

// Применение крестового удара: убирает ВСЕ фигуры в кресте, тратит ход
function applyAbilityBlast(r, c) {
  r = +r; c = +c;
  abilityReady.X = movesPlayed + ABILITY_COOLDOWN.X;
  abilityTargeting = null;
  boardEl.classList.remove('ability-aim');
  clearAbilityPreview();

  let removed = 0;
  for (const [rr, cc] of abilityCells(r, c)) {
    const idx = rr * SIZE + cc;
    const v = board[rr][cc];
    if (v === '' || v === 'W') continue;
    const cell = boardEl.children[idx];
    board[rr][cc] = '';
    cell.innerHTML = '';
    cell.className = 'cell';
    if (smokeActive && smokeSet.has(idx)) cell.classList.add('smoke');
    if (fogActive && fogSet.has(idx)) cell.classList.add('fog');
    weakSet.delete(idx);
    cell.classList.add('crater');
    afterSession(1600, ((el, i2) => () => {
      el.classList.remove('crater');
      if (smokeActive && smokeSet.has(i2)) el.classList.add('smoke');
      if (fogActive && fogSet.has(i2)) el.classList.add('fog');
    })(cell, idx));
    removed++;
  }

  movesPlayed++;
  sfxRebar();
  sfxSlice();
  eventLineEl.textContent = '⚡ ' + turnLabel() + ' применил «Крестовый удар»! Фигур уничтожено: ' + removed + '.';
  afterSession(3000, () => { eventLineEl.textContent = ''; });

  endAction();
}

// Туман от способности нолика: 3x3, живёт 5 ходов
function applyAbilityFog(cells) {
  abilityFogActive = true;
  for (const [rr, cc] of cells) {
    const idx = rr * SIZE + cc;
    abilityFogSet.add(idx);
    boardEl.children[idx].classList.add('fog');
  }
  abilityFogEndMove = movesPlayed + 5;
  sfxRebar();
}

// Способность нолика: ставим туман, тратим ход
function useOAbility(r0, c0) {
  const cells = fogCellsFor(r0, c0);
  const msg = { type: 'ability', kind: 'fogplace', cells: cells, by: myIndex };
  if (mode === 'lan') {
    if (isHost) sendAll(msg); else send(msg);
  }
  abilityReady.O = movesPlayed + ABILITY_COOLDOWN.O;
  abilityTargeting = null;
  boardEl.classList.remove('ability-aim');
  clearAbilityPreview();

  movesPlayed++;
  applyAbilityFog(cells);
  eventLineEl.className = 'gray';
  eventLineEl.textContent = '🌫 ' + turnLabel() + ' наложил туман 3×3! Он рассеется через 5 ходов.';
  afterSession(3500, () => { eventLineEl.textContent = ''; eventLineEl.className = ''; });

  endAction();
}

// Головокружение: у выбранного врага поле закружится на 5 ходов
function startSpin(moves) {
  spinMovesLeft = moves;
  boardEl.classList.add('spinning');
  sfxRebar();
}

function tickSpin() {
  if (spinMovesLeft > 0) {
    spinMovesLeft--;
    if (spinMovesLeft === 0) boardEl.classList.remove('spinning');
  }
}

// Выбор жертвы головокружения
function trySpinTarget(r, c, me) {
  const v = board[r][c];
  if (v === '' || v === 'W' || v === me) {
    showAbilityLine('⚡ Головокружение: выбери фигуру врага!');
    return;
  }

  const targetIdx = SYMBOLS.indexOf(v);
  abilityReady.T = movesPlayed + ABILITY_COOLDOWN.T;
  abilityTargeting = null;
  boardEl.classList.remove('ability-aim');

  if (mode === 'lan') {
    const msg = { type: 'ability', kind: 'spin', by: myIndex, target: targetIdx };
    if (isHost) routeSpin(msg); else send(msg);
  } else {
    startSpin(SPIN_MOVES);
  }

  const victimName = mode === 'computer' ? 'бота'
    : mode === 'lan' ? lanNames[targetIdx] : playerNames[targetIdx];
  eventLineEl.textContent = '⚡ ' + turnLabel() + ' ошеломил ' + victimName +
    ': поле закружится на ' + SPIN_MOVES + ' ходов!';
  afterSession(3000, () => { eventLineEl.textContent = ''; });
}

// Хост доставляет головокружение конкретному игроку
function routeSpin(msg) {
  if (msg.target === 0) {
    startSpin(SPIN_MOVES);
  } else {
    const s = lanSlots[msg.target - 1];
    if (s && s.channel && s.channel.readyState === 'open') {
      s.channel.send(JSON.stringify(msg));
    }
  }
}

// Нюх на победу: подсвечиваем клетки, где не хватает ровно ОДНОЙ фигуры до победы.
// Проверяем всех игроков, включая самого квадрата.
function useSAbility() {
  abilityReady.S = movesPlayed + ABILITY_COOLDOWN.S;
  sfxRebar();
  const marked = new Set();

  for (let r = 0; r < SIZE; r++) {
    for (let c = 0; c < SIZE; c++) {
      if (board[r][c] !== '') continue;
      for (const o of SYMBOLS) {
        // 1e7 = если фигура o встанет сюда, её комбинация соберётся сразу
        if (patternScore(r, c, o) >= 1e7) {
          marked.add(r * SIZE + c);
          break;
        }
      }
    }
  }

  for (const idx of marked) {
    boardEl.children[idx].classList.add('danger-cell');
  }
  afterSession(7000, () => {
    for (const idx of marked) boardEl.children[idx].classList.remove('danger-cell');
  });

  showAbilityLine(marked.size
    ? '⚡ Победные клетки подсвечены жёлтым: ' + marked.size + '! Одной фигуры до победы.'
    : '⚡ Победных клеток нет — никто не на шаге от победы.');
  afterSession(3000, updateAbilityLine);
}

// Применение способности, пришедшей по сети
function applyLanAbility(data) {
  if (data.kind === 'blast') {
    applyAbilityBlast(data.r, data.c);
  } else if (data.kind === 'fogplace') {
    applyAbilityFog(data.cells);
  } else if (data.kind === 'comfort') {
    applyComfort(data.r, data.c);
  }
}

// Клавиши способностей работают в любой раскладке и не мешают набору текста
document.addEventListener('keydown', e => {
  const map = { KeyE: 'X', KeyR: 'O', KeyT: 'T', KeyS: 'S', KeyZ: 'P', KeyM: 'D' };
  const fig = map[e.code];
  if (!fig) return;
  if (e.target && (e.target.tagName === 'INPUT' || e.target.tagName === 'TEXTAREA')) return;
  attemptAbility(fig);
});

// Наведение в режиме способности подсвечивает зону или жертву (только ПК)
boardEl.addEventListener('mouseover', e => {
  if (IS_TOUCH) return;
  if (!abilityTargeting) return;
  if (e.target.dataset.r === undefined) return;
  const r = +e.target.dataset.r;
  const c = +e.target.dataset.c;
  clearAbilityPreview();

  if (abilityTargeting === 'X') {
    for (const [rr, cc] of abilityCells(r, c)) {
      const idx = rr * SIZE + cc;
      if (board[rr][cc] !== '' && board[rr][cc] !== 'W') {
        boardEl.children[idx].classList.add('ability-preview');
      }
    }
  } else if (abilityTargeting === 'O') {
    for (const [rr, cc] of fogCellsFor(r, c)) {
      boardEl.children[rr * SIZE + cc].classList.add('ability-preview');
    }
  } else if (abilityTargeting === 'T') {
    const v = board[r][c];
    if (v && v !== 'W' && v !== SYMBOLS[turn]) {
      boardEl.children[r * SIZE + c].classList.add('ability-preview');
    }
  } else if (abilityTargeting === 'P') {
    if (board[r][c] === '') {
      for (const [rr, cc] of aroundCells(r, c)) {
        boardEl.children[rr * SIZE + cc].classList.add('ability-preview');
      }
    }
  } else if (abilityTargeting === 'D') {
    boardEl.children[r * SIZE + c].classList.add('ability-preview');
  }
});
boardEl.addEventListener('mouseout', clearAbilityPreview);

function showStatus(prefix, fig) {
  statusEl.innerHTML = prefix + ' ' + figHTML(fig);
  updateAbilityLine();
}

function makeMove(e) {
  if (gameOver) return;
  if (isBot[turn]) return;
  if (mode === 'lan' && turn !== myIndex) return;

  const r = +e.target.dataset.r;
  const c = +e.target.dataset.c;
  const idx = r * SIZE + c;
  const occupant = board[r][c];
  const me = SYMBOLS[turn];

  // Режим способности: клик управляет способностью, а не ходом
  if (abilityTargeting === 'X') {
    const msg = { type: 'ability', kind: 'blast', r: r, c: c, by: myIndex };
    if (mode === 'lan') {
      if (isHost) sendAll(msg); else send(msg);
    }
    applyAbilityBlast(r, c);
    return;
  }
  if (abilityTargeting === 'O') {
    useOAbility(r, c);
    return;
  }
  if (abilityTargeting === 'T') {
    trySpinTarget(r, c, me);
    return;
  }
  if (abilityTargeting === 'P') {
    if (board[r][c] !== '') {
      showAbilityLine('🛋 Зона комфорта: выбери ПУСТУЮ клетку!');
      return;
    }
    const msg = { type: 'ability', kind: 'comfort', r: r, c: c, by: myIndex };
    if (mode === 'lan') {
      if (isHost) sendAll(msg); else send(msg);
    }
    applyComfort(r, c);
    return;
  }
  if (abilityTargeting === 'D') {
    const power = hammerPower(rageCount);
    const msg = { type: 'ability', kind: 'hammer', r: r, c: c, power: power, by: myIndex };
    if (mode === 'lan') {
      if (isHost) sendAll(msg); else send(msg);
    }
    applyHammer(r, c, power);
    rageCount = 0;
    movesPlayed++;
    endAction();
    return;
  }

  if (occupant !== '' && occupant !== 'W' && occupant !== me &&
      smokeActive && weakSet.has(idx)) {
    if (doAttack(r, c) && mode === 'lan') {
      if (isHost) sendAll({ type: 'attack', r, c, by: myIndex });
      else send({ type: 'attack', r, c, by: myIndex });
    }
    return;
  }

  if (doMove(r, c) && mode === 'lan') {
    if (isHost) sendAll({ type: 'move', r, c, by: myIndex });
    else send({ type: 'move', r, c, by: myIndex });
  }
}

function endAction() {
  if (fogActive && movesPlayed >= fogEndMove) {
    clearFog();
  }

  // Туман от способности нолика рассеивается через 5 ходов
  if (abilityFogActive && movesPlayed >= abilityFogEndMove) {
    for (const idx of abilityFogSet) {
      boardEl.children[idx].classList.remove('fog');
      if (fogActive && fogSet.has(idx)) boardEl.children[idx].classList.add('fog');
    }
    abilityFogSet.clear();
    abilityFogActive = false;
  }

  // Головокружение тикает каждый ход
  tickSpin();

  const freeLeft = board.some(row => row.some(v => v === ''));
  if (!freeLeft) {
    gameOver = true;
    statusEl.textContent = 'Ничья! Свободных клеток не осталось.';
    sfxDraw();
    grantReward(-1);
    return;
  }

  turn = (turn + 1) % SYMBOLS.length;
  showStatus('Ход: ' + turnLabel(), SYMBOLS[turn]);
  if (isBot[turn]) scheduleBot();
  maybeEvents();
}

function doMove(r, c) {
  r = +r; c = +c;
  if (gameOver) return false;
  if (board[r][c] !== '') return false;

  const player = SYMBOLS[turn];
  const idx = r * SIZE + c;
  const cell = boardEl.children[idx];
  board[r][c] = player;
  cell.classList.add(player.toLowerCase());

  if (SVG_SHAPES[player]) {
    cell.innerHTML = SVG_SHAPES[player];
  } else {
    cell.textContent = player;
  }
  movesPlayed++;
  sfxPlace(player);

  // Злость ромба: перекрыл победную клетку врага — злость растёт (у всех синхронно)
  addRage(r, c);

  if (smokeActive && smokeSet.has(idx)) {
    weakSet.add(idx);
    cell.classList.add('weak');
  }

  const winLine = checkWin(r, c, player);
  if (winLine) {
    if (smokeActive && winLine.every(([rr, cc]) => smokeSet.has(rr * SIZE + cc))) {
      eventLineEl.className = 'green';
      eventLineEl.textContent = '💨 Дым слабости! Комбинация в дыму не считается победой.';
      afterSession(3000, () => { eventLineEl.textContent = ''; eventLineEl.className = ''; });
    } else {
      gameOver = true;
      showStatus(winnerText(player) + '! 🎉', player);
      winLine.forEach(([rr, cc]) =>
        boardEl.children[rr * SIZE + cc].classList.add('win'));
      sfxWin();
      grantReward(turn);
      return true;
    }
  }

  endAction();
  return true;
}

function doAttack(r, c) {
  r = +r; c = +c;
  if (gameOver) return false;

  const idx = r * SIZE + c;
  const victim = board[r][c];
  if (victim === '' || victim === 'W') return false;
  if (!weakSet.has(idx)) return false;

  board[r][c] = 'W';
  const cell = boardEl.children[idx];
  cell.innerHTML = '';
  cell.className = 'cell wall';
  if (smokeSet.has(idx)) cell.classList.add('smoke');
  if (fogSet.has(idx)) cell.classList.add('fog');
  weakSet.delete(idx);
  movesPlayed++;
  sfxAttack();

  const killer = mode === 'computer'
    ? (isBot[turn] ? 'Бот' : account.name)
    : (mode === 'lan' ? lanNames[turn] : playerNames[turn]);
  eventLineEl.className = 'green';
  eventLineEl.textContent = '💨 ' + killer + ' уничтожил ослабленную фигуру (' +
    FIG_NAME[victim] + ')! На её месте теперь стена.';
  afterSession(2500, () => { eventLineEl.textContent = ''; eventLineEl.className = ''; });

  endAction();
  return true;
}

// Проверка победы по всем паттернам фигуры: вернём клетки первого собранного
function checkWin(r, c, p) {
  for (const pattern of PATTERNS[p]) {
    const cells = new Set();
    let found = false;

    for (const [dr, dc] of pattern) {
      const ar = r - dr, ac = c - dc;
      let ok = true;
      for (const [pd, pc2] of pattern) {
        const rr = ar + pd, cc = ac + pc2;
        if (rr < 0 || rr >= SIZE || cc < 0 || cc >= SIZE || board[rr][cc] !== p) {
          ok = false;
          break;
        }
      }
      if (ok) {
        pattern.forEach(([pd, pc2]) => cells.add((ar + pd) * SIZE + (ac + pc2)));
        found = true;
      }
    }

    if (found) {
      return [...cells].map(idx => [Math.floor(idx / SIZE), idx % SIZE]);
    }
  }
  return null;
}

function winBlockedBySmoke(r, c, p) {
  if (!smokeActive) return false;
  for (const pattern of PATTERNS[p]) {
    for (const [dr, dc] of pattern) {
      const ar = r - dr, ac = c - dc;
      let ok = true;
      let allInSmoke = true;
      for (const [pd, pc2] of pattern) {
        const rr = ar + pd, cc = ac + pc2;
        if (!inBoard(rr, cc) || (board[rr][cc] !== p && !(rr === r && cc === c))) {
          ok = false;
          break;
        }
        if (!smokeSet.has(rr * SIZE + cc)) allInSmoke = false;
      }
      if (ok && !allInSmoke) return false;
    }
  }
  return true;
}

// ===== Случайные события =====
function maybeEvents() {
  if (gameOver) return;
  if (mode === 'lan' && !isHost) return;
  if (movesPlayed < 4) return;

  if (settings.meteorite && Math.random() < METEOR_CHANCE) {
    const r = 1 + Math.floor(Math.random() * (SIZE - 2));
    const c = 1 + Math.floor(Math.random() * (SIZE - 2));
    if (mode === 'lan') sendAll({ type: 'event', kind: 'meteor', r, c });
    showMeteorWarning(r, c);
    return;
  }

  if (settings.smoke && !smokeUsed && movesPlayed >= 6 &&
      Math.random() < SMOKE_CHANCE) {
    smokeUsed = true;
    const r = Math.floor(Math.random() * (SIZE - SMOKE_SIZE + 1));
    const c = Math.floor(Math.random() * (SIZE - SMOKE_SIZE + 1));
    if (mode === 'lan') sendAll({ type: 'event', kind: 'smoke', r, c });
    showSmokeWarning(r, c);
    return;
  }

  if (settings.fog && !fogUsed && movesPlayed >= 6 &&
      Math.random() < FOG_CHANCE) {
    fogUsed = true;
    const r = Math.floor(Math.random() * (SIZE - FOG_SIZE + 1));
    const c = Math.floor(Math.random() * (SIZE - FOG_SIZE + 1));
    if (mode === 'lan') sendAll({ type: 'event', kind: 'fog', r, c });
    showFogWarning(r, c);
    return;
  }

  if (settings.shrink && !shrinkUsed) {
    let filled = 0;
    for (const row of board) for (const v of row) if (v !== '') filled++;
    const ratio = filled / (SIZE * SIZE);
    if (ratio >= SHRINK_START_RATIO && Math.random() < SHRINK_CHANCE) {
      shrinkUsed = true;
      if (mode === 'lan') sendAll({ type: 'event', kind: 'shrink' });
      showShrinkWarning();
    }
  }
}

function showMeteorWarning(r, c) {
  const area = [];
  for (let dr = -1; dr <= 1; dr++) {
    for (let dc = -1; dc <= 1; dc++) {
      const rr = r + dr, cc = c + dc;
      area.push([rr, cc]);
      boardEl.children[rr * SIZE + cc].classList.add('meteor-warning');
    }
  }
  sfxMeteorWarn();

  eventLineEl.textContent = '☄️ Метеорит летит! Зона под ударом — уносите фигуры!';
  afterSession(METEOR_WARN_MS, () => {
    strikeMeteor(area);
  });
}

function strikeMeteor(area) {
  for (const [rr, cc] of area) {
    const idx = rr * SIZE + cc;
    const cell = boardEl.children[idx];
    cell.classList.remove('meteor-warning');
    if (board[rr][cc] !== '' && board[rr][cc] !== 'W') {
      board[rr][cc] = '';
      cell.innerHTML = '';
      cell.className = 'cell';
      if (smokeActive && smokeSet.has(idx)) cell.classList.add('smoke');
      if (fogActive && fogSet.has(idx)) cell.classList.add('fog');
      weakSet.delete(idx);
      cell.classList.add('crater');
      afterSession(1800, (function (el, idx2) {
        return () => {
          el.classList.remove('crater');
          if (smokeActive && smokeSet.has(idx2)) el.classList.add('smoke');
          if (fogActive && fogSet.has(idx2)) el.classList.add('fog');
        };
      })(cell, idx));
    }
  }
  sfxMeteorHit();
  eventLineEl.textContent = '☄️ Метеорит ударил! Фигуры в зоне уничтожены.';
  afterSession(2500, () => { eventLineEl.textContent = ''; });
}

function showSmokeWarning(r, c) {
  for (let dr = 0; dr < SMOKE_SIZE; dr++) {
    for (let dc = 0; dc < SMOKE_SIZE; dc++) {
      boardEl.children[(r + dr) * SIZE + (c + dc)].classList.add('smoke-pre');
    }
  }
  sfxSmoke();
  eventLineEl.className = 'green';
  eventLineEl.textContent = '💨 Дым слабости сгущается! Область скоро накроет...';
  afterSession(SMOKE_WARN_MS, () => {
    applySmoke(r, c);
  });
}

function applySmoke(r, c) {
  smokeActive = true;
  smokeSet.clear();
  for (let dr = 0; dr < SMOKE_SIZE; dr++) {
    for (let dc = 0; dc < SMOKE_SIZE; dc++) {
      const rr = r + dr, cc = c + dc;
      const idx = rr * SIZE + cc;
      const cell = boardEl.children[idx];
      cell.classList.remove('smoke-pre');
      cell.classList.add('smoke');
      smokeSet.add(idx);
      const v = board[rr][cc];
      if (v !== '' && v !== 'W') {
        weakSet.add(idx);
        cell.classList.add('weak');
      }
    }
  }
  eventLineEl.textContent = '💨 Дым слабости накрыл область 6×6! Фигуры в нём можно уничтожать, а победить комбинацией внутри дыма нельзя.';
  afterSession(4500, () => { eventLineEl.textContent = ''; eventLineEl.className = ''; });
}

function showFogWarning(r, c) {
  for (let dr = 0; dr < FOG_SIZE; dr++) {
    for (let dc = 0; dc < FOG_SIZE; dc++) {
      boardEl.children[(r + dr) * SIZE + (c + dc)].classList.add('fog-pre');
    }
  }
  sfxFog();
  eventLineEl.className = 'gray';
  eventLineEl.textContent = '☁️ Сгущается туман! Скоро фигуры в нём будут скрыты...';
  afterSession(FOG_WARN_MS, () => {
    applyFog(r, c);
  });
}

function applyFog(r, c) {
  fogActive = true;
  fogSet.clear();
  fogEndMove = movesPlayed + FOG_DURATION;
  for (let dr = 0; dr < FOG_SIZE; dr++) {
    for (let dc = 0; dc < FOG_SIZE; dc++) {
      const idx = (r + dr) * SIZE + (c + dc);
      const cell = boardEl.children[idx];
      cell.classList.remove('fog-pre');
      cell.classList.add('fog');
      fogSet.add(idx);
    }
  }
  eventLineEl.className = 'gray';
  eventLineEl.textContent = '☁️ Туман накрыл область 8×8! Фигуры скрыты — рассчитывай на память.';
  afterSession(4000, () => { eventLineEl.textContent = ''; eventLineEl.className = ''; });
}

function clearFog() {
  fogActive = false;
  for (const idx of fogSet) {
    boardEl.children[idx].classList.remove('fog', 'fog-pre');
  }
  fogSet.clear();
  sfxFogClear();
  eventLineEl.className = 'gray';
  eventLineEl.textContent = '☁️ Туман рассеялся! Всё снова видно.';
  afterSession(2500, () => { eventLineEl.textContent = ''; eventLineEl.className = ''; });
}

function showShrinkWarning() {
  for (let r = 0; r < SIZE; r++) {
    for (let c = 0; c < SIZE; c++) {
      if (r === 0 || r === SIZE - 1 || c === 0 || c === SIZE - 1) {
        boardEl.children[r * SIZE + c].classList.add('edge-warning');
      }
    }
  }
  sfxShrinkWarn();
  eventLineEl.textContent = '📉 Поле сужается! Край скоро обвалится!';
  afterSession(SHRINK_WARN_MS, () => {
    applyShrink();
  });
}

function applyShrink() {
  for (let r = 0; r < SIZE; r++) {
    for (let c = 0; c < SIZE; c++) {
      const onEdge = r === 0 || r === SIZE - 1 || c === 0 || c === SIZE - 1;
      if (!onEdge) continue;
      const idx = r * SIZE + c;
      const cell = boardEl.children[idx];
      cell.classList.remove('edge-warning');
      board[r][c] = 'W';
      weakSet.delete(idx);
      cell.classList.remove('smoke');
      cell.classList.add('wall');
      cell.innerHTML = '';
    }
  }
  eventLineEl.textContent = '📉 Поле сузилось! Окраина стала стеной.';
  afterSession(2500, () => { eventLineEl.textContent = ''; });
}

// ===== Панелька с целевыми комбинациями =====
// У фигуры может быть несколько паттернов — показываем все рядом
function renderCombos() {
  const wrap = document.getElementById('combos');
  wrap.innerHTML = '';
  for (const fig of SYMBOLS) {
    const box = document.createElement('div');
    box.className = 'combo';

    const grids = document.createElement('div');
    grids.className = 'combo-grids';

    for (const pat of PATTERNS[fig]) {
      const rows = Math.max(...pat.map(pt => pt[0])) + 1;
      const cols = Math.max(...pat.map(pt => pt[1])) + 1;
      const grid = document.createElement('div');
      grid.className = 'combo-grid';
      grid.style.gridTemplateColumns = 'repeat(' + cols + ', 14px)';
      for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
          const cell = document.createElement('div');
          cell.className = 'combo-cell';
          if (pat.some(pt => pt[0] === r && pt[1] === c)) {
            cell.classList.add('on', fig.toLowerCase());
            if (SVG_SHAPES[fig]) cell.innerHTML = SVG_SHAPES[fig];
            else cell.textContent = fig;
          }
          grid.appendChild(cell);
        }
      }
      grids.appendChild(grid);
    }

    const label = document.createElement('span');
    label.textContent = FIG_NAME[fig];
    box.appendChild(grids);
    box.appendChild(label);
    wrap.appendChild(box);
  }
}

function restart(fromNet) {
  gameSession++;
  board = Array.from({ length: SIZE }, () => Array(SIZE).fill(''));
  turn = 0;
  gameOver = false;
  movesPlayed = 0;
  shrinkUsed = false;
  smokeUsed = false;
  fogUsed = false;
  rewardGiven = false;
  smokeActive = false;
  smokeSet.clear();
  weakSet.clear();
  fogActive = false;
  fogSet.clear();
  fogEndMove = 0;
  abilityReady = Object.assign({}, ABILITY_COOLDOWN);
  abilityTargeting = null;
  boardEl.classList.remove('ability-aim');
  clearAbilityPreview();
  abilityFogActive = false;
  abilityFogSet.clear();
  abilityFogEndMove = 0;
  spinMovesLeft = 0;
  boardEl.classList.remove('spinning');
  rageCount = 0;
  eventLineEl.textContent = '';
  eventLineEl.className = '';
  abilityLineEl.textContent = '';

  for (const cell of boardEl.children) {
    cell.innerHTML = '';
    cell.className = 'cell';
  }

  if (playOnCustomMap && mapWalls) {
    for (let r = 0; r < SIZE; r++) {
      for (let c = 0; c < SIZE; c++) {
        if (mapWalls[r][c]) {
          board[r][c] = 'W';
          boardEl.children[r * SIZE + c].classList.add('wall');
        }
      }
    }
  }

  showStatus('Ход: ' + turnLabel(), SYMBOLS[0]);
  renderCombos();
  if (mode === 'lan' && !fromNet) {
    if (isHost) sendAll({ type: 'restart' });
    else send({ type: 'restart' });
  }
  if (mode === 'computer' && isBot[0]) scheduleBot();
}

// ===== Бот =====
function scheduleBot() {
  const session = gameSession;
  setTimeout(() => {
    if (session !== gameSession || gameOver) return;
    botMove();
  }, BOT_DELAY);
}

function inBoard(r, c) {
  return r >= 0 && r < SIZE && c >= 0 && c < SIZE;
}

// Оценка клетки для фигуры p по ВСЕМ её паттернам
function patternScore(r, c, p) {
  let score = 0;

  for (const pattern of PATTERNS[p]) {
    for (const [dr, dc] of pattern) {
      const ar = r - dr, ac = c - dc;
      let ok = true;
      let own = 1;
      for (const [pd, pc2] of pattern) {
        const rr = ar + pd, cc = ac + pc2;
        if (!inBoard(rr, cc)) { ok = false; break; }
        if (rr === r && cc === c) continue;
        if (board[rr][cc] === p) own++;
        else if (board[rr][cc] !== '') { ok = false; break; }
      }
      if (ok) {
        if (own === pattern.length) return 1e7;
        score += Math.pow(own, 3);
      }
    }
  }
  return score;
}

function bestWeakVictim(p) {
  let best = null, bestDanger = -1;
  for (const idx of weakSet) {
    const r = Math.floor(idx / SIZE), c = idx % SIZE;
    const owner = board[r][c];
    if (owner === '' || owner === 'W' || owner === p) continue;
    const danger = patternScore(r, c, owner);
    if (danger > bestDanger) {
      bestDanger = danger;
      best = [r, c];
    }
  }
  return { victim: best, danger: bestDanger };
}

function botMove() {
  const p = SYMBOLS[turn];
  const opponents = SYMBOLS.filter(x => x !== p);

  const empties = [];
  for (let r = 0; r < SIZE; r++) {
    for (let c = 0; c < SIZE; c++) {
      if (board[r][c] === '') empties.push([r, c]);
    }
  }
  if (empties.length === 0) return;

  let move = null;

  if (difficulty !== 'easy') {
    move = empties.find(([r, c]) =>
      patternScore(r, c, p) >= 1e7 && !winBlockedBySmoke(r, c, p));
  }

  const weakInfo = smokeActive ? bestWeakVictim(p) : { victim: null, danger: -1 };

  if (!move && weakInfo.victim && weakInfo.danger >= 1e7) {
    move = weakInfo.victim;
  }

  if (!move && difficulty !== 'easy') {
    for (const [r, c] of empties) {
      for (const o of opponents) {
        if (patternScore(r, c, o) >= 1e7 && !winBlockedBySmoke(r, c, o)) {
          move = [r, c];
          break;
        }
      }
      if (move) break;
    }
  }

  if (!move && weakInfo.victim) {
    if (difficulty === 'easy') {
      if (Math.random() < 0.4) move = weakInfo.victim;
    } else {
      const need = difficulty === 'medium' ? 27 : 8;
      if (weakInfo.danger >= need) move = weakInfo.victim;
    }
  }

  if (!move) {
    if (difficulty === 'easy') {
      move = empties[Math.floor(Math.random() * empties.length)];
    } else {
      const w = difficulty === 'medium' ? 0.3 : 0.9;
      let best = -Infinity;
      for (const [r, c] of empties) {
        const own = patternScore(r, c, p);
        const opp = Math.max(...opponents.map(o => patternScore(r, c, o)));
        const score = own + w * opp + Math.random() * 30;
        if (score > best) {
          best = score;
          move = [r, c];
        }
      }
    }
  }

  if (board[move[0]][move[1]] !== '') {
    doAttack(move[0], move[1]);
  } else {
    doMove(move[0], move[1]);
  }
}

// ===== Первый запуск =====
renderAccInfo();
if (!account) {
  showOnly(accountEl);
  document.getElementById('acc-name').focus();
} else {
  showOnly(menuEl);
}
</script>
</body>
</html>
