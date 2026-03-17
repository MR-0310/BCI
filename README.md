<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NeuroHome — Brainwave Smart Home</title>
<link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@300;400;500;600;700&family=Share+Tech+Mono&family=Orbitron:wght@400;700;900&display=swap" rel="stylesheet">
<style>
  :root {
    --bg-void: #020508;
    --bg-deep: #050d14;
    --bg-panel: rgba(8, 20, 35, 0.85);
    --bg-card: rgba(10, 25, 45, 0.9);
    --neural-cyan: #00f5ff;
    --neural-blue: #0088ff;
    --neural-purple: #8b5cf6;
    --neural-green: #00ff88;
    --neural-amber: #ffaa00;
    --neural-red: #ff4466;
    --text-primary: #e8f4fd;
    --text-secondary: #7ab8d4;
    --text-dim: #3a6880;
    --border-glow: rgba(0, 245, 255, 0.15);
    --border-active: rgba(0, 245, 255, 0.5);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--bg-void);
    color: var(--text-primary);
    font-family: 'Rajdhani', sans-serif;
    min-height: 100vh;
    overflow-x: hidden;
    cursor: none;
  }

  /* Custom cursor */
  .cursor {
    position: fixed; width: 12px; height: 12px;
    background: var(--neural-cyan); border-radius: 50%;
    pointer-events: none; z-index: 9999;
    transform: translate(-50%, -50%);
    transition: width 0.2s, height 0.2s, background 0.2s;
    box-shadow: 0 0 15px var(--neural-cyan), 0 0 30px rgba(0,245,255,0.3);
    mix-blend-mode: screen;
  }
  .cursor-ring {
    position: fixed; width: 36px; height: 36px;
    border: 1px solid rgba(0,245,255,0.4);
    border-radius: 50%; pointer-events: none; z-index: 9998;
    transform: translate(-50%, -50%);
    transition: all 0.08s ease;
  }

  /* Animated neural background */
  .neural-bg {
    position: fixed; top: 0; left: 0; width: 100%; height: 100%;
    z-index: 0; overflow: hidden;
  }
  .neural-bg canvas { position: absolute; top: 0; left: 0; }

  /* Grid overlay */
  .grid-overlay {
    position: fixed; top: 0; left: 0; width: 100%; height: 100%;
    background-image:
      linear-gradient(rgba(0,245,255,0.02) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0,245,255,0.02) 1px, transparent 1px);
    background-size: 60px 60px;
    z-index: 0;
  }

  /* Layout */
  .app { position: relative; z-index: 1; display: grid; grid-template-rows: 70px 1fr; min-height: 100vh; }

  /* Header */
  header {
    display: flex; align-items: center; justify-content: space-between;
    padding: 0 32px;
    background: rgba(2,5,8,0.9);
    border-bottom: 1px solid var(--border-glow);
    backdrop-filter: blur(20px);
    position: sticky; top: 0; z-index: 100;
  }

  .logo {
    display: flex; align-items: center; gap: 14px;
  }
  .logo-icon {
    width: 38px; height: 38px; position: relative;
  }
  .logo-icon svg { width: 100%; height: 100%; }
  .logo-text {
    font-family: 'Orbitron', monospace;
    font-size: 18px; font-weight: 900;
    letter-spacing: 3px;
    color: var(--neural-cyan);
    text-shadow: 0 0 20px rgba(0,245,255,0.5);
  }
  .logo-sub {
    font-family: 'Share Tech Mono', monospace;
    font-size: 9px; color: var(--text-dim);
    letter-spacing: 2px; margin-top: -4px;
  }

  .header-center {
    display: flex; align-items: center; gap: 32px;
  }

  .brain-status {
    display: flex; align-items: center; gap: 10px;
    background: rgba(0,245,255,0.05);
    border: 1px solid var(--border-glow);
    border-radius: 4px; padding: 8px 16px;
  }
  .brain-dot {
    width: 8px; height: 8px; border-radius: 50%;
    background: var(--neural-green);
    box-shadow: 0 0 10px var(--neural-green);
    animation: pulse-green 2s infinite;
  }
  @keyframes pulse-green {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.6; transform: scale(1.3); }
  }
  .brain-label {
    font-family: 'Share Tech Mono', monospace;
    font-size: 11px; color: var(--neural-green);
    letter-spacing: 1px;
  }

  .signal-bars {
    display: flex; align-items: flex-end; gap: 3px; height: 20px;
  }
  .signal-bar {
    width: 4px; background: var(--neural-cyan);
    border-radius: 2px;
    animation: signal-anim 1.5s ease-in-out infinite;
  }
  .signal-bar:nth-child(1) { height: 6px; animation-delay: 0s; }
  .signal-bar:nth-child(2) { height: 10px; animation-delay: 0.1s; }
  .signal-bar:nth-child(3) { height: 14px; animation-delay: 0.2s; }
  .signal-bar:nth-child(4) { height: 18px; animation-delay: 0.3s; }
  .signal-bar:nth-child(5) { height: 12px; animation-delay: 0.4s; }
  @keyframes signal-anim {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.3; }
  }

  .header-right {
    display: flex; align-items: center; gap: 20px;
  }

  .time-display {
    font-family: 'Share Tech Mono', monospace;
    font-size: 22px; color: var(--text-primary);
    letter-spacing: 2px;
  }
  .date-display {
    font-family: 'Share Tech Mono', monospace;
    font-size: 10px; color: var(--text-dim);
    letter-spacing: 1px; text-align: right;
  }

  .avatar {
    width: 38px; height: 38px; border-radius: 50%;
    background: linear-gradient(135deg, var(--neural-blue), var(--neural-purple));
    border: 2px solid var(--neural-cyan);
    display: flex; align-items: center; justify-content: center;
    font-size: 14px; font-weight: 700;
    box-shadow: 0 0 15px rgba(0,245,255,0.3);
  }

  /* Main content */
  main {
    display: grid;
    grid-template-columns: 260px 1fr 300px;
    grid-template-rows: auto;
    gap: 20px; padding: 24px;
    align-items: start;
  }

  /* Panels */
  .panel {
    background: var(--bg-panel);
    border: 1px solid var(--border-glow);
    border-radius: 8px;
    backdrop-filter: blur(20px);
    overflow: hidden;
    position: relative;
  }
  .panel::before {
    content: ''; position: absolute; top: 0; left: 0; right: 0; height: 1px;
    background: linear-gradient(90deg, transparent, var(--neural-cyan), transparent);
    opacity: 0.4;
  }

  .panel-header {
    display: flex; align-items: center; justify-content: space-between;
    padding: 14px 18px;
    border-bottom: 1px solid var(--border-glow);
  }
  .panel-title {
    font-family: 'Orbitron', monospace;
    font-size: 10px; font-weight: 700;
    letter-spacing: 3px; color: var(--text-secondary);
    text-transform: uppercase;
  }
  .panel-badge {
    font-family: 'Share Tech Mono', monospace;
    font-size: 9px; padding: 2px 8px;
    border-radius: 2px;
    background: rgba(0,245,255,0.1);
    border: 1px solid rgba(0,245,255,0.2);
    color: var(--neural-cyan);
  }

  /* ===== LEFT COLUMN: BRAIN WAVE ===== */
  .left-col { display: flex; flex-direction: column; gap: 20px; }

  /* Brainwave visualizer */
  .brainwave-panel { }
  .brainwave-canvas-wrap {
    padding: 16px 18px;
    position: relative;
  }
  .brainwave-canvas-wrap canvas {
    width: 100%; height: 80px; display: block;
  }

  /* Brain state indicators */
  .brain-states { padding: 0 18px 18px; display: flex; flex-direction: column; gap: 10px; }
  .brain-state-row {
    display: flex; align-items: center; gap: 10px;
  }
  .state-label {
    font-family: 'Share Tech Mono', monospace;
    font-size: 10px; color: var(--text-dim);
    width: 50px; flex-shrink: 0; letter-spacing: 1px;
  }
  .state-bar-track {
    flex: 1; height: 4px;
    background: rgba(255,255,255,0.05);
    border-radius: 2px; overflow: hidden;
  }
  .state-bar-fill {
    height: 100%; border-radius: 2px;
    transition: width 1.5s ease;
  }
  .state-value {
    font-family: 'Share Tech Mono', monospace;
    font-size: 10px; width: 30px; text-align: right;
  }

  /* Focus meter */
  .focus-meter { padding: 16px 18px 18px; }
  .focus-ring-wrap {
    display: flex; flex-direction: column; align-items: center; gap: 12px;
  }
  .focus-ring-container { position: relative; width: 130px; height: 130px; }
  .focus-ring-container svg { width: 100%; height: 100%; transform: rotate(-90deg); }
  .focus-ring-bg { fill: none; stroke: rgba(255,255,255,0.05); stroke-width: 6; }
  .focus-ring-fill {
    fill: none; stroke-width: 6;
    stroke-linecap: round;
    stroke-dasharray: 339; stroke-dashoffset: 70;
    filter: drop-shadow(0 0 6px var(--neural-cyan));
    stroke: url(#focusGrad);
    transition: stroke-dashoffset 2s ease;
  }
  .focus-center {
    position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
    text-align: center;
  }
  .focus-pct {
    font-family: 'Orbitron', monospace;
    font-size: 28px; font-weight: 900;
    color: var(--neural-cyan);
    text-shadow: 0 0 20px rgba(0,245,255,0.5);
    line-height: 1;
  }
  .focus-label {
    font-family: 'Share Tech Mono', monospace;
    font-size: 9px; color: var(--text-dim);
    letter-spacing: 2px; margin-top: 2px;
  }
  .mood-tags { display: flex; gap: 6px; flex-wrap: wrap; justify-content: center; }
  .mood-tag {
    font-family: 'Share Tech Mono', monospace;
    font-size: 9px; padding: 4px 10px;
    border-radius: 2px; letter-spacing: 1px;
  }
  .mood-tag.active {
    background: rgba(0,245,255,0.12);
    border: 1px solid rgba(0,245,255,0.35);
    color: var(--neural-cyan);
  }
  .mood-tag.inactive {
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.07);
    color: var(--text-dim);
  }

  /* ===== CENTER COLUMN ===== */
  .center-col { display: flex; flex-direction: column; gap: 20px; }

  /* Floor plan */
  .floor-plan-panel { }
  .floor-plan-wrap {
    padding: 20px;
    position: relative;
  }
  .floor-plan {
    position: relative; width: 100%; aspect-ratio: 16/9;
    background: rgba(0,0,0,0.3);
    border: 1px solid rgba(0,245,255,0.1);
    border-radius: 6px; overflow: hidden;
  }

  /* Room labels */
  .room {
    position: absolute;
    border: 1px solid rgba(0,245,255,0.12);
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    gap: 6px; cursor: pointer;
    transition: all 0.3s ease;
    border-radius: 4px;
  }
  .room:hover, .room.active {
    border-color: rgba(0,245,255,0.5);
    background: rgba(0,245,255,0.05);
  }
  .room.active { box-shadow: inset 0 0 30px rgba(0,245,255,0.05), 0 0 20px rgba(0,245,255,0.1); }

  .room-name {
    font-family: 'Share Tech Mono', monospace;
    font-size: 9px; letter-spacing: 1.5px;
    color: var(--text-dim); text-transform: uppercase;
  }
  .room-icon { font-size: 18px; filter: saturate(0.7); }
  .room-temp {
    font-family: 'Share Tech Mono', monospace;
    font-size: 11px; color: var(--text-secondary);
  }

  /* room positions */
  .room-living { top: 5%; left: 5%; width: 35%; height: 45%; }
  .room-kitchen { top: 5%; left: 42%; width: 27%; height: 45%; }
  .room-bedroom { top: 5%; right: 5%; width: 25%; height: 45%; }
  .room-bathroom { bottom: 5%; left: 5%; width: 20%; height: 45%; }
  .room-study { bottom: 5%; left: 27%; width: 28%; height: 45%; }
  .room-garage { bottom: 5%; right: 5%; width: 38%; height: 45%; }

  /* Device indicator dots */
  .room-devices { display: flex; gap: 3px; }
  .dev-dot {
    width: 5px; height: 5px; border-radius: 50%;
  }
  .dev-dot.on { background: var(--neural-green); box-shadow: 0 0 4px var(--neural-green); }
  .dev-dot.off { background: rgba(255,255,255,0.1); }

  /* Command feed */
  .command-feed { }
  .commands-list { padding: 8px 0; max-height: 160px; overflow: hidden; }
  .command-item {
    display: flex; align-items: center; gap: 12px;
    padding: 10px 18px;
    border-bottom: 1px solid rgba(255,255,255,0.03);
    animation: slide-in 0.4s ease;
  }
  @keyframes slide-in {
    from { opacity: 0; transform: translateX(-10px); }
    to { opacity: 1; transform: translateX(0); }
  }
  .cmd-time {
    font-family: 'Share Tech Mono', monospace;
    font-size: 9px; color: var(--text-dim); width: 46px; flex-shrink: 0;
  }
  .cmd-icon { font-size: 14px; flex-shrink: 0; width: 20px; text-align: center; }
  .cmd-text {
    font-size: 13px; color: var(--text-secondary); flex: 1;
    letter-spacing: 0.3px;
  }
  .cmd-text span { color: var(--neural-cyan); }
  .cmd-confidence {
    font-family: 'Share Tech Mono', monospace;
    font-size: 9px; padding: 2px 6px;
    border-radius: 2px;
  }
  .cmd-confidence.high {
    background: rgba(0,255,136,0.1); color: var(--neural-green);
    border: 1px solid rgba(0,255,136,0.2);
  }
  .cmd-confidence.med {
    background: rgba(255,170,0,0.1); color: var(--neural-amber);
    border: 1px solid rgba(255,170,0,0.2);
  }

  /* Quick controls grid */
  .controls-grid { padding: 16px 18px; display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }
  .ctrl-btn {
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    gap: 6px; padding: 14px 8px;
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.07);
    border-radius: 6px; cursor: pointer;
    transition: all 0.25s ease; text-align: center;
  }
  .ctrl-btn:hover {
    border-color: rgba(0,245,255,0.3);
    background: rgba(0,245,255,0.05);
    transform: translateY(-2px);
  }
  .ctrl-btn.active {
    border-color: rgba(0,245,255,0.5);
    background: rgba(0,245,255,0.08);
    box-shadow: 0 0 20px rgba(0,245,255,0.1);
  }
  .ctrl-icon { font-size: 20px; }
  .ctrl-name {
    font-family: 'Share Tech Mono', monospace;
    font-size: 8px; color: var(--text-dim); letter-spacing: 1px;
    text-transform: uppercase;
  }
  .ctrl-btn.active .ctrl-name { color: var(--neural-cyan); }

  /* ===== RIGHT COLUMN ===== */
  .right-col { display: flex; flex-direction: column; gap: 20px; }

  /* Environment stats */
  .env-stats { padding: 16px 18px; display: flex; flex-direction: column; gap: 14px; }
  .env-row { display: flex; align-items: center; gap: 12px; }
  .env-icon { font-size: 18px; width: 28px; text-align: center; }
  .env-info { flex: 1; }
  .env-name {
    font-size: 11px; color: var(--text-dim);
    font-family: 'Share Tech Mono', monospace; letter-spacing: 1px;
    text-transform: uppercase;
  }
  .env-val {
    font-family: 'Orbitron', monospace;
    font-size: 18px; font-weight: 700;
    color: var(--text-primary); line-height: 1.2;
  }
  .env-val span { font-size: 11px; color: var(--text-dim); }
  .env-micro {
    font-family: 'Share Tech Mono', monospace;
    font-size: 9px; padding: 2px 6px; border-radius: 2px;
  }
  .env-micro.ok { background: rgba(0,255,136,0.1); color: var(--neural-green); }
  .env-micro.warn { background: rgba(255,170,0,0.1); color: var(--neural-amber); }

  /* Energy ring */
  .energy-panel { }
  .energy-wrap { padding: 16px 18px; display: flex; flex-direction: column; align-items: center; gap: 14px; }
  .energy-arc {
    position: relative; width: 160px; height: 90px; overflow: hidden;
  }
  .energy-arc svg { width: 160px; height: 160px; transform: translateY(-50%); }
  .energy-arc-bg { fill: none; stroke: rgba(255,255,255,0.05); stroke-width: 10; }
  .energy-arc-fill {
    fill: none; stroke-width: 10;
    stroke-linecap: round;
    stroke-dasharray: 251; stroke-dashoffset: 80;
    stroke: url(#energyGrad);
    filter: drop-shadow(0 0 6px var(--neural-amber));
    transition: stroke-dashoffset 2s ease;
  }
  .energy-center {
    position: absolute; bottom: 0; left: 50%; transform: translateX(-50%);
    text-align: center;
  }
  .energy-kw {
    font-family: 'Orbitron', monospace;
    font-size: 26px; font-weight: 900;
    color: var(--neural-amber);
    text-shadow: 0 0 15px rgba(255,170,0,0.5);
    line-height: 1;
  }
  .energy-sub {
    font-family: 'Share Tech Mono', monospace;
    font-size: 9px; color: var(--text-dim); letter-spacing: 1px;
  }
  .energy-breakdown { width: 100%; }
  .e-row {
    display: flex; align-items: center; justify-content: space-between;
    padding: 5px 0; border-bottom: 1px solid rgba(255,255,255,0.04);
  }
  .e-name {
    font-family: 'Share Tech Mono', monospace;
    font-size: 10px; color: var(--text-dim); letter-spacing: 0.5px;
    display: flex; align-items: center; gap: 6px;
  }
  .e-dot { width: 5px; height: 5px; border-radius: 50%; }
  .e-val {
    font-family: 'Share Tech Mono', monospace;
    font-size: 10px; color: var(--text-secondary);
  }

  /* Scene presets */
  .scenes-grid { padding: 14px 18px 18px; display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
  .scene-btn {
    padding: 12px; border-radius: 6px; cursor: pointer;
    border: 1px solid rgba(255,255,255,0.07);
    background: rgba(255,255,255,0.02);
    transition: all 0.25s;
    text-align: left;
  }
  .scene-btn:hover {
    border-color: rgba(139,92,246,0.4);
    background: rgba(139,92,246,0.06);
    transform: translateY(-1px);
  }
  .scene-btn.on {
    border-color: rgba(139,92,246,0.5);
    background: rgba(139,92,246,0.1);
    box-shadow: 0 0 15px rgba(139,92,246,0.1);
  }
  .scene-emoji { font-size: 18px; display: block; margin-bottom: 6px; }
  .scene-name {
    font-family: 'Share Tech Mono', monospace;
    font-size: 9px; letter-spacing: 1.5px; text-transform: uppercase;
  }
  .scene-btn .scene-name { color: var(--text-dim); }
  .scene-btn.on .scene-name { color: var(--neural-purple); }

  /* Neural thought stream */
  .thought-stream { }
  .thoughts { padding: 10px 18px 18px; }
  .thought-item {
    display: flex; gap: 10px; padding: 8px 0;
    border-bottom: 1px solid rgba(255,255,255,0.03);
    align-items: flex-start;
  }
  .thought-strength {
    font-family: 'Share Tech Mono', monospace;
    font-size: 9px; color: var(--text-dim);
    width: 28px; flex-shrink: 0; padding-top: 2px;
  }
  .thought-bar-col { display: flex; flex-direction: column; gap: 2px; width: 50px; flex-shrink: 0; padding-top: 4px; }
  .thought-mini-bar {
    height: 3px; background: rgba(139,92,246,0.7);
    border-radius: 1px;
  }
  .thought-text {
    font-size: 12px; color: var(--text-secondary);
    line-height: 1.4; flex: 1;
    letter-spacing: 0.2px;
  }
  .thought-text em { font-style: normal; color: var(--neural-purple); }

  /* Scroll animation */
  @keyframes float-up {
    0% { transform: translateY(0); opacity: 1; }
    100% { transform: translateY(-8px); opacity: 0; }
  }

  /* Glowing scanline */
  body::after {
    content: ''; position: fixed; top: 0; left: 0; right: 0;
    height: 2px; z-index: 999; pointer-events: none;
    background: linear-gradient(90deg, transparent 0%, var(--neural-cyan) 50%, transparent 100%);
    opacity: 0.15;
    animation: scanline 8s linear infinite;
  }
  @keyframes scanline {
    0% { top: 0; } 100% { top: 100vh; }
  }

  /* Alert banner */
  .alert-bar {
    display: flex; align-items: center; gap: 10px;
    padding: 8px 18px;
    background: rgba(139,92,246,0.08);
    border-bottom: 1px solid rgba(139,92,246,0.2);
  }
  .alert-dot {
    width: 6px; height: 6px; border-radius: 50%;
    background: var(--neural-purple);
    box-shadow: 0 0 8px var(--neural-purple);
    animation: pulse-purple 2s infinite;
    flex-shrink: 0;
  }
  @keyframes pulse-purple {
    0%, 100% { opacity: 1; } 50% { opacity: 0.4; }
  }
  .alert-text {
    font-family: 'Share Tech Mono', monospace;
    font-size: 10px; color: rgba(139,92,246,0.9);
    letter-spacing: 1px;
  }
  .alert-tag {
    margin-left: auto;
    font-family: 'Share Tech Mono', monospace;
    font-size: 9px; padding: 2px 8px;
    border-radius: 2px;
    background: rgba(139,92,246,0.15);
    border: 1px solid rgba(139,92,246,0.3);
    color: var(--neural-purple);
  }

  /* Responsive small */
  @media (max-width: 1100px) {
    main { grid-template-columns: 240px 1fr; }
    .right-col { display: none; }
  }
  @media (max-width: 800px) {
    main { grid-template-columns: 1fr; }
    .left-col { display: none; }
  }
</style>
</head>
<body>

<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursorRing"></div>

<div class="neural-bg">
  <canvas id="neuralCanvas"></canvas>
</div>
<div class="grid-overlay"></div>

<div class="app">
  <header>
    <div class="logo">
      <div class="logo-icon">
        <svg viewBox="0 0 40 40" fill="none">
          <circle cx="20" cy="20" r="18" stroke="#00f5ff" stroke-width="1" opacity="0.3"/>
          <circle cx="20" cy="20" r="12" stroke="#00f5ff" stroke-width="1" opacity="0.5"/>
          <path d="M14 20 Q17 14 20 20 Q23 26 26 20" stroke="#00f5ff" stroke-width="1.5" fill="none" stroke-linecap="round"/>
          <circle cx="20" cy="20" r="2.5" fill="#00f5ff"/>
          <circle cx="20" cy="8" r="1.5" fill="#00f5ff" opacity="0.6"/>
          <circle cx="20" cy="32" r="1.5" fill="#00f5ff" opacity="0.6"/>
          <circle cx="8" cy="20" r="1.5" fill="#00f5ff" opacity="0.6"/>
          <circle cx="32" cy="20" r="1.5" fill="#00f5ff" opacity="0.6"/>
        </svg>
      </div>
      <div>
        <div class="logo-text">NEUROHOME</div>
        <div class="logo-sub">BRAINWAVE INTERFACE v4.2</div>
      </div>
    </div>

    <div class="header-center">
      <div class="brain-status">
        <div class="brain-dot"></div>
        <div class="brain-label">BCI CONNECTED</div>
      </div>
      <div class="signal-bars">
        <div class="signal-bar"></div>
        <div class="signal-bar"></div>
        <div class="signal-bar"></div>
        <div class="signal-bar"></div>
        <div class="signal-bar"></div>
      </div>
      <div style="font-family:'Share Tech Mono',monospace;font-size:10px;color:var(--text-dim);letter-spacing:1px">SIGNAL 94%</div>
    </div>

    <div class="header-right">
      <div>
        <div class="time-display" id="clock">--:--:--</div>
        <div class="date-display" id="dateDisp">---</div>
      </div>
      <div class="avatar">NL</div>
    </div>
  </header>

  <main>
    <!-- LEFT -->
    <div class="left-col">

      <div class="panel brainwave-panel">
        <div class="panel-header">
          <div class="panel-title">Brainwave Feed</div>
          <div class="panel-badge">LIVE</div>
        </div>
        <div class="brainwave-canvas-wrap">
          <canvas id="waveCanvas" height="80"></canvas>
        </div>
        <div class="brain-states">
          <div class="brain-state-row">
            <div class="state-label">ALPHA</div>
            <div class="state-bar-track"><div class="state-bar-fill" style="width:72%;background:linear-gradient(90deg,#00f5ff,#0088ff)"></div></div>
            <div class="state-value" style="color:#00f5ff">72%</div>
          </div>
          <div class="brain-state-row">
            <div class="state-label">BETA</div>
            <div class="state-bar-track"><div class="state-bar-fill" style="width:45%;background:linear-gradient(90deg,#8b5cf6,#a78bfa)"></div></div>
            <div class="state-value" style="color:#8b5cf6">45%</div>
          </div>
          <div class="brain-state-row">
            <div class="state-label">THETA</div>
            <div class="state-bar-track"><div class="state-bar-fill" style="width:28%;background:linear-gradient(90deg,#00ff88,#00cc66)"></div></div>
            <div class="state-value" style="color:#00ff88">28%</div>
          </div>
          <div class="brain-state-row">
            <div class="state-label">DELTA</div>
            <div class="state-bar-track"><div class="state-bar-fill" style="width:15%;background:linear-gradient(90deg,#ffaa00,#ff7700)"></div></div>
            <div class="state-value" style="color:#ffaa00">15%</div>
          </div>
          <div class="brain-state-row">
            <div class="state-label">GAMMA</div>
            <div class="state-bar-track"><div class="state-bar-fill" style="width:60%;background:linear-gradient(90deg,#ff4466,#ff2244)"></div></div>
            <div class="state-value" style="color:#ff4466">60%</div>
          </div>
        </div>
      </div>

      <div class="panel">
        <div class="panel-header">
          <div class="panel-title">Focus Index</div>
          <div class="panel-badge">79%</div>
        </div>
        <div class="focus-meter">
          <div class="focus-ring-wrap">
            <div class="focus-ring-container">
              <svg viewBox="0 0 120 120">
                <defs>
                  <linearGradient id="focusGrad" x1="0%" y1="0%" x2="100%" y2="0%">
                    <stop offset="0%" stop-color="#0088ff"/>
                    <stop offset="100%" stop-color="#00f5ff"/>
                  </linearGradient>
                </defs>
                <circle class="focus-ring-bg" cx="60" cy="60" r="54"/>
                <circle class="focus-ring-fill" cx="60" cy="60" r="54"/>
              </svg>
              <div class="focus-center">
                <div class="focus-pct" id="focusPct">79</div>
                <div class="focus-label">FOCUS</div>
              </div>
            </div>
            <div class="mood-tags">
              <div class="mood-tag active">CALM</div>
              <div class="mood-tag active">FOCUSED</div>
              <div class="mood-tag inactive">STRESSED</div>
              <div class="mood-tag inactive">DROWSY</div>
            </div>
          </div>
        </div>
      </div>

      <div class="panel thought-stream">
        <div class="panel-header">
          <div class="panel-title">Decoded Intent</div>
          <div class="panel-badge">AI</div>
        </div>
        <div class="thoughts">
          <div class="thought-item">
            <div class="thought-strength">92%</div>
            <div class="thought-text">Wants to <em>dim living room</em> lights</div>
          </div>
          <div class="thought-item">
            <div class="thought-strength">78%</div>
            <div class="thought-text"><em>Lower temperature</em> in bedroom</div>
          </div>
          <div class="thought-item">
            <div class="thought-strength">61%</div>
            <div class="thought-text">Intent to <em>play music</em> detected</div>
          </div>
          <div class="thought-item">
            <div class="thought-strength">44%</div>
            <div class="thought-text">Possible <em>sleep mode</em> transition</div>
          </div>
        </div>
      </div>

    </div>

    <!-- CENTER -->
    <div class="center-col">

      <div class="panel floor-plan-panel">
        <div class="panel-header">
          <div class="panel-title">Home Layout — Neural Overlay</div>
          <div class="panel-badge">LIVE MAP</div>
        </div>
        <div class="alert-bar">
          <div class="alert-dot"></div>
          <div class="alert-text">NEURAL COMMAND DETECTED — DIMMING LIVING ROOM TO 40%</div>
          <div class="alert-tag">AUTO-EXEC</div>
        </div>
        <div class="floor-plan-wrap">
          <div class="floor-plan">
            <div class="room room-living active">
              <div class="room-icon">🛋️</div>
              <div class="room-name">Living Room</div>
              <div class="room-devices">
                <div class="dev-dot on"></div>
                <div class="dev-dot on"></div>
                <div class="dev-dot on"></div>
                <div class="dev-dot off"></div>
              </div>
              <div class="room-temp">22°C</div>
            </div>
            <div class="room room-kitchen">
              <div class="room-icon">🍳</div>
              <div class="room-name">Kitchen</div>
              <div class="room-devices">
                <div class="dev-dot on"></div>
                <div class="dev-dot off"></div>
                <div class="dev-dot on"></div>
              </div>
              <div class="room-temp">23°C</div>
            </div>
            <div class="room room-bedroom">
              <div class="room-icon">🛏️</div>
              <div class="room-name">Bedroom</div>
              <div class="room-devices">
                <div class="dev-dot on"></div>
                <div class="dev-dot on"></div>
                <div class="dev-dot off"></div>
              </div>
              <div class="room-temp">20°C</div>
            </div>
            <div class="room room-bathroom">
              <div class="room-icon">🚿</div>
              <div class="room-name">Bath</div>
              <div class="room-devices">
                <div class="dev-dot on"></div>
                <div class="dev-dot off"></div>
              </div>
              <div class="room-temp">24°C</div>
            </div>
            <div class="room room-study">
              <div class="room-icon">💻</div>
              <div class="room-name">Study</div>
              <div class="room-devices">
                <div class="dev-dot on"></div>
                <div class="dev-dot on"></div>
                <div class="dev-dot on"></div>
              </div>
              <div class="room-temp">21°C</div>
            </div>
            <div class="room room-garage">
              <div class="room-icon">🚗</div>
              <div class="room-name">Garage</div>
              <div class="room-devices">
                <div class="dev-dot off"></div>
                <div class="dev-dot off"></div>
                <div class="dev-dot on"></div>
              </div>
              <div class="room-temp">18°C</div>
            </div>
          </div>
        </div>
      </div>

      <div class="panel command-feed">
        <div class="panel-header">
          <div class="panel-title">Neural Command Log</div>
          <div class="panel-badge">STREAM</div>
        </div>
        <div class="commands-list" id="cmdList">
          <div class="command-item">
            <div class="cmd-time">14:22:08</div>
            <div class="cmd-icon">💡</div>
            <div class="cmd-text">Dimmed <span>Living Room</span> lights to 40%</div>
            <div class="cmd-confidence high">92%</div>
          </div>
          <div class="command-item">
            <div class="cmd-time">14:20:55</div>
            <div class="cmd-icon">🌡️</div>
            <div class="cmd-text">Set <span>Bedroom</span> thermostat to 20°C</div>
            <div class="cmd-confidence high">88%</div>
          </div>
          <div class="command-item">
            <div class="cmd-time">14:18:30</div>
            <div class="cmd-icon">🎵</div>
            <div class="cmd-text">Played ambient music in <span>Study</span></div>
            <div class="cmd-confidence med">74%</div>
          </div>
          <div class="command-item">
            <div class="cmd-time">14:15:12</div>
            <div class="cmd-icon">🔒</div>
            <div class="cmd-text">Locked <span>Front Door</span> automatically</div>
            <div class="cmd-confidence high">97%</div>
          </div>
          <div class="command-item">
            <div class="cmd-time">14:10:44</div>
            <div class="cmd-icon">☕</div>
            <div class="cmd-text">Started <span>Coffee Maker</span> in Kitchen</div>
            <div class="cmd-confidence med">71%</div>
          </div>
        </div>
      </div>

      <div class="panel">
        <div class="panel-header">
          <div class="panel-title">Quick Controls</div>
          <div class="panel-badge">MANUAL</div>
        </div>
        <div class="controls-grid">
          <div class="ctrl-btn active" onclick="this.classList.toggle('active')">
            <div class="ctrl-icon">💡</div>
            <div class="ctrl-name">Lights</div>
          </div>
          <div class="ctrl-btn" onclick="this.classList.toggle('active')">
            <div class="ctrl-icon">❄️</div>
            <div class="ctrl-name">HVAC</div>
          </div>
          <div class="ctrl-btn active" onclick="this.classList.toggle('active')">
            <div class="ctrl-icon">🔒</div>
            <div class="ctrl-name">Locks</div>
          </div>
          <div class="ctrl-btn" onclick="this.classList.toggle('active')">
            <div class="ctrl-icon">🎵</div>
            <div class="ctrl-name">Audio</div>
          </div>
          <div class="ctrl-btn active" onclick="this.classList.toggle('active')">
            <div class="ctrl-icon">📷</div>
            <div class="ctrl-name">Cameras</div>
          </div>
          <div class="ctrl-btn" onclick="this.classList.toggle('active')">
            <div class="ctrl-icon">🌱</div>
            <div class="ctrl-name">Garden</div>
          </div>
          <div class="ctrl-btn" onclick="this.classList.toggle('active')">
            <div class="ctrl-icon">🚗</div>
            <div class="ctrl-name">Garage</div>
          </div>
          <div class="ctrl-btn active" onclick="this.classList.toggle('active')">
            <div class="ctrl-icon">⚡</div>
            <div class="ctrl-name">Solar</div>
          </div>
        </div>
      </div>
    </div>

    <!-- RIGHT -->
    <div class="right-col">

      <div class="panel">
        <div class="panel-header">
          <div class="panel-title">Environment</div>
          <div class="panel-badge">SENSORS</div>
        </div>
        <div class="env-stats">
          <div class="env-row">
            <div class="env-icon">🌡️</div>
            <div class="env-info">
              <div class="env-name">Temperature</div>
              <div class="env-val">22.4<span> °C</span></div>
            </div>
            <div class="env-micro ok">OPTIMAL</div>
          </div>
          <div class="env-row">
            <div class="env-icon">💧</div>
            <div class="env-info">
              <div class="env-name">Humidity</div>
              <div class="env-val">58<span> %</span></div>
            </div>
            <div class="env-micro ok">GOOD</div>
          </div>
          <div class="env-row">
            <div class="env-icon">🌬️</div>
            <div class="env-info">
              <div class="env-name">Air Quality</div>
              <div class="env-val">AQI <span>32</span></div>
            </div>
            <div class="env-micro ok">CLEAN</div>
          </div>
          <div class="env-row">
            <div class="env-icon">🔊</div>
            <div class="env-info">
              <div class="env-name">Noise</div>
              <div class="env-val">34<span> dB</span></div>
            </div>
            <div class="env-micro ok">QUIET</div>
          </div>
          <div class="env-row">
            <div class="env-icon">☀️</div>
            <div class="env-info">
              <div class="env-name">Luminance</div>
              <div class="env-val">420<span> lux</span></div>
            </div>
            <div class="env-micro warn">BRIGHT</div>
          </div>
          <div class="env-row">
            <div class="env-icon">🛡️</div>
            <div class="env-info">
              <div class="env-name">EMF Level</div>
              <div class="env-val">0.8<span> mG</span></div>
            </div>
            <div class="env-micro ok">SAFE</div>
          </div>
        </div>
      </div>

      <div class="panel energy-panel">
        <div class="panel-header">
          <div class="panel-title">Energy Usage</div>
          <div class="panel-badge">REALTIME</div>
        </div>
        <div class="energy-wrap">
          <div class="energy-arc">
            <svg viewBox="0 0 160 160">
              <defs>
                <linearGradient id="energyGrad" x1="0%" y1="0%" x2="100%" y2="0%">
                  <stop offset="0%" stop-color="#ff7700"/>
                  <stop offset="100%" stop-color="#ffaa00"/>
                </linearGradient>
              </defs>
              <path d="M 10 130 A 70 70 0 1 1 150 130" class="energy-arc-bg" stroke-linecap="round"/>
              <path d="M 10 130 A 70 70 0 1 1 150 130" class="energy-arc-fill" stroke-linecap="round"/>
            </svg>
            <div class="energy-center">
              <div class="energy-kw">3.2</div>
              <div class="energy-sub">kW LIVE</div>
            </div>
          </div>
          <div class="energy-breakdown" style="padding-top:8px">
            <div class="e-row">
              <div class="e-name"><div class="e-dot" style="background:#00f5ff"></div>Lighting</div>
              <div class="e-val">0.6 kW</div>
            </div>
            <div class="e-row">
              <div class="e-name"><div class="e-dot" style="background:#8b5cf6"></div>HVAC</div>
              <div class="e-val">1.4 kW</div>
            </div>
            <div class="e-row">
              <div class="e-name"><div class="e-dot" style="background:#00ff88"></div>Appliances</div>
              <div class="e-val">0.8 kW</div>
            </div>
            <div class="e-row">
              <div class="e-name"><div class="e-dot" style="background:#ffaa00"></div>BCI System</div>
              <div class="e-val">0.4 kW</div>
            </div>
          </div>
        </div>
      </div>

      <div class="panel">
        <div class="panel-header">
          <div class="panel-title">Scene Presets</div>
          <div class="panel-badge">NEURAL</div>
        </div>
        <div class="scenes-grid">
          <div class="scene-btn on" onclick="this.classList.toggle('on')">
            <span class="scene-emoji">🌙</span>
            <div class="scene-name">Evening</div>
          </div>
          <div class="scene-btn" onclick="this.classList.toggle('on')">
            <span class="scene-emoji">⚡</span>
            <div class="scene-name">Focus</div>
          </div>
          <div class="scene-btn" onclick="this.classList.toggle('on')">
            <span class="scene-emoji">🎉</span>
            <div class="scene-name">Party</div>
          </div>
          <div class="scene-btn" onclick="this.classList.toggle('on')">
            <span class="scene-emoji">😴</span>
            <div class="scene-name">Sleep</div>
          </div>
          <div class="scene-btn" onclick="this.classList.toggle('on')">
            <span class="scene-emoji">🧘</span>
            <div class="scene-name">Relax</div>
          </div>
          <div class="scene-btn" onclick="this.classList.toggle('on')">
            <span class="scene-emoji">☀️</span>
            <div class="scene-name">Morning</div>
          </div>
        </div>
      </div>

    </div>
  </main>
</div>

<script>
// ========================
// CURSOR
// ========================
const cursor = document.getElementById('cursor');
const ring = document.getElementById('cursorRing');
let mx = 0, my = 0, rx = 0, ry = 0;
document.addEventListener('mousemove', e => {
  mx = e.clientX; my = e.clientY;
  cursor.style.left = mx + 'px';
  cursor.style.top = my + 'px';
});
function animRing() {
  rx += (mx - rx) * 0.12;
  ry += (my - ry) * 0.12;
  ring.style.left = rx + 'px';
  ring.style.top = ry + 'px';
  requestAnimationFrame(animRing);
}
animRing();

// ========================
// CLOCK
// ========================
function updateClock() {
  const now = new Date();
  const t = now.toTimeString().split(' ')[0];
  const d = now.toLocaleDateString('en-US', { weekday: 'short', month: 'short', day: 'numeric', year: 'numeric' });
  document.getElementById('clock').textContent = t;
  document.getElementById('dateDisp').textContent = d.toUpperCase();
}
setInterval(updateClock, 1000);
updateClock();

// ========================
// NEURAL BACKGROUND CANVAS
// ========================
const bgCanvas = document.getElementById('neuralCanvas');
const bgCtx = bgCanvas.getContext('2d');
let W, H;
function resizeBg() {
  W = bgCanvas.width = window.innerWidth;
  H = bgCanvas.height = window.innerHeight;
}
resizeBg();
window.addEventListener('resize', resizeBg);

const nodes = Array.from({ length: 60 }, () => ({
  x: Math.random() * W, y: Math.random() * H,
  vx: (Math.random() - 0.5) * 0.3, vy: (Math.random() - 0.5) * 0.3,
  r: Math.random() * 1.5 + 0.5
}));

function drawNeural() {
  bgCtx.clearRect(0, 0, W, H);
  nodes.forEach(n => {
    n.x += n.vx; n.y += n.vy;
    if (n.x < 0 || n.x > W) n.vx *= -1;
    if (n.y < 0 || n.y > H) n.vy *= -1;
  });
  nodes.forEach((a, i) => {
    nodes.forEach((b, j) => {
      if (j <= i) return;
      const dx = a.x - b.x, dy = a.y - b.y;
      const dist = Math.sqrt(dx * dx + dy * dy);
      if (dist < 160) {
        bgCtx.beginPath();
        bgCtx.moveTo(a.x, a.y);
        bgCtx.lineTo(b.x, b.y);
        bgCtx.strokeStyle = `rgba(0,245,255,${0.08 * (1 - dist / 160)})`;
        bgCtx.lineWidth = 0.5;
        bgCtx.stroke();
      }
    });
  });
  nodes.forEach(n => {
    bgCtx.beginPath();
    bgCtx.arc(n.x, n.y, n.r, 0, Math.PI * 2);
    bgCtx.fillStyle = 'rgba(0,245,255,0.35)';
    bgCtx.fill();
  });
  requestAnimationFrame(drawNeural);
}
drawNeural();

// ========================
// BRAINWAVE CANVAS
// ========================
const waveCanvas = document.getElementById('waveCanvas');
const wCtx = waveCanvas.getContext('2d');
let wt = 0;

function drawWave() {
  const w = waveCanvas.parentElement.clientWidth - 36;
  waveCanvas.width = w;
  waveCanvas.height = 80;
  wCtx.clearRect(0, 0, w, 80);

  // Multi-layer wave
  const waves = [
    { amp: 15, freq: 0.04, speed: 0.05, color: '#00f5ff', opacity: 0.8, offset: 0 },
    { amp: 8, freq: 0.08, speed: 0.09, color: '#8b5cf6', opacity: 0.5, offset: 1 },
    { amp: 5, freq: 0.12, speed: 0.15, color: '#00ff88', opacity: 0.4, offset: 2 },
  ];

  waves.forEach(wave => {
    wCtx.beginPath();
    wCtx.shadowBlur = 8;
    wCtx.shadowColor = wave.color;
    for (let x = 0; x < w; x++) {
      const y = 40 + wave.amp * Math.sin((x * wave.freq) + (wt * wave.speed) + wave.offset)
              + (wave.amp * 0.5) * Math.sin((x * wave.freq * 2.3) + (wt * wave.speed * 1.5) + wave.offset);
      x === 0 ? wCtx.moveTo(x, y) : wCtx.lineTo(x, y);
    }
    wCtx.strokeStyle = wave.color;
    wCtx.globalAlpha = wave.opacity;
    wCtx.lineWidth = 1.5;
    wCtx.stroke();
    wCtx.globalAlpha = 1;
    wCtx.shadowBlur = 0;
  });

  wt++;
  requestAnimationFrame(drawWave);
}
drawWave();

// ========================
// ANIMATED FOCUS RING
// ========================
let focusVal = 79;
const focusFill = document.querySelector('.focus-ring-fill');
const focusPct = document.getElementById('focusPct');
function updateFocus() {
  focusVal += (Math.random() - 0.5) * 3;
  focusVal = Math.max(45, Math.min(98, focusVal));
  const circ = 339;
  const offset = circ - (focusVal / 100) * circ;
  focusFill.style.strokeDashoffset = offset;
  focusPct.textContent = Math.round(focusVal);
}
setInterval(updateFocus, 2500);

// ========================
// COMMAND LOG FEED
// ========================
const commandTemplates = [
  { icon: '💡', text: 'Adjusted <span>Study</span> brightness to 65%', conf: 'high', pct: '87%' },
  { icon: '🌡️', text: 'Increased <span>Living Room</span> temp by 1°C', conf: 'high', pct: '91%' },
  { icon: '🔒', text: 'Unlocked <span>Back Door</span>', conf: 'med', pct: '73%' },
  { icon: '🎵', text: 'Changed playlist in <span>Living Room</span>', conf: 'med', pct: '69%' },
  { icon: '📷', text: 'Activated exterior <span>cameras</span>', conf: 'high', pct: '95%' },
  { icon: '☕', text: 'Pre-heated <span>Oven</span> to 180°C', conf: 'med', pct: '77%' },
  { icon: '💤', text: 'Initiated <span>Sleep Mode</span> sequence', conf: 'high', pct: '88%' },
];

function addCommand() {
  const t = commandTemplates[Math.floor(Math.random() * commandTemplates.length)];
  const now = new Date();
  const ts = now.toTimeString().split(' ')[0];
  const list = document.getElementById('cmdList');
  const item = document.createElement('div');
  item.className = 'command-item';
  item.innerHTML = `
    <div class="cmd-time">${ts}</div>
    <div class="cmd-icon">${t.icon}</div>
    <div class="cmd-text">${t.text}</div>
    <div class="cmd-confidence ${t.conf}">${t.pct}</div>
  `;
  list.insertBefore(item, list.firstChild);
  if (list.children.length > 6) list.removeChild(list.lastChild);
}
setInterval(addCommand, 5000);

// ========================
// ANIMATE STATE BARS
// ========================
function animateBars() {
  const bars = document.querySelectorAll('.state-bar-fill');
  const vals = document.querySelectorAll('.state-value');
  const deltas = [72, 45, 28, 15, 60];
  bars.forEach((bar, i) => {
    let v = deltas[i] + (Math.random() - 0.5) * 12;
    v = Math.max(5, Math.min(95, v));
    bar.style.width = v + '%';
    vals[i].textContent = Math.round(v) + '%';
    deltas[i] = v;
  });
}
setInterval(animateBars, 2000);

// ========================
// ROOM CLICK
// ========================
document.querySelectorAll('.room').forEach(r => {
  r.addEventListener('click', () => {
    document.querySelectorAll('.room').forEach(x => x.classList.remove('active'));
    r.classList.add('active');
  });
});
</script>
</body>
</html>
