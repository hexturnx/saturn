<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Python Universe — Мир Кодинга</title>
<link href="https://fonts.googleapis.com/css2?family=Space+Mono:wght@400;700&family=Unbounded:wght@300;700;900&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #050810;
    --surface: #0d1117;
    --accent: #00ff88;
    --accent2: #7c3aed;
    --accent3: #f59e0b;
    --text: #e2e8f0;
    --muted: #64748b;
    --border: rgba(0,255,136,0.15);
    --glow: 0 0 40px rgba(0,255,136,0.3);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Space Mono', monospace;
    overflow-x: hidden;
    cursor: none;
  }

  /* CUSTOM CURSOR */
  .cursor {
    position: fixed;
    width: 12px; height: 12px;
    background: var(--accent);
    border-radius: 50%;
    pointer-events: none;
    z-index: 9999;
    transition: transform 0.1s ease;
    mix-blend-mode: difference;
  }
  .cursor-trail {
    position: fixed;
    width: 36px; height: 36px;
    border: 1px solid var(--accent);
    border-radius: 50%;
    pointer-events: none;
    z-index: 9998;
    transition: left 0.12s ease, top 0.12s ease, transform 0.3s ease;
    opacity: 0.5;
  }

  /* CANVAS BACKGROUND */
  #matrix-canvas {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    z-index: 0;
    opacity: 0.06;
  }

  /* NAV */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1.2rem 3rem;
    background: rgba(5,8,16,0.8);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid var(--border);
  }

  .nav-logo {
    font-family: 'Unbounded', sans-serif;
    font-weight: 900;
    font-size: 1.1rem;
    color: var(--accent);
    letter-spacing: 0.1em;
    text-shadow: var(--glow);
  }

  .nav-links { display: flex; gap: 2rem; }
  .nav-links a {
    color: var(--muted);
    text-decoration: none;
    font-size: 0.75rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    transition: color 0.3s;
  }
  .nav-links a:hover { color: var(--accent); }

  /* HERO */
  .hero {
    position: relative;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: flex-start;
    padding: 8rem 10vw 4rem;
    z-index: 1;
    overflow: hidden;
  }

  .hero-badge {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    background: rgba(0,255,136,0.08);
    border: 1px solid var(--border);
    border-radius: 2px;
    padding: 0.4rem 1rem;
    font-size: 0.7rem;
    letter-spacing: 0.2em;
    color: var(--accent);
    text-transform: uppercase;
    margin-bottom: 2rem;
    opacity: 0;
    animation: fadeUp 0.8s 0.2s forwards;
  }

  .badge-dot {
    width: 6px; height: 6px;
    background: var(--accent);
    border-radius: 50%;
    animation: pulse 1.5s infinite;
  }

  @keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.4; transform: scale(0.7); }
  }

  .hero-title {
    font-family: 'Unbounded', sans-serif;
    font-weight: 900;
    font-size: clamp(3rem, 9vw, 8rem);
    line-height: 0.95;
    letter-spacing: -0.02em;
    margin-bottom: 1.5rem;
    opacity: 0;
    animation: fadeUp 0.9s 0.4s forwards;
  }

  .title-green { color: var(--accent); text-shadow: 0 0 60px rgba(0,255,136,0.5); }
  .title-purple { color: var(--accent2); }

  .hero-sub {
    max-width: 560px;
    font-size: 0.95rem;
    line-height: 1.8;
    color: var(--muted);
    margin-bottom: 3rem;
    opacity: 0;
    animation: fadeUp 0.9s 0.6s forwards;
  }

  .hero-cta {
    display: flex;
    gap: 1rem;
    flex-wrap: wrap;
    opacity: 0;
    animation: fadeUp 0.9s 0.8s forwards;
  }

  .btn-primary {
    display: inline-flex;
    align-items: center;
    gap: 0.6rem;
    background: var(--accent);
    color: #000;
    font-family: 'Space Mono', monospace;
    font-weight: 700;
    font-size: 0.8rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 1rem 2rem;
    border: none;
    cursor: pointer;
    text-decoration: none;
    clip-path: polygon(0 0, calc(100% - 12px) 0, 100% 12px, 100% 100%, 12px 100%, 0 calc(100% - 12px));
    transition: all 0.3s;
  }
  .btn-primary:hover {
    background: #fff;
    box-shadow: 0 0 40px rgba(0,255,136,0.6);
    transform: translateY(-2px);
  }

  .btn-secondary {
    display: inline-flex;
    align-items: center;
    gap: 0.6rem;
    background: transparent;
    color: var(--text);
    font-family: 'Space Mono', monospace;
    font-size: 0.8rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 1rem 2rem;
    border: 1px solid var(--border);
    cursor: pointer;
    text-decoration: none;
    transition: all 0.3s;
  }
  .btn-secondary:hover {
    border-color: var(--accent);
    color: var(--accent);
    background: rgba(0,255,136,0.05);
  }

  /* FLOATING CODE SNIPPETS */
  .code-float {
    position: absolute;
    right: 5vw;
    top: 50%;
    transform: translateY(-50%);
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 4px;
    padding: 1.5rem;
    font-size: 0.72rem;
    line-height: 1.8;
    width: min(400px, 38vw);
    opacity: 0;
    animation: slideLeft 1s 1s forwards;
    box-shadow: 0 30px 80px rgba(0,0,0,0.5), inset 0 1px 0 rgba(255,255,255,0.05);
  }

  .code-bar {
    display: flex;
    gap: 6px;
    margin-bottom: 1rem;
    padding-bottom: 0.8rem;
    border-bottom: 1px solid var(--border);
  }
  .dot-r { width: 10px; height: 10px; border-radius: 50%; background: #ff5f57; }
  .dot-y { width: 10px; height: 10px; border-radius: 50%; background: #febc2e; }
  .dot-g { width: 10px; height: 10px; border-radius: 50%; background: var(--accent); }

  .kw { color: #c678dd; }
  .fn { color: #61afef; }
  .str { color: #98c379; }
  .num { color: #d19a66; }
  .cm { color: #5c6370; font-style: italic; }
  .op { color: var(--accent); }

  /* TYPING cursor */
  .type-cursor::after {
    content: '|';
    color: var(--accent);
    animation: blink 0.8s infinite;
  }
  @keyframes blink { 0%,100%{opacity:1} 50%{opacity:0} }

  /* STATS STRIP */
  .stats-strip {
    position: relative;
    z-index: 1;
    background: var(--surface);
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
    padding: 2.5rem 10vw;
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 2rem;
    opacity: 0;
    animation: fadeIn 1s 1.5s forwards;
  }

  .stat {
    display: flex;
    flex-direction: column;
    gap: 0.4rem;
    border-left: 1px solid var(--border);
    padding-left: 1.5rem;
  }
  .stat-num {
    font-family: 'Unbounded', sans-serif;
    font-size: 2.2rem;
    font-weight: 900;
    color: var(--accent);
    line-height: 1;
  }
  .stat-label { font-size: 0.7rem; color: var(--muted); letter-spacing: 0.1em; text-transform: uppercase; }

  /* SECTIONS */
  section { position: relative; z-index: 1; }

  .section-tag {
    display: inline-block;
    font-size: 0.65rem;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--accent);
    margin-bottom: 1rem;
    padding: 0.3rem 0.8rem;
    border: 1px solid var(--border);
  }

  .section-title {
    font-family: 'Unbounded', sans-serif;
    font-weight: 700;
    font-size: clamp(1.8rem, 4vw, 3.5rem);
    line-height: 1.1;
    margin-bottom: 1.5rem;
  }

  /* FEATURES */
  .features {
    padding: 8rem 10vw;
  }

  .features-header {
    max-width: 600px;
    margin-bottom: 5rem;
  }

  .features-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5px;
  }

  .feat-card {
    background: var(--surface);
    padding: 2.5rem;
    border: 1px solid var(--border);
    position: relative;
    overflow: hidden;
    transition: all 0.4s cubic-bezier(0.23, 1, 0.32, 1);
    opacity: 0;
    transform: translateY(30px);
  }

  .feat-card.visible {
    opacity: 1;
    transform: translateY(0);
  }

  .feat-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, var(--accent), var(--accent2));
    transform: scaleX(0);
    transform-origin: left;
    transition: transform 0.4s;
  }
  .feat-card:hover::before { transform: scaleX(1); }

  .feat-card::after {
    content: '';
    position: absolute;
    bottom: -50%;
    right: -30%;
    width: 200px;
    height: 200px;
    background: radial-gradient(circle, rgba(0,255,136,0.06), transparent 70%);
    border-radius: 50%;
    transition: all 0.5s;
    pointer-events: none;
  }
  .feat-card:hover::after {
    bottom: -20%;
    right: -10%;
    transform: scale(1.4);
  }

  .feat-icon {
    font-size: 2rem;
    margin-bottom: 1.5rem;
    display: block;
    filter: drop-shadow(0 0 12px rgba(0,255,136,0.4));
  }

  .feat-title {
    font-family: 'Unbounded', sans-serif;
    font-size: 1rem;
    font-weight: 700;
    margin-bottom: 0.8rem;
    color: var(--text);
  }
  .feat-desc { font-size: 0.78rem; color: var(--muted); line-height: 1.8; }

  /* USE CASES */
  .use-cases {
    padding: 8rem 10vw;
    background: linear-gradient(180deg, var(--bg), rgba(124,58,237,0.05), var(--bg));
  }

  .tabs {
    display: flex;
    gap: 0;
    border-bottom: 1px solid var(--border);
    margin-bottom: 4rem;
    flex-wrap: wrap;
  }

  .tab-btn {
    background: none;
    border: none;
    color: var(--muted);
    font-family: 'Space Mono', monospace;
    font-size: 0.72rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 1rem 1.8rem;
    cursor: pointer;
    border-bottom: 2px solid transparent;
    margin-bottom: -1px;
    transition: all 0.3s;
  }
  .tab-btn.active, .tab-btn:hover {
    color: var(--accent);
    border-bottom-color: var(--accent);
  }

  .tab-content { display: none; }
  .tab-content.active { display: grid; grid-template-columns: 1fr 1fr; gap: 4rem; align-items: center; }

  .case-info h3 {
    font-family: 'Unbounded', sans-serif;
    font-size: 1.8rem;
    font-weight: 700;
    margin-bottom: 1rem;
  }
  .case-info p { font-size: 0.85rem; color: var(--muted); line-height: 1.9; margin-bottom: 2rem; }

  .case-tags { display: flex; gap: 0.5rem; flex-wrap: wrap; }
  .case-tag {
    font-size: 0.65rem;
    padding: 0.3rem 0.8rem;
    background: rgba(0,255,136,0.08);
    border: 1px solid var(--border);
    color: var(--accent);
    letter-spacing: 0.1em;
    text-transform: uppercase;
  }

  .case-code {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 4px;
    padding: 2rem;
    font-size: 0.72rem;
    line-height: 2;
    position: relative;
    overflow: hidden;
  }

  .case-code::before {
    content: attr(data-lang);
    position: absolute;
    top: 0.8rem;
    right: 1rem;
    font-size: 0.6rem;
    color: var(--muted);
    text-transform: uppercase;
    letter-spacing: 0.15em;
  }

  /* TIMELINE */
  .roadmap {
    padding: 8rem 10vw;
    background: var(--surface);
  }

  .timeline {
    position: relative;
    margin-top: 4rem;
    padding-left: 3rem;
  }

  .timeline::before {
    content: '';
    position: absolute;
    left: 0;
    top: 0; bottom: 0;
    width: 1px;
    background: linear-gradient(180deg, var(--accent), var(--accent2), transparent);
  }

  .timeline-item {
    position: relative;
    padding-bottom: 4rem;
    opacity: 0;
    transform: translateX(-20px);
    transition: all 0.6s ease;
  }
  .timeline-item.visible { opacity: 1; transform: translateX(0); }

  .timeline-dot {
    position: absolute;
    left: -3.4rem;
    top: 4px;
    width: 14px; height: 14px;
    background: var(--accent);
    border: 2px solid var(--bg);
    border-radius: 50%;
    box-shadow: 0 0 20px rgba(0,255,136,0.5);
  }

  .timeline-num {
    font-size: 0.65rem;
    color: var(--accent);
    letter-spacing: 0.2em;
    margin-bottom: 0.5rem;
    text-transform: uppercase;
  }

  .timeline-title {
    font-family: 'Unbounded', sans-serif;
    font-size: 1.3rem;
    font-weight: 700;
    margin-bottom: 0.8rem;
  }
  .timeline-desc { font-size: 0.8rem; color: var(--muted); line-height: 1.8; max-width: 500px; }

  /* TERMINAL SECTION */
  .terminal-section {
    padding: 8rem 10vw;
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
  }

  .terminal-window {
    width: 100%;
    max-width: 700px;
    background: #000;
    border: 1px solid var(--border);
    border-radius: 6px;
    overflow: hidden;
    margin-top: 3rem;
    box-shadow: 0 40px 100px rgba(0,0,0,0.6), 0 0 60px rgba(0,255,136,0.1);
  }

  .terminal-header {
    background: #1a1a1a;
    padding: 0.8rem 1rem;
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }

  .terminal-body {
    padding: 1.5rem;
    font-size: 0.8rem;
    line-height: 2;
    text-align: left;
    min-height: 200px;
  }

  .t-prompt { color: var(--accent); }
  .t-output { color: #a0a0a0; }
  .t-success { color: var(--accent); }
  .t-error { color: #ef4444; }

  /* CTA SECTION */
  .cta-section {
    padding: 10rem 10vw;
    text-align: center;
    position: relative;
    overflow: hidden;
  }

  .cta-section::before {
    content: '';
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 600px; height: 600px;
    background: radial-gradient(circle, rgba(124,58,237,0.15), transparent 70%);
    pointer-events: none;
  }

  .cta-section .section-title { font-size: clamp(2.5rem, 6vw, 5rem); }

  .cta-section p { font-size: 0.9rem; color: var(--muted); margin-bottom: 3rem; }

  /* FOOTER */
  footer {
    border-top: 1px solid var(--border);
    padding: 3rem 10vw;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: relative;
    z-index: 1;
    flex-wrap: wrap;
    gap: 1rem;
  }

  footer p { font-size: 0.72rem; color: var(--muted); }
  .footer-logo {
    font-family: 'Unbounded', sans-serif;
    font-weight: 900;
    font-size: 0.9rem;
    color: var(--accent);
  }

  /* ANIMATIONS */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
  }
  @keyframes slideLeft {
    from { opacity: 0; transform: translateY(-50%) translateX(40px); }
    to { opacity: 1; transform: translateY(-50%) translateX(0); }
  }

  /* SCROLLBAR */
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--accent); border-radius: 2px; }

  @media (max-width: 900px) {
    nav { padding: 1rem 1.5rem; }
    .nav-links { display: none; }
    .hero { padding: 7rem 6vw 4rem; }
    .code-float { display: none; }
    .stats-strip { grid-template-columns: repeat(2, 1fr); padding: 2rem 6vw; }
    .features, .use-cases, .roadmap, .terminal-section, .cta-section { padding: 5rem 6vw; }
    .tab-content.active { grid-template-columns: 1fr; }
    footer { padding: 2rem 6vw; }
  }
</style>
</head>
<body>

<canvas id="matrix-canvas"></canvas>
<div class="cursor" id="cursor"></div>
<div class="cursor-trail" id="trail"></div>

<!-- NAV -->
<nav>
  <div class="nav-logo">PYTHON.DEV</div>
  <div class="nav-links">
    <a href="#features">Возможности</a>
    <a href="#cases">Применение</a>
    <a href="#roadmap">Путь</a>
    <a href="#start">Начать</a>
  </div>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-badge">
    <span class="badge-dot"></span>
    Версия 3.12 — Актуально
  </div>
  <h1 class="hero-title">
    <span class="title-green">PYTHON</span><br>
    <span class="title-purple">КОДИНГ</span><br>
    БЕЗ ГРАНИЦ
  </h1>
  <p class="hero-sub">
    Один язык — бесконечные возможности. Веб-приложения, нейросети, автоматизация,
    игры и наука о данных. Python — это не просто код. Это суперсила.
  </p>
  <div class="hero-cta">
    <a href="#features" class="btn-primary">▶ Начать изучение</a>
    <a href="#cases" class="btn-secondary">// Примеры →</a>
  </div>

  <!-- Floating Code -->
  <div class="code-float">
    <div class="code-bar">
      <div class="dot-r"></div><div class="dot-y"></div><div class="dot-g"></div>
      <span style="font-size:0.65rem;color:var(--muted);margin-left:auto">main.py</span>
    </div>
    <div>
      <span class="cm"># 🐍 Твой первый Python скрипт</span><br>
      <span class="kw">import</span> <span class="fn">this</span><br><br>
      <span class="kw">def</span> <span class="fn">hello_world</span>():<br>
      &nbsp;&nbsp;<span class="fn">print</span>(<span class="str">"Привет, мир! 🌍"</span>)<br>
      &nbsp;&nbsp;<span class="kw">return</span> <span class="str">"Python rocks"</span><br><br>
      <span class="cm"># Запускаем магию</span><br>
      result = <span class="fn">hello_world</span>()<br>
      <span class="fn">print</span>(<span class="fn">f</span><span class="str">"Результат: {result}"</span>)<br><br>
      <span class="cm"># ✅ Вывод: Привет, мир! 🌍</span><br>
      <span class="cm"># ✅ Результат: Python rocks</span><br><br>
      <span class="kw">for</span> i <span class="kw">in</span> <span class="fn">range</span>(<span class="num">3</span>):<br>
      &nbsp;&nbsp;<span class="fn">print</span>(<span class="str">f"Итерация {i+1} 🚀"</span>)<span class="type-cursor"></span>
    </div>
  </div>
</section>

<!-- STATS -->
<div class="stats-strip">
  <div class="stat">
    <div class="stat-num" data-target="1">1M+</div>
    <div class="stat-label">Библиотек в PyPI</div>
  </div>
  <div class="stat">
    <div class="stat-num">№1</div>
    <div class="stat-label">Язык в мире 2024</div>
  </div>
  <div class="stat">
    <div class="stat-num">∞</div>
    <div class="stat-label">Направлений кодинга</div>
  </div>
  <div class="stat">
    <div class="stat-num">30+</div>
    <div class="stat-label">Лет в индустрии</div>
  </div>
</div>

<!-- FEATURES -->
<section class="features" id="features">
  <div class="features-header">
    <div class="section-tag">// Возможности</div>
    <h2 class="section-title">ЧТО ТЫ МОЖЕШЬ<br><span style="color:var(--accent)">СОЗДАВАТЬ</span></h2>
    <p style="color:var(--muted);font-size:0.85rem;line-height:1.9">
      Python открывает двери в каждую область технологий. 
      Выбери своё направление — и врывайся.
    </p>
  </div>
  <div class="features-grid">
    <div class="feat-card" style="transition-delay:0.0s">
      <span class="feat-icon">🤖</span>
      <div class="feat-title">Искусственный интеллект</div>
      <div class="feat-desc">Создавай нейронные сети, обучай модели, строй chatbot-ов. TensorFlow, PyTorch, Keras — всё в твоих руках.</div>
    </div>
    <div class="feat-card" style="transition-delay:0.1s">
      <span class="feat-icon">🌐</span>
      <div class="feat-title">Веб-разработка</div>
      <div class="feat-desc">Django и FastAPI превращают твои идеи в живые сайты и API. Бэкенд любой сложности — за недели, не годы.</div>
    </div>
    <div class="feat-card" style="transition-delay:0.2s">
      <span class="feat-icon">📊</span>
      <div class="feat-title">Анализ данных</div>
      <div class="feat-desc">Pandas, NumPy, Matplotlib — трио, которое превращает цифры в инсайты. Data Science начинается здесь.</div>
    </div>
    <div class="feat-card" style="transition-delay:0.3s">
      <span class="feat-icon">⚙️</span>
      <div class="feat-title">Автоматизация</div>
      <div class="feat-desc">Автоматизируй рутину: парсинг, скрипты, боты, планировщики. Пусть компьютер работает за тебя 24/7.</div>
    </div>
    <div class="feat-card" style="transition-delay:0.4s">
      <span class="feat-icon">🔒</span>
      <div class="feat-title">Кибербезопасность</div>
      <div class="feat-desc">Пентестинг, анализ уязвимостей, криптография. Python — главный инструмент ethical hacking.</div>
    </div>
    <div class="feat-card" style="transition-delay:0.5s">
      <span class="feat-icon">🎮</span>
      <div class="feat-title">Разработка игр</div>
      <div class="feat-desc">Pygame позволяет создавать 2D игры. Прототипируй идеи быстро, доводи механики до совершенства.</div>
    </div>
  </div>
</section>

<!-- USE CASES -->
<section class="use-cases" id="cases">
  <div class="section-tag">// Применение</div>
  <h2 class="section-title" style="margin-bottom:3rem">КОД В <span style="color:var(--accent)">ДЕЛЕ</span></h2>

  <div class="tabs">
    <button class="tab-btn active" onclick="switchTab(0)">AI / ML</button>
    <button class="tab-btn" onclick="switchTab(1)">Веб</button>
    <button class="tab-btn" onclick="switchTab(2)">Данные</button>
    <button class="tab-btn" onclick="switchTab(3)">Боты</button>
  </div>

  <div class="tab-content active">
    <div class="case-info">
      <h3>Нейросети с нуля</h3>
      <p>Строй модели машинного обучения, обучай их на реальных данных, делай предсказания. PyTorch делает это интуитивным — даже для начинающих.</p>
      <div class="case-tags">
        <span class="case-tag">PyTorch</span>
        <span class="case-tag">TensorFlow</span>
        <span class="case-tag">scikit-learn</span>
        <span class="case-tag">Transformers</span>
      </div>
    </div>
    <div class="case-code" data-lang="python">
      <span class="kw">import</span> torch<br>
      <span class="kw">import</span> torch.nn <span class="kw">as</span> nn<br><br>
      <span class="kw">class</span> <span class="fn">NeuralNet</span>(nn.Module):<br>
      &nbsp;&nbsp;<span class="kw">def</span> <span class="fn">__init__</span>(self):<br>
      &nbsp;&nbsp;&nbsp;&nbsp;<span class="fn">super()</span>.__init__()<br>
      &nbsp;&nbsp;&nbsp;&nbsp;self.layers = nn.<span class="fn">Sequential</span>(<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;nn.<span class="fn">Linear</span>(<span class="num">784</span>, <span class="num">256</span>),<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;nn.<span class="fn">ReLU</span>(),<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;nn.<span class="fn">Linear</span>(<span class="num">256</span>, <span class="num">10</span>)<br>
      &nbsp;&nbsp;&nbsp;&nbsp;)<br><br>
      model = <span class="fn">NeuralNet</span>()<br>
      <span class="fn">print</span>(<span class="str">"Модель готова! 🚀"</span>)
    </div>
  </div>

  <div class="tab-content">
    <div class="case-info">
      <h3>API за 10 строк</h3>
      <p>FastAPI — самый быстрый способ создать REST API. Авто-документация, типизация, асинхронность — из коробки.</p>
      <div class="case-tags">
        <span class="case-tag">FastAPI</span>
        <span class="case-tag">Django</span>
        <span class="case-tag">Flask</span>
        <span class="case-tag">SQLAlchemy</span>
      </div>
    </div>
    <div class="case-code" data-lang="python">
      <span class="kw">from</span> fastapi <span class="kw">import</span> FastAPI<br><br>
      app = <span class="fn">FastAPI</span>()<br><br>
      @app.<span class="fn">get</span>(<span class="str">"/users/{id}"</span>)<br>
      <span class="kw">async def</span> <span class="fn">get_user</span>(id: int):<br>
      &nbsp;&nbsp;<span class="kw">return</span> {<br>
      &nbsp;&nbsp;&nbsp;&nbsp;<span class="str">"id"</span>: id,<br>
      &nbsp;&nbsp;&nbsp;&nbsp;<span class="str">"name"</span>: <span class="str">"Python Dev"</span>,<br>
      &nbsp;&nbsp;&nbsp;&nbsp;<span class="str">"status"</span>: <span class="str">"🔥 active"</span><br>
      &nbsp;&nbsp;}
    </div>
  </div>

  <div class="tab-content">
    <div class="case-info">
      <h3>Анализ за секунды</h3>
      <p>Pandas загружает миллионы строк за секунды. Группировки, фильтры, визуализации — аналитика которую раньше делали неделями.</p>
      <div class="case-tags">
        <span class="case-tag">Pandas</span>
        <span class="case-tag">NumPy</span>
        <span class="case-tag">Plotly</span>
        <span class="case-tag">Seaborn</span>
      </div>
    </div>
    <div class="case-code" data-lang="python">
      <span class="kw">import</span> pandas <span class="kw">as</span> pd<br><br>
      df = pd.<span class="fn">read_csv</span>(<span class="str">"sales.csv"</span>)<br><br>
      top_products = (<br>
      &nbsp;&nbsp;df<br>
      &nbsp;&nbsp;&nbsp;&nbsp;.<span class="fn">groupby</span>(<span class="str">"product"</span>)<br>
      &nbsp;&nbsp;&nbsp;&nbsp;.<span class="fn">agg</span>({<span class="str">"revenue"</span>: <span class="str">"sum"</span>})<br>
      &nbsp;&nbsp;&nbsp;&nbsp;.<span class="fn">sort_values</span>(ascending=<span class="kw">False</span>)<br>
      &nbsp;&nbsp;&nbsp;&nbsp;.<span class="fn">head</span>(<span class="num">10</span>)<br>
      )<br>
      <span class="cm"># 💡 Топ-10 продуктов за 1 строку!</span>
    </div>
  </div>

  <div class="tab-content">
    <div class="case-info">
      <h3>Telegram Бот</h3>
      <p>Создай своего бота за час. Автоответы, меню, интеграции с API, уведомления — python-telegram-bot делает всё элементарным.</p>
      <div class="case-tags">
        <span class="case-tag">python-telegram-bot</span>
        <span class="case-tag">aiogram</span>
        <span class="case-tag">Requests</span>
      </div>
    </div>
    <div class="case-code" data-lang="python">
      <span class="kw">from</span> telegram.ext <span class="kw">import</span> *<br><br>
      <span class="kw">async def</span> <span class="fn">start</span>(update, ctx):<br>
      &nbsp;&nbsp;<span class="kw">await</span> update.message.<span class="fn">reply_text</span>(<br>
      &nbsp;&nbsp;&nbsp;&nbsp;<span class="str">"Привет! Я Python-бот 🐍\n"</span><br>
      &nbsp;&nbsp;&nbsp;&nbsp;<span class="str">"Что умею:\n"</span><br>
      &nbsp;&nbsp;&nbsp;&nbsp;<span class="str">"• /weather — погода\n"</span><br>
      &nbsp;&nbsp;&nbsp;&nbsp;<span class="str">"• /news — новости\n"</span><br>
      &nbsp;&nbsp;&nbsp;&nbsp;<span class="str">"• /joke — анекдот 😄"</span><br>
      &nbsp;&nbsp;)
    </div>
  </div>
</section>

<!-- ROADMAP -->
<section class="roadmap" id="roadmap">
  <div class="section-tag">// Путь</div>
  <h2 class="section-title">ТВОЙ ROADMAP<br><span style="color:var(--accent)">В PYTHON</span></h2>
  <div class="timeline">
    <div class="timeline-item">
      <div class="timeline-dot"></div>
      <div class="timeline-num">// Этап 01</div>
      <div class="timeline-title">Основы</div>
      <div class="timeline-desc">Переменные, типы данных, условия, циклы, функции. Напишешь первые 100 строк кода и поймёшь логику программирования.</div>
    </div>
    <div class="timeline-item">
      <div class="timeline-dot" style="background:var(--accent2);box-shadow:0 0 20px rgba(124,58,237,0.5)"></div>
      <div class="timeline-num">// Этап 02</div>
      <div class="timeline-title">ООП и Структуры данных</div>
      <div class="timeline-desc">Классы, объекты, наследование. Списки, словари, множества. После этого этапа ты думаешь как программист.</div>
    </div>
    <div class="timeline-item">
      <div class="timeline-dot" style="background:var(--accent3);box-shadow:0 0 20px rgba(245,158,11,0.5)"></div>
      <div class="timeline-num">// Этап 03</div>
      <div class="timeline-title">Библиотеки и Проекты</div>
      <div class="timeline-desc">Выбираешь направление: AI, веб, данные или автоматизация. Изучаешь инструменты и строишь первые реальные проекты.</div>
    </div>
    <div class="timeline-item">
      <div class="timeline-dot" style="background:#ef4444;box-shadow:0 0 20px rgba(239,68,68,0.5)"></div>
      <div class="timeline-num">// Этап 04</div>
      <div class="timeline-title">Production &amp; Career</div>
      <div class="timeline-desc">Тестирование, деплой, Git, Docker. Пишешь код, который работает в реальном мире. Публикуешь проекты. Находишь работу.</div>
    </div>
  </div>
</section>

<!-- TERMINAL -->
<section class="terminal-section" id="start">
  <div class="section-tag">// Интерактив</div>
  <h2 class="section-title">ПОПРОБУЙ <span style="color:var(--accent)">СЕЙЧАС</span></h2>
  <p style="color:var(--muted);max-width:500px;font-size:0.85rem;line-height:1.8">
    Нажми на терминал и наблюдай как Python оживает прямо здесь.
  </p>
  <div class="terminal-window" id="terminal">
    <div class="terminal-header">
      <div class="dot-r"></div><div class="dot-y"></div><div class="dot-g"></div>
      <span style="font-size:0.65rem;color:var(--muted);margin-left:0.5rem">python3 — bash — 80×24</span>
    </div>
    <div class="terminal-body" id="terminal-body">
      <span class="t-prompt">$</span> <span id="term-line"></span>
    </div>
  </div>
</section>

<!-- CTA -->
<section class="cta-section">
  <div class="section-tag">// Начни прямо сейчас</div>
  <h2 class="section-title">ГОТОВ<br><span style="color:var(--accent)">КОДИТЬ?</span></h2>
  <p>Установи Python, открой редактор — и твой первый скрипт уже ждёт.</p>
  <div class="hero-cta" style="justify-content:center">
    <a href="https://python.org/downloads" target="_blank" class="btn-primary">⬇ Скачать Python 3.12</a>
    <a href="https://docs.python.org/3/tutorial" target="_blank" class="btn-secondary">📖 Документация</a>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-logo">PYTHON.DEV</div>
  <p>Написано на вдохновении и Python 🐍</p>
  <p style="color:var(--border)">2024 — OPEN SOURCE COMMUNITY</p>
</footer>

<script>
// ─── MATRIX RAIN ───────────────────────────────
const canvas = document.getElementById('matrix-canvas');
const ctx = canvas.getContext('2d');
canvas.width = window.innerWidth;
canvas.height = window.innerHeight;
const chars = 'PYTHON0123456789ABCDEF{}()[]import def class return if else for while True False None λ∞';
const cols = Math.floor(canvas.width / 18);
const drops = Array(cols).fill(0);
function drawMatrix() {
  ctx.fillStyle = 'rgba(5,8,16,0.05)';
  ctx.fillRect(0,0,canvas.width,canvas.height);
  ctx.fillStyle = '#00ff88';
  ctx.font = '14px monospace';
  drops.forEach((y, i) => {
    const ch = chars[Math.floor(Math.random() * chars.length)];
    ctx.fillText(ch, i*18, y*18);
    if(y*18 > canvas.height && Math.random() > 0.975) drops[i] = 0;
    drops[i]++;
  });
}
setInterval(drawMatrix, 50);

window.addEventListener('resize', () => {
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
});

// ─── CURSOR ────────────────────────────────────
const cursor = document.getElementById('cursor');
const trail = document.getElementById('trail');
document.addEventListener('mousemove', e => {
  cursor.style.left = (e.clientX - 6) + 'px';
  cursor.style.top  = (e.clientY - 6) + 'px';
  trail.style.left  = (e.clientX - 18) + 'px';
  trail.style.top   = (e.clientY - 18) + 'px';
});

// ─── TABS ──────────────────────────────────────
function switchTab(idx) {
  document.querySelectorAll('.tab-btn').forEach((b,i) => b.classList.toggle('active', i===idx));
  document.querySelectorAll('.tab-content').forEach((c,i) => c.classList.toggle('active', i===idx));
}

// ─── SCROLL REVEAL ─────────────────────────────
const observer = new IntersectionObserver((entries) => {
  entries.forEach(e => { if(e.isIntersecting) e.target.classList.add('visible'); });
}, { threshold: 0.15 });

document.querySelectorAll('.feat-card, .timeline-item').forEach(el => observer.observe(el));

// ─── TERMINAL ──────────────────────────────────
const lines = [
  { type: 'prompt', text: 'python3' },
  { type: 'output', text: 'Python 3.12.0 (main) [GCC 11.4.0]' },
  { type: 'output', text: 'Type "help", "copyright" for more info.' },
  { type: 'prompt', text: '>>> print("Привет, мир! 🌍")' },
  { type: 'success', text: 'Привет, мир! 🌍' },
  { type: 'prompt', text: '>>> [x**2 for x in range(5)]' },
  { type: 'success', text: '[0, 1, 4, 9, 16]' },
  { type: 'prompt', text: '>>> import antigravity  # Easter egg 🥚' },
  { type: 'output', text: '# Python умеет летать! ✈️' },
  { type: 'prompt', text: '>>> print("Python — это 🔥")' },
  { type: 'success', text: 'Python — это 🔥' },
  { type: 'prompt', text: '>>> _' },
];

let lineIdx = 0;
let charIdx = 0;
let termRunning = false;
const termBody = document.getElementById('terminal-body');

function addTermLine(line, cb) {
  const div = document.createElement('div');
  if(line.type === 'prompt') div.innerHTML = '<span class="t-prompt">>>> </span><span></span>';
  else if(line.type === 'success') div.className = 't-success';
  else div.className = 't-output';
  termBody.appendChild(div);

  const target = line.type === 'prompt' ? div.querySelector('span:last-child') : div;
  let i = 0;
  const speed = line.type === 'prompt' ? 40 : 20;
  function type() {
    if(i < line.text.length) {
      target.textContent += line.text[i++];
      setTimeout(type, speed);
    } else {
      setTimeout(cb, line.type === 'prompt' ? 400 : 200);
    }
  }
  type();
  termBody.scrollTop = termBody.scrollHeight;
}

function runTerminal() {
  if(termRunning || lineIdx >= lines.length) return;
  termRunning = true;
  // Clear placeholder
  termBody.innerHTML = '';
  function next() {
    if(lineIdx >= lines.length) { termRunning = false; return; }
    addTermLine(lines[lineIdx++], next);
  }
  next();
}

document.getElementById('terminal').addEventListener('click', () => {
  lineIdx = 0; termBody.innerHTML = ''; termRunning = false;
  runTerminal();
});

// Auto-start terminal when visible
const termObserver = new IntersectionObserver((entries) => {
  if(entries[0].isIntersecting && !termRunning && lineIdx === 0) runTerminal();
}, { threshold: 0.3 });
termObserver.observe(document.getElementById('terminal'));

// ─── PARALLAX HERO ─────────────────────────────
window.addEventListener('scroll', () => {
  const scrollY = window.scrollY;
  document.querySelector('.hero-title').style.transform = `translateY(${scrollY * 0.2}px)`;
});
</script>
</body>
</html>
