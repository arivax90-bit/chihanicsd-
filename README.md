# chihanicsd-
monte charge 
<!DOCTYPE html>
<html lang="fr" dir="ltr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CHIHANI Industrial Solution — Wireframe</title>
<link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@400;500;600;700&family=Barlow:wght@300;400;500;600;700&family=Barlow+Condensed:wght@400;600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --dark:      #08101f;
    --dark-mid:  #0d1a30;
    --dark-card: #111f38;
    --dark-line: #162540;
    --blue:      #1a7fe8;
    --blue-light:#2d9cff;
    --blue-dark: #0f2d6b;
    --blue-glow: rgba(26,127,232,0.18);
    --navy:      #0d1f4a;
    --white:     #eef4ff;
    --gray:      #6b8ab5;
    --border:    rgba(26,127,232,0.22);
    --font-head: 'Rajdhani', sans-serif;
    --font-body: 'Barlow', sans-serif;
    --font-cond: 'Barlow Condensed', sans-serif;
  }

  * { margin:0; padding:0; box-sizing:border-box; }
  html { scroll-behavior: smooth; }
  body {
    background: var(--dark);
    color: var(--white);
    font-family: var(--font-body);
    overflow-x: hidden;
  }

  /* ── WIREFRAME BADGE ── */
  .wf-badge {
    position: fixed; top:10px; right:12px;
    background: var(--blue); color:#fff;
    font-family: var(--font-cond); font-size:10px; letter-spacing:2px;
    padding:3px 10px; border-radius:2px; z-index:9999; text-transform:uppercase;
  }

  /* ── LANG BAR ── */
  .lang-bar {
    background: var(--dark-mid);
    border-bottom: 1px solid var(--border);
    display:flex; justify-content:flex-end; align-items:center; gap:4px;
    padding:6px 40px;
  }
  .lang-btn {
    background:none; border:1px solid var(--border);
    color:var(--gray); cursor:pointer;
    font-family:var(--font-cond); font-size:11px; letter-spacing:1px;
    padding:3px 10px; border-radius:2px; transition:all .2s;
  }
  .lang-btn.active, .lang-btn:hover {
    background:var(--blue); border-color:var(--blue); color:#fff;
  }

  /* ── NAV ── */
  nav {
    background: var(--dark-mid);
    border-bottom: 2px solid var(--blue);
    display:flex; align-items:center; justify-content:space-between;
    padding:0 40px; height:72px;
    position:sticky; top:0; z-index:100;
    box-shadow: 0 4px 30px rgba(26,127,232,0.15);
  }

  /* Logo SVG inline replica */
  .logo-wrap { display:flex; align-items:center; gap:14px; cursor:pointer; }
  .logo-svg { width:44px; height:44px; flex-shrink:0; }
  .logo-text { display:flex; flex-direction:column; line-height:1; }
  .logo-name {
    font-family: var(--font-head); font-size:24px; font-weight:700;
    color: var(--blue-dark);
    background: linear-gradient(135deg, var(--blue-light), var(--blue-dark));
    -webkit-background-clip:text; -webkit-text-fill-color:transparent;
    letter-spacing:3px;
  }
  .logo-sub {
    font-family: var(--font-cond); font-size:11px; letter-spacing:2px;
    color: var(--blue); text-transform:uppercase;
  }

  .nav-links { display:flex; gap:28px; list-style:none; }
  .nav-links a {
    font-family:var(--font-cond); font-size:13px; letter-spacing:2px;
    text-transform:uppercase; color:var(--gray); text-decoration:none;
    cursor:pointer; transition:color .2s;
    padding-bottom:3px; border-bottom:2px solid transparent;
  }
  .nav-links a:hover, .nav-links a.active {
    color:var(--blue-light); border-color:var(--blue-light);
  }
  .nav-cta {
    background: var(--blue); color:#fff; border:none; cursor:pointer;
    font-family:var(--font-cond); font-size:12px; letter-spacing:2px;
    text-transform:uppercase; padding:10px 22px;
    transition:background .2s; clip-path:polygon(6px 0%,100% 0%,calc(100% - 6px) 100%,0% 100%);
  }
  .nav-cta:hover { background:var(--blue-light); }

  /* ── PAGES ── */
  .page { display:none; animation:fadeIn .35s ease; }
  .page.active { display:block; }
  @keyframes fadeIn { from{opacity:0;transform:translateY(10px)} to{opacity:1;transform:none} }

  /* ── HERO ── */
  .hero {
    min-height: 90vh;
    display:grid; grid-template-columns:1fr 1fr;
    position:relative; overflow:hidden;
  }
  /* Blueprint grid bg */
  .hero::before {
    content:''; position:absolute; inset:0; pointer-events:none;
    background-image:
      linear-gradient(rgba(26,127,232,0.06) 1px, transparent 1px),
      linear-gradient(90deg, rgba(26,127,232,0.06) 1px, transparent 1px);
    background-size: 40px 40px;
  }
  /* Glow orb */
  .hero::after {
    content:''; position:absolute;
    width:600px; height:600px; border-radius:50%;
    background: radial-gradient(circle, rgba(26,127,232,0.12) 0%, transparent 70%);
    right:-100px; top:50%; transform:translateY(-50%);
    pointer-events:none;
  }

  .hero-left {
    padding:80px 50px 80px 60px;
    display:flex; flex-direction:column; justify-content:center; gap:26px;
    position:relative; z-index:2;
  }
  .hero-eyebrow {
    display:flex; align-items:center; gap:10px;
    font-family:var(--font-cond); font-size:12px; letter-spacing:4px;
    color:var(--blue-light); text-transform:uppercase;
  }
  .hero-eyebrow::before {
    content:''; width:28px; height:1px; background:var(--blue-light);
  }
  .hero-title {
    font-family:var(--font-head); font-size:clamp(48px,5.5vw,80px);
    line-height:.95; letter-spacing:2px; font-weight:700;
  }
  .hero-title .line2 {
    color:var(--blue-light);
    text-shadow: 0 0 40px rgba(45,156,255,0.4);
  }
  .hero-desc {
    font-size:15px; color:var(--gray); line-height:1.75; max-width:430px; font-weight:300;
  }
  .hero-btns { display:flex; gap:12px; flex-wrap:wrap; }
  .btn-primary {
    background:var(--blue); color:#fff; border:none; cursor:pointer;
    font-family:var(--font-cond); font-size:13px; letter-spacing:2px;
    text-transform:uppercase; padding:13px 30px; transition:all .2s;
    clip-path:polygon(6px 0%,100% 0%,calc(100% - 6px) 100%,0% 100%);
  }
  .btn-primary:hover { background:var(--blue-light); transform:translateY(-2px); }
  .btn-ghost {
    background:none; color:var(--white); cursor:pointer;
    border:1px solid rgba(255,255,255,0.2);
    font-family:var(--font-cond); font-size:13px; letter-spacing:2px;
    text-transform:uppercase; padding:13px 30px; transition:all .2s;
  }
  .btn-ghost:hover { border-color:var(--blue-light); color:var(--blue-light); }
  .hero-kpis {
    display:flex; gap:32px; padding-top:20px;
    border-top:1px solid var(--border);
  }
  .kpi { display:flex; flex-direction:column; gap:2px; }
  .kpi-num {
    font-family:var(--font-head); font-size:38px; font-weight:700;
    color:var(--blue-light); letter-spacing:1px;
  }
  .kpi-lbl {
    font-family:var(--font-cond); font-size:10px; letter-spacing:2px;
    color:var(--gray); text-transform:uppercase;
  }

  /* Hero right — Elevator schematic */
  .hero-right {
    display:flex; align-items:center; justify-content:center;
    position:relative; z-index:2;
  }
  .schematic-wrap {
    position:relative; width:280px; height:460px;
  }
  .sch-label {
    position:absolute; top:-32px; left:50%; transform:translateX(-50%);
    font-family:var(--font-cond); font-size:10px; letter-spacing:3px;
    color:var(--blue-light); white-space:nowrap; text-transform:uppercase;
  }
  .sch-shaft {
    position:absolute; inset:0;
    border:1px solid var(--border);
    background:rgba(13,26,48,0.6);
  }
  .sch-rail {
    position:absolute; top:0; bottom:0; width:14px;
    background:repeating-linear-gradient(
      180deg,var(--blue) 0,var(--blue) 6px,var(--dark-mid) 6px,var(--dark-mid) 14px
    ); opacity:.6;
  }
  .sch-rail.l { left:18px; }
  .sch-rail.r { right:18px; }
  .sch-cabin {
    position:absolute; left:32px; right:32px; height:120px;
    background:var(--dark-card);
    border:2px solid var(--blue-light);
    box-shadow:0 0 20px rgba(45,156,255,0.25);
    display:flex; flex-direction:column; align-items:center; justify-content:center; gap:6px;
    animation:liftMove 5s ease-in-out infinite alternate;
  }
  @keyframes liftMove { from{top:30px} to{top:295px} }
  .sch-cabin-ico { font-size:30px; }
  .sch-cabin-lbl {
    font-family:var(--font-cond); font-size:10px; letter-spacing:2px; color:var(--gray);
  }
  /* dimension arrows */
  .dim-arrow {
    position:absolute;
    font-family:var(--font-cond); font-size:10px; letter-spacing:1px;
    color:var(--blue);
  }
  .dim-w {
    bottom:-24px; left:50%; transform:translateX(-50%);
    border-top:1px solid var(--blue); padding-top:4px; width:80%; text-align:center;
  }
  .dim-w::before { content:'←'; margin-right:4px; }
  .dim-w::after  { content:'→'; margin-left:4px;  }
  .dim-h {
    right:-52px; top:50%; transform:translateY(-50%) rotate(90deg);
    border-top:1px solid var(--blue); padding-top:4px; white-space:nowrap;
  }

  /* ── SECTION HEADER ── */
  .sec-hdr {
    text-align:center; padding:70px 40px 40px;
    display:flex; flex-direction:column; align-items:center; gap:10px;
  }
  .sec-tag {
    font-family:var(--font-cond); font-size:11px; letter-spacing:4px;
    color:var(--blue-light); text-transform:uppercase;
  }
  .sec-title {
    font-family:var(--font-head); font-size:clamp(32px,3.5vw,52px);
    letter-spacing:3px; font-weight:700;
  }
  .sec-rule { width:50px; height:2px; background:var(--blue); }

  /* ── PROCESS ── */
  .process-row {
    display:grid; grid-template-columns:repeat(4,1fr);
    gap:1px; background:var(--border); margin:0 40px 60px;
  }
  .proc-card {
    background:var(--dark-mid); padding:34px 26px;
    position:relative; overflow:hidden; transition:background .2s;
  }
  .proc-card:hover { background:var(--dark-card); }
  .proc-bg-num {
    position:absolute; top:6px; right:14px;
    font-family:var(--font-head); font-size:80px; font-weight:700;
    color:rgba(26,127,232,0.07); line-height:1; pointer-events:none;
  }
  .proc-ico { font-size:30px; margin-bottom:14px; }
  .proc-title {
    font-family:var(--font-cond); font-size:17px; letter-spacing:1px;
    color:var(--white); font-weight:700; margin-bottom:8px;
  }
  .proc-desc { font-size:13px; color:var(--gray); line-height:1.6; }
  .proc-arrow {
    position:absolute; right:-12px; top:50%; transform:translateY(-50%);
    width:24px; height:24px; background:var(--blue);
    display:flex; align-items:center; justify-content:center;
    font-size:13px; z-index:5; color:#fff;
  }
  .proc-card:last-child .proc-arrow { display:none; }

  /* ── SERVICES ── */
  .services-grid {
    display:grid; grid-template-columns:repeat(3,1fr);
    gap:18px; margin:0 40px 60px;
  }
  .svc-card {
    background:var(--dark-mid); border:1px solid var(--border);
    padding:30px; position:relative; overflow:hidden;
    transition:all .25s;
  }
  .svc-card::before {
    content:''; position:absolute; bottom:0; left:0; right:0; height:3px;
    background:linear-gradient(90deg,var(--blue),var(--blue-light));
    transform:scaleX(0); transform-origin:left; transition:transform .3s;
  }
  .svc-card:hover::before { transform:scaleX(1); }
  .svc-card:hover { border-color:var(--blue); transform:translateY(-4px); box-shadow:0 8px 30px rgba(26,127,232,0.15); }
  .svc-ico { font-size:34px; margin-bottom:16px; }
  .svc-name {
    font-family:var(--font-head); font-size:20px; letter-spacing:1px;
    color:var(--white); margin-bottom:10px; font-weight:700;
  }
  .svc-desc { font-size:13px; color:var(--gray); line-height:1.7; }
  .svc-specs { margin-top:16px; display:flex; flex-direction:column; gap:5px; }
  .svc-spec {
    display:flex; align-items:center; gap:8px;
    font-family:var(--font-cond); font-size:12px; letter-spacing:1px; color:var(--gray);
  }
  .svc-spec::before { content:''; width:4px; height:4px; background:var(--blue-light); flex-shrink:0; }

  /* ── CALCULATOR ── */
  .calc-wrap {
    background:var(--dark-mid); padding:60px 40px;
    border-top:1px solid var(--border); border-bottom:1px solid var(--border);
  }
  .calc-grid {
    display:grid; grid-template-columns:1fr 1fr 1fr;
    gap:20px; max-width:1120px; margin:0 auto;
  }
  .calc-panel {
    background:var(--dark); border:1px solid var(--border); padding:26px;
  }
  .panel-title {
    font-family:var(--font-cond); font-size:13px; letter-spacing:3px;
    color:var(--blue-light); text-transform:uppercase;
    margin-bottom:22px; padding-bottom:12px;
    border-bottom:1px solid var(--border);
    display:flex; align-items:center; gap:8px;
  }
  .field { margin-bottom:16px; }
  .field label {
    display:block; font-family:var(--font-cond); font-size:10px;
    letter-spacing:2px; color:var(--gray); text-transform:uppercase; margin-bottom:5px;
  }
  .field-row { position:relative; }
  input.finput, select.finput {
    width:100%; background:var(--dark-mid); border:1px solid var(--border);
    color:var(--white); font-family:var(--font-body); font-size:15px;
    padding:9px 40px 9px 12px; outline:none; transition:border-color .2s;
    appearance:none;
  }
  input.finput:focus, select.finput:focus { border-color:var(--blue); }
  .unit {
    position:absolute; right:10px; top:50%; transform:translateY(-50%);
    font-family:var(--font-cond); font-size:11px; color:var(--blue-light);
    pointer-events:none;
  }

  /* Steel ticker */
  .ticker-box {
    background:var(--dark-mid); border:1px solid var(--border); padding:14px 16px; margin-bottom:16px;
  }
  .ticker-hdr {
    font-family:var(--font-cond); font-size:9px; letter-spacing:3px;
    color:var(--gray); text-transform:uppercase; margin-bottom:10px;
    display:flex; justify-content:space-between; align-items:center;
  }
  .live-dot {
    width:6px; height:6px; border-radius:50%; background:#2ecc71;
    animation:blink 1.5s ease-in-out infinite;
  }
  @keyframes blink { 0%,100%{opacity:1} 50%{opacity:.2} }
  .tick-row {
    display:flex; justify-content:space-between; align-items:center;
    padding:5px 0; border-bottom:1px solid rgba(255,255,255,0.04);
    font-size:12px;
  }
  .tick-row:last-child { border:none; }
  .tick-name { font-family:var(--font-cond); font-size:11px; letter-spacing:1px; color:var(--gray); }
  .tick-price { font-family:var(--font-cond); font-size:14px; color:var(--white); }
  .tick-ch { font-size:10px; padding:2px 6px; border-radius:2px; }
  .up { background:rgba(46,204,113,0.12); color:#2ecc71; }
  .dn { background:rgba(231,76,60,0.12); color:#e74c3c; }
  .tick-time { font-family:var(--font-cond); font-size:9px; letter-spacing:1px; color:var(--gray); margin-top:8px; }

  /* Carcass mini diagram */
  .carcass-box {
    background:var(--dark-mid); border:1px solid var(--border); padding:16px; margin-top:14px;
  }
  .carcass-lbl {
    font-family:var(--font-cond); font-size:9px; letter-spacing:2px;
    color:var(--gray); text-transform:uppercase; margin-bottom:10px;
  }
  .carcass-svg-wrap {
    width:100%; max-width:180px; margin:0 auto; aspect-ratio:1; position:relative;
  }
  #carcass-svg { width:100%; height:100%; }

  /* Results */
  .res-row {
    display:flex; justify-content:space-between; align-items:center;
    padding:9px 0; border-bottom:1px solid var(--border); font-size:13px;
  }
  .res-row:last-child { border:none; }
  .res-lbl { color:var(--gray); font-size:11px; }
  .res-val { font-family:var(--font-cond); font-size:17px; color:var(--white); }
  .res-val.hi { color:var(--blue-light); }
  .res-total-box {
    background:linear-gradient(135deg,var(--blue-dark),var(--blue));
    padding:16px; margin-top:14px;
    display:flex; justify-content:space-between; align-items:center;
    box-shadow:0 4px 20px rgba(26,127,232,0.3);
  }
  .res-total-lbl { font-family:var(--font-cond); font-size:12px; letter-spacing:2px; color:#fff; }
  .res-total-val { font-family:var(--font-head); font-size:28px; color:#fff; font-weight:700; }

  .calc-btn {
    width:100%; background:var(--blue); border:none; color:#fff; cursor:pointer;
    font-family:var(--font-cond); font-size:13px; letter-spacing:3px;
    text-transform:uppercase; padding:13px; margin-top:14px; transition:background .2s;
    clip-path:polygon(6px 0%,100% 0%,calc(100% - 6px) 100%,0% 100%);
  }
  .calc-btn:hover { background:var(--blue-light); }

  /* ── CONTACT ── */
  .contact-wrap {
    display:grid; grid-template-columns:1fr 1fr; gap:0;
    padding:60px 40px; background:var(--dark-mid);
    border-top:1px solid var(--border);
  }
  .contact-left { padding-right:60px; }
  .contact-title {
    font-family:var(--font-head); font-size:46px; font-weight:700;
    letter-spacing:3px; margin-bottom:20px; line-height:1;
  }
  .contact-title span { color:var(--blue-light); }
  .c-detail {
    display:flex; align-items:flex-start; gap:14px;
    margin-bottom:18px; padding-bottom:18px;
    border-bottom:1px solid var(--border);
  }
  .c-detail:last-child { border:none; }
  .c-icon {
    width:36px; height:36px; border:1px solid var(--border); flex-shrink:0;
    display:flex; align-items:center; justify-content:center;
    font-size:15px; color:var(--blue-light);
  }
  .c-text { font-size:13px; color:var(--gray); line-height:1.6; }
  .c-text strong { color:var(--white); display:block; margin-bottom:2px; }

  .contact-form { display:flex; flex-direction:column; gap:12px; }
  .form-2col { display:grid; grid-template-columns:1fr 1fr; gap:12px; }
  textarea.finput { resize:vertical; font-family:var(--font-body); min-height:100px; }

  /* ── FOOTER ── */
  footer {
    background:#050d1a; padding:30px 40px;
    display:flex; justify-content:space-between; align-items:center;
    border-top:1px solid var(--border);
    font-family:var(--font-cond); font-size:11px; letter-spacing:1px; color:var(--gray);
  }
  .footer-logo { display:flex; align-items:center; gap:10px; }
  .footer-logo .logo-name { font-size:18px; }

  /* ── WF NAV PANEL ── */
  .wf-panel {
    position:fixed; bottom:14px; left:14px;
    background:var(--dark-mid); border:1px solid var(--border);
    padding:14px 16px; z-index:9999; min-width:200px;
  }
  .wf-panel-title { font-family:var(--font-cond); font-size:10px; letter-spacing:2px; color:var(--gray); margin-bottom:8px; }
  .wf-btns { display:flex; gap:5px; flex-wrap:wrap; }
  .wf-btn {
    background:var(--dark); border:1px solid var(--border);
    color:var(--gray); cursor:pointer;
    font-family:var(--font-cond); font-size:10px; letter-spacing:1px;
    padding:3px 9px; transition:all .2s;
  }
  .wf-btn:hover, .wf-btn.active { background:var(--blue); border-color:var(--blue); color:#fff; }

  /* ── CHIHANI LOGO SVG ── */
  .logo-svg-inline {
    width:52px; height:52px; flex-shrink:0;
  }

  /* safety chips */
  .safety-chip {
    background:rgba(26,127,232,0.1); border:1px solid var(--border);
    font-family:var(--font-cond); font-size:10px; letter-spacing:1px;
    padding:3px 8px; color:var(--blue-light); border-radius:2px;
    white-space:nowrap;
  }
  /* rail suggestion items */
  .rail-item {
    display:flex; justify-content:space-between; align-items:center;
    padding:7px 12px; cursor:pointer; font-size:13px;
    border-bottom:1px solid var(--border); transition:background .15s;
  }
  .rail-item:hover { background:var(--dark-line); }
</style>
</head>
<body>

<div class="wf-badge">WIREFRAME v2</div>

<!-- LANG BAR -->
<div class="lang-bar">
  <button class="lang-btn active" onclick="setLang('fr')">FR</button>
  <button class="lang-btn" onclick="setLang('ar')">AR</button>
  <button class="lang-btn" onclick="setLang('en')">EN</button>
</div>

<!-- NAV -->
<nav>
  <div class="logo-wrap" onclick="showPage('home')">
    <!-- Chihani logo SVG — fidèle à l'original -->
    <svg class="logo-svg-inline" viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
      <!-- Outer ring arc (open top-right like wrench head) -->
      <path d="M60 10
               C33 10 10 33 10 60
               C10 87 33 110 60 110
               C87 110 110 87 110 60
               C110 43 102 29 88 19"
            stroke="#1a7fe8" stroke-width="16" stroke-linecap="round" fill="none"/>
      <!-- Inner arc (creates the wrench-ring hollow shape) -->
      <path d="M60 28
               C42 28 28 42 28 60
               C28 78 42 92 60 92
               C69 92 77 88 83 82"
            stroke="#1a7fe8" stroke-width="15" stroke-linecap="round" fill="none"/>
      <!-- Notch cut at top-right (wrench jaw opening) -->
      <line x1="60" y1="10" x2="88" y2="19" stroke="#0d1a30" stroke-width="18"/>
      <line x1="60" y1="28" x2="83" y2="38" stroke="#0d1a30" stroke-width="16"/>
      <!-- Redraw clean notch boundary -->
      <path d="M60 10 L72 14 L60 28" stroke="#1a7fe8" stroke-width="3" fill="none" stroke-linejoin="round"/>
      <!-- Large gear (main) -->
      <circle cx="79" cy="71" r="11" fill="#1a7fe8"/>
      <circle cx="79" cy="71" r="5.5" fill="#0d1a30"/>
      <!-- Gear teeth large -->
      <rect x="77" y="57" width="4" height="6" rx="1" fill="#1a7fe8" transform="rotate(0,79,71)"/>
      <rect x="77" y="57" width="4" height="6" rx="1" fill="#1a7fe8" transform="rotate(45,79,71)"/>
      <rect x="77" y="57" width="4" height="6" rx="1" fill="#1a7fe8" transform="rotate(90,79,71)"/>
      <rect x="77" y="57" width="4" height="6" rx="1" fill="#1a7fe8" transform="rotate(135,79,71)"/>
      <rect x="77" y="57" width="4" height="6" rx="1" fill="#1a7fe8" transform="rotate(180,79,71)"/>
      <rect x="77" y="57" width="4" height="6" rx="1" fill="#1a7fe8" transform="rotate(225,79,71)"/>
      <rect x="77" y="57" width="4" height="6" rx="1" fill="#1a7fe8" transform="rotate(270,79,71)"/>
      <rect x="77" y="57" width="4" height="6" rx="1" fill="#1a7fe8" transform="rotate(315,79,71)"/>
      <!-- Medium gear -->
      <circle cx="95" cy="82" r="7.5" fill="#1a7fe8"/>
      <circle cx="95" cy="82" r="3.5" fill="#0d1a30"/>
      <rect x="93.5" y="72" width="3" height="5" rx="1" fill="#1a7fe8" transform="rotate(0,95,82)"/>
      <rect x="93.5" y="72" width="3" height="5" rx="1" fill="#1a7fe8" transform="rotate(60,95,82)"/>
      <rect x="93.5" y="72" width="3" height="5" rx="1" fill="#1a7fe8" transform="rotate(120,95,82)"/>
      <rect x="93.5" y="72" width="3" height="5" rx="1" fill="#1a7fe8" transform="rotate(180,95,82)"/>
      <rect x="93.5" y="72" width="3" height="5" rx="1" fill="#1a7fe8" transform="rotate(240,95,82)"/>
      <rect x="93.5" y="72" width="3" height="5" rx="1" fill="#1a7fe8" transform="rotate(300,95,82)"/>
      <!-- Small gear -->
      <circle cx="107" cy="91" r="5" fill="#1a7fe8"/>
      <circle cx="107" cy="91" r="2.5" fill="#0d1a30"/>
      <rect x="105.5" y="84" width="3" height="4" rx="1" fill="#1a7fe8" transform="rotate(0,107,91)"/>
      <rect x="105.5" y="84" width="3" height="4" rx="1" fill="#1a7fe8" transform="rotate(72,107,91)"/>
      <rect x="105.5" y="84" width="3" height="4" rx="1" fill="#1a7fe8" transform="rotate(144,107,91)"/>
      <rect x="105.5" y="84" width="3" height="4" rx="1" fill="#1a7fe8" transform="rotate(216,107,91)"/>
      <rect x="105.5" y="84" width="3" height="4" rx="1" fill="#1a7fe8" transform="rotate(288,107,91)"/>
    </svg>
    <div class="logo-text">
      <span class="logo-name">CHIHANI</span>
      <span class="logo-sub">Industrial Solution</span>
    </div>
  </div>

  <ul class="nav-links">
    <li><a onclick="showPage('home')" class="active" id="nav-home" data-fr="Accueil" data-ar="الرئيسية" data-en="Home">Accueil</a></li>
    <li><a onclick="showPage('services')" id="nav-services" data-fr="Services" data-ar="الخدمات" data-en="Services">Services</a></li>
    <li><a onclick="showPage('calculator')" id="nav-calculator" data-fr="Calculateur" data-ar="الحاسبة" data-en="Calculator">Calculateur</a></li>
    <li><a onclick="showPage('contact')" id="nav-contact" data-fr="Contact" data-ar="اتصل بنا" data-en="Contact">Contact</a></li>
  </ul>
  <button class="nav-cta" onclick="showPage('calculator')" id="t-navcta">DEVIS GRATUIT</button>
</nav>

<!-- ══════════════════════════ HOME ══════════════════════════ -->
<div class="page active" id="page-home">
  <section class="hero">
    <div class="hero-left">
      <div class="hero-eyebrow" id="t-eyebrow">Algérie — Industrie Lourde</div>
      <h1 class="hero-title">
        <span id="t-h1a">MONTE-CHARGES</span><br>
        <span class="line2" id="t-h1b">INDUSTRIELS</span><br>
        <span id="t-h1c">SUR MESURE</span>
      </h1>
      <p class="hero-desc" id="t-desc">Conception, fabrication et installation de monte-charges à grande capacité pour les entreprises algériennes. Du relevé des dimensions jusqu'à la réception finale.</p>
      <div class="hero-btns">
        <button class="btn-primary" onclick="showPage('calculator')" id="t-cta1">CALCULER MON DEVIS</button>
        <button class="btn-ghost" onclick="showPage('services')" id="t-cta2">NOS SERVICES</button>
      </div>
      <div class="hero-kpis">
        <div class="kpi"><span class="kpi-num">120+</span><span class="kpi-lbl" id="t-k1">Projets</span></div>
        <div class="kpi"><span class="kpi-num">48</span><span class="kpi-lbl" id="t-k2">Wilayas</span></div>
        <div class="kpi"><span class="kpi-num">15T</span><span class="kpi-lbl" id="t-k3">Charge max</span></div>
        <div class="kpi"><span class="kpi-num">10+</span><span class="kpi-lbl" id="t-k4">Ans d'exp.</span></div>
      </div>
    </div>
    <div class="hero-right">
      <div class="schematic-wrap">
        <div class="sch-label" id="t-schem">SCHÉMA MONTE-CHARGE</div>
        <div class="sch-shaft">
          <div class="sch-rail l"></div>
          <div class="sch-rail r"></div>
          <div class="sch-cabin">
            <div class="sch-cabin-ico">📦</div>
            <div class="sch-cabin-lbl" id="t-cabin">CABINE</div>
          </div>
        </div>
        <div class="dim-arrow dim-w" id="t-dimw">LARGEUR NETTE</div>
        <div class="dim-arrow dim-h" id="t-dimh">HAUTEUR DE COURSE</div>
      </div>
    </div>
  </section>

  <!-- PROCESS -->
  <div class="sec-hdr">
    <div class="sec-tag" id="t-ptag">Méthode de travail</div>
    <h2 class="sec-title" id="t-ptitle">DE LA MESURE À L'INSTALLATION</h2>
    <div class="sec-rule"></div>
  </div>
  <div class="process-row">
    <div class="proc-card">
      <div class="proc-bg-num">01</div>
      <div class="proc-ico">📐</div>
      <div class="proc-title" id="t-p1t">RELEVÉ DES COTES</div>
      <div class="proc-desc" id="t-p1d">Hauteur de course + largeur + profondeur du puits. Visite technique gratuite.</div>
      <div class="proc-arrow">›</div>
    </div>
    <div class="proc-card">
      <div class="proc-bg-num">02</div>
      <div class="proc-ico">💰</div>
      <div class="proc-title" id="t-p2t">ESTIMATION DES COÛTS</div>
      <div class="proc-desc" id="t-p2d">Calcul automatique basé sur les cours actuels de l'acier sur le marché algérien.</div>
      <div class="proc-arrow">›</div>
    </div>
    <div class="proc-card">
      <div class="proc-bg-num">03</div>
      <div class="proc-ico">🏗️</div>
      <div class="proc-title" id="t-p3t">CARCASSE & CABINE</div>
      <div class="proc-desc" id="t-p3d">Largeur cabine = largeur puits − (épaisseur rail × 2). Calcul précis intégré.</div>
      <div class="proc-arrow">›</div>
    </div>
    <div class="proc-card">
      <div class="proc-bg-num">04</div>
      <div class="proc-ico">✅</div>
      <div class="proc-title" id="t-p4t">MONTAGE & RÉCEPTION</div>
      <div class="proc-desc" id="t-p4d">Installation complète, tests de charge, câblage, certification et remise des clés.</div>
    </div>
  </div>
</div>

<!-- ══════════════════════════ SERVICES ══════════════════════════ -->
<div class="page" id="page-services">
  <div class="sec-hdr" style="padding-top:60px">
    <div class="sec-tag">Ce que nous faisons</div>
    <h2 class="sec-title">NOS SERVICES</h2>
    <div class="sec-rule"></div>
  </div>
  <div class="services-grid">
    <div class="svc-card">
      <div class="svc-ico">🏭</div>
      <div class="svc-name">Monte-Charge Industriel</div>
      <div class="svc-desc">Pour usines, entrepôts et sites de production nécessitant une capacité lourde.</div>
      <div class="svc-specs">
        <div class="svc-spec">Capacité: 500 kg – 15 000 kg</div>
        <div class="svc-spec">Hauteur: jusqu'à 30 m</div>
        <div class="svc-spec">Rails: T89 / T114 / T127</div>
        <div class="svc-spec">Structure acier soudée</div>
      </div>
    </div>
    <div class="svc-card">
      <div class="svc-ico">🏢</div>
      <div class="svc-name">Monte-Charge Commercial</div>
      <div class="svc-desc">Pour centres commerciaux, hôtels, résidences et complexes tertiaires.</div>
      <div class="svc-specs">
        <div class="svc-spec">Capacité: 200 kg – 3 000 kg</div>
        <div class="svc-spec">Finition inox ou laquée</div>
        <div class="svc-spec">Portes battantes / coulissantes</div>
        <div class="svc-spec">Conforme normes DZ</div>
      </div>
    </div>
    <div class="svc-card">
      <div class="svc-ico">🔧</div>
      <div class="svc-name">Maintenance & SAV</div>
      <div class="svc-desc">Contrats d'entretien préventif et interventions d'urgence 24h/7j sur toute l'Algérie.</div>
      <div class="svc-specs">
        <div class="svc-spec">Toutes marques / tous types</div>
        <div class="svc-spec">Pièces en stock</div>
        <div class="svc-spec">Rapport d'intervention</div>
        <div class="svc-spec">Garantie sur réparation</div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════ CALCULATOR ══════════════════════════ -->
<div class="page" id="page-calculator">
  <div class="sec-hdr" style="padding-top:60px">
    <div class="sec-tag">Outil de calcul</div>
    <h2 class="sec-title">CALCULATEUR DE DEVIS</h2>
    <div class="sec-rule"></div>
  </div>
  <div class="calc-wrap">
    <div class="calc-grid">

      <!-- PANEL A — Dimensions -->
      <div class="calc-panel">
        <div class="panel-title">📐 DIMENSIONS DU PUITS</div>

        <div class="field"><label>Hauteur de course</label>
          <div class="field-row"><input type="number" class="finput" id="i-h" value="6.00" min="0.5" max="30" step="0.1" oninput="calc()"><span class="unit">m</span></div></div>

        <div class="field"><label>Largeur du puits</label>
          <div class="field-row"><input type="number" class="finput" id="i-w" value="1.80" min="0.5" max="8" step="0.01" oninput="calc()"><span class="unit">m</span></div></div>

        <div class="field"><label>Profondeur du puits</label>
          <div class="field-row"><input type="number" class="finput" id="i-d" value="2.20" min="0.5" max="8" step="0.01" oninput="calc()"><span class="unit">m</span></div></div>

        <div class="field"><label>Charge maximale</label>
          <div class="field-row"><input type="number" class="finput" id="i-load" value="3000" min="100" max="15000" step="50" oninput="calc()"><span class="unit">kg</span></div></div>

        <!-- FREE RAIL INPUT + suggestions -->
        <div class="field">
          <label>Type de rail — saisie libre</label>
          <div style="position:relative;">
            <div class="field-row">
              <input type="text" class="finput" id="i-rail-text" placeholder="Ex: T114, T89, T127..."
                oninput="filterRail()" onfocus="showRailSugg()" onblur="hideRailSugg()" autocomplete="off">
            </div>
            <div id="rail-sugg" style="display:none;position:absolute;top:100%;left:0;right:0;z-index:60;background:var(--dark-mid);border:1px solid var(--blue-light);">
              <div class="rail-item" onmousedown="pickRail('T50',0.025,5.0,'t89',500)">
                <span style="color:var(--white)">Rail T50</span>
                <span style="font-family:var(--font-cond);font-size:11px;color:var(--gray)">ep. 25mm · max 500kg</span>
              </div>
              <div class="rail-item" onmousedown="pickRail('T70',0.035,7.0,'t89',1000)">
                <span style="color:var(--white)">Rail T70</span>
                <span style="font-family:var(--font-cond);font-size:11px;color:var(--gray)">ep. 35mm · max 1 000kg</span>
              </div>
              <div class="rail-item" onmousedown="pickRail('T89',0.045,8.9,'t89',2000)">
                <span style="color:var(--white)">Rail T89</span>
                <span style="font-family:var(--font-cond);font-size:11px;color:var(--gray)">ep. 45mm · max 2 000kg</span>
              </div>
              <div class="rail-item" onmousedown="pickRail('T114',0.056,13.0,'t114',5000)">
                <span style="color:var(--blue-light)">Rail T114 ★</span>
                <span style="font-family:var(--font-cond);font-size:11px;color:var(--gray)">ep. 56mm · max 5 000kg</span>
              </div>
              <div class="rail-item" onmousedown="pickRail('T127',0.063,16.5,'t127',10000)">
                <span style="color:var(--white)">Rail T127</span>
                <span style="font-family:var(--font-cond);font-size:11px;color:var(--gray)">ep. 63mm · max 10 000kg</span>
              </div>
              <div class="rail-item" onmousedown="pickRail('T140',0.070,20.0,'t127',15000)" style="border:none">
                <span style="color:var(--white)">Rail T140</span>
                <span style="font-family:var(--font-cond);font-size:11px;color:var(--gray)">ep. 70mm · max 15 000kg</span>
              </div>
            </div>
          </div>
          <div id="rail-status" style="font-family:var(--font-cond);font-size:10px;color:var(--blue-light);margin-top:5px;letter-spacing:1px;"></div>
        </div>

        <!-- Safety systems -->
        <div style="border-top:1px solid var(--border);padding-top:14px;margin-top:4px;">
          <div style="font-family:var(--font-cond);font-size:9px;letter-spacing:2px;color:var(--gray);margin-bottom:10px;">SYSTÈMES DE SÉCURITÉ INTÉGRÉS</div>
          <div style="display:flex;flex-wrap:wrap;gap:6px;">
            <span class="safety-chip">🔒 Parachute cabine</span>
            <span class="safety-chip">⚡ Fin de course ×2</span>
            <span class="safety-chip">🚪 Verrouillage porte</span>
            <span class="safety-chip">⚖️ Détect. surcharge</span>
            <span class="safety-chip">🔁 Limiteur vitesse</span>
            <span class="safety-chip">🚨 Alarme sonore</span>
            <span class="safety-chip">🛑 Tampon fosse</span>
            <span class="safety-chip">🌡️ Protect. thermique</span>
          </div>
        </div>

        <!-- 3D ISOMETRIC DIAGRAM -->
        <div class="carcass-box" style="margin-top:16px;">
          <div class="carcass-lbl">Schéma 3D isométrique — cabine dans le puits</div>
          <svg id="svg3d" viewBox="0 0 240 280" style="width:100%;overflow:visible;" xmlns="http://www.w3.org/2000/svg">
            <!-- Shaft outer -->
            <polygon points="30,100 150,100 190,60 70,60" fill="#0d1a30" stroke="#1a7fe8" stroke-width="1" opacity="0.7"/>
            <polygon points="30,100 30,230 150,230 150,100" fill="#0a1422" stroke="#1a7fe8" stroke-width="1" opacity="0.7"/>
            <polygon points="150,100 190,60 190,190 150,230" fill="#08101e" stroke="#1a7fe8" stroke-width="1" opacity="0.7"/>
            <!-- Rails front -->
            <rect x="30" y="100" width="9" height="130" fill="#1a7fe8" opacity="0.55"/>
            <rect x="141" y="100" width="9" height="130" fill="#1a7fe8" opacity="0.55"/>
            <!-- Rails top face -->
            <polygon points="30,100 39,100 79,60 70,60" fill="#1a7fe8" opacity="0.35"/>
            <polygon points="141,100 150,100 190,60 181,60" fill="#1a7fe8" opacity="0.35"/>
            <!-- Cabin front face -->
            <rect id="c3d-front" x="42" y="128" width="97" height="72" fill="rgba(26,127,232,0.09)" stroke="#2d9cff" stroke-width="1.8"/>
            <!-- Cabin top face -->
            <polygon id="c3d-top" points="42,128 139,128 169,98 72,98" fill="rgba(26,127,232,0.14)" stroke="#2d9cff" stroke-width="1.8"/>
            <!-- Cabin right face -->
            <polygon id="c3d-right" points="139,128 169,98 169,170 139,200" fill="rgba(8,16,30,0.85)" stroke="#2d9cff" stroke-width="1.8"/>

            <!-- ── DIMENSION ARROWS ── -->
            <!-- Width arrow (bottom) -->
            <line x1="30" y1="244" x2="150" y2="244" stroke="#2d9cff" stroke-width="1.2"/>
            <polygon points="30,241 30,247 22,244" fill="#2d9cff"/>
            <polygon points="150,241 150,247 158,244" fill="#2d9cff"/>
            <rect x="63" y="237" width="54" height="14" fill="#08101e"/>
            <text id="d3d-w" x="90" y="247.5" font-family="'Barlow Condensed'" font-size="10" fill="#2d9cff" text-anchor="middle">1.80 m</text>

            <!-- Height arrow (left) -->
            <line x1="14" y1="100" x2="14" y2="230" stroke="#2d9cff" stroke-width="1.2"/>
            <polygon points="11,100 17,100 14,92" fill="#2d9cff"/>
            <polygon points="11,230 17,230 14,238" fill="#2d9cff"/>
            <rect x="0" y="155" width="27" height="14" fill="#08101e"/>
            <text id="d3d-h" x="13.5" y="165" font-family="'Barlow Condensed'" font-size="10" fill="#2d9cff" text-anchor="middle">6.00 m</text>

            <!-- Depth arrow (diagonal top-right) -->
            <line x1="153" y1="98" x2="191" y2="60" stroke="#2d9cff" stroke-width="1.2"/>
            <polygon points="151,101 156,95 148,97" fill="#2d9cff"/>
            <polygon points="188,57 194,63 196,55" fill="#2d9cff"/>
            <rect x="158" y="72" width="36" height="14" fill="#08101e"/>
            <text id="d3d-d" x="176" y="82" font-family="'Barlow Condensed'" font-size="10" fill="#2d9cff" text-anchor="middle">2.20 m</text>

            <!-- Cabin net dims labels -->
            <text id="d3d-cw" x="90" y="167" font-family="'Barlow Condensed'" font-size="9" fill="#2d9cff" text-anchor="middle" opacity="0.9">L = — m</text>
            <text id="d3d-cd" x="155" y="138" font-family="'Barlow Condensed'" font-size="9" fill="#2d9cff" text-anchor="middle" transform="rotate(35,155,138)" opacity="0.9">P = — m</text>
          </svg>
        </div>
      </div>

      <!-- PANEL B — Steel Prices + Settings -->
      <div class="calc-panel">
        <div class="panel-title">📊 PRIX ACIER — MARCHÉ DZ</div>

        <div class="ticker-box">
          <div class="ticker-hdr">
            <span>السعر الحالي (دينار جزائري / للطن)</span>
            <div class="live-dot"></div>
          </div>
          <div class="tick-row"><span class="tick-name">حديد مستدير HA 10</span><span class="tick-price" id="p-ha10">—</span><span class="tick-ch up" id="c-ha10">—</span></div>
          <div class="tick-row"><span class="tick-name">حديد دائري HA 12</span><span class="tick-price" id="p-ha12">—</span><span class="tick-ch up" id="c-ha12">—</span></div>
          <div class="tick-row"><span class="tick-name">المظهر الجانبي / مسطح</span><span class="tick-price" id="p-prof">—</span><span class="tick-ch dn" id="c-prof">—</span></div>
          <div class="tick-row"><span class="tick-name">سكة حديد T89</span><span class="tick-price" id="p-t89">—</span><span class="tick-ch up" id="c-t89">—</span></div>
          <div class="tick-row"><span class="tick-name">سكة T114</span><span class="tick-price" id="p-t114">—</span><span class="tick-ch up" id="c-t114">—</span></div>
          <div class="tick-row"><span class="tick-name">السكة الجديدية T127</span><span class="tick-price" id="p-t127">—</span><span class="tick-ch dn" id="c-t127">—</span></div>
          <div class="tick-time" id="tick-time">⟳ Chargement...</div>
        </div>

        <div class="field"><label>Épaisseur tôle cabine</label>
          <div class="field-row"><input type="number" class="finput" id="i-sheet" value="3" min="2" max="12" step="0.5" oninput="calc()"><span class="unit">mm</span></div></div>

        <div class="field"><label>Nombre de niveaux / paliers</label>
          <div class="field-row"><input type="number" class="finput" id="i-floors" value="3" min="2" max="20" oninput="calc()"><span class="unit">niv.</span></div></div>

        <div class="field"><label>Type de motorisation</label>
          <div class="field-row">
            <select class="finput" id="i-motor" onchange="calc()">
              <option value="1">Treuil standard 50Hz</option>
              <option value="1.3">Variateur de fréquence (VFD)</option>
              <option value="1.6">Motorisation hydraulique</option>
            </select>
          </div>
        </div>

        <div class="field"><label>Câblage électrique inclus ?</label>
          <div class="field-row">
            <select class="finput" id="i-elec" onchange="calc()">
              <option value="1">Oui — inclus</option>
              <option value="0">Non — hors devis</option>
            </select>
          </div>
        </div>

        <button class="calc-btn" onclick="refreshPrices();calc()">↻ ACTUALISER LES PRIX & RECALCULER</button>
      </div>

      <!-- PANEL C — Results -->
      <div class="calc-panel">
        <div class="panel-title">✅ RÉSULTATS DU CALCUL</div>

        <!-- Cabin dimensions -->
        <div style="margin-bottom:14px;padding-bottom:12px;border-bottom:1px solid var(--border)">
          <div style="font-family:var(--font-cond);font-size:9px;letter-spacing:2px;color:var(--gray);margin-bottom:8px;">DIMENSIONS CABINE CALCULÉES</div>
          <div class="res-row"><span class="res-lbl">Largeur cabine nette</span><span class="res-val hi" id="r-cw">—</span></div>
          <div class="res-row"><span class="res-lbl">Profondeur cabine nette</span><span class="res-val hi" id="r-cd">—</span></div>
          <div class="res-row"><span class="res-lbl">Hauteur de course</span><span class="res-val" id="r-h">—</span></div>
          <div class="res-row"><span class="res-lbl">Surface cabine</span><span class="res-val" id="r-area">—</span></div>
          <div class="res-row"><span class="res-lbl">Rail sélectionné</span><span class="res-val" id="r-rail">—</span></div>
        </div>

        <!-- Motor result -->
        <div style="margin-bottom:14px;padding-bottom:12px;border-bottom:1px solid var(--border)">
          <div style="font-family:var(--font-cond);font-size:9px;letter-spacing:2px;color:var(--gray);margin-bottom:8px;">PUISSANCE MOTEUR CALCULÉE</div>
          <div style="background:rgba(46,204,113,0.07);border:1px solid rgba(46,204,113,0.3);padding:10px 12px;">
            <div class="res-row" style="border-color:rgba(46,204,113,0.15)"><span class="res-lbl">Puissance calculée</span><span class="res-val" id="r-motor-kw" style="color:#2ecc71">—</span></div>
            <div class="res-row" style="border-color:rgba(46,204,113,0.15)"><span class="res-lbl">Puissance recommandée</span><span class="res-val" id="r-motor-rec" style="color:#2ecc71">—</span></div>
            <div class="res-row" style="border-color:rgba(46,204,113,0.15)"><span class="res-lbl">Vitesse de levage</span><span class="res-val" id="r-speed">—</span></div>
            <div class="res-row" style="border:none"><span class="res-lbl">Type de treuil</span><span class="res-val" id="r-motor-type">—</span></div>
          </div>
        </div>

        <!-- Costs -->
        <div style="margin-bottom:14px;padding-bottom:12px;border-bottom:1px solid var(--border)">
          <div style="font-family:var(--font-cond);font-size:9px;letter-spacing:2px;color:var(--gray);margin-bottom:8px;">DÉTAIL DES COÛTS</div>
          <div class="res-row"><span class="res-lbl">Rails (paire × hauteur)</span><span class="res-val" id="r-rail-cost">—</span></div>
          <div class="res-row"><span class="res-lbl">Carcasse acier cabine</span><span class="res-val" id="r-steel-cost">—</span></div>
          <div class="res-row"><span class="res-lbl">Main d'œuvre & montage</span><span class="res-val" id="r-labor-cost">—</span></div>
          <div class="res-row"><span class="res-lbl">Moteur + électricité</span><span class="res-val" id="r-motor-cost">—</span></div>
          <div class="res-row"><span class="res-lbl">Systèmes de sécurité</span><span class="res-val" id="r-safety-cost">—</span></div>
        </div>

        <div class="res-total-box">
          <span class="res-total-lbl">COÛT TOTAL ESTIMÉ</span>
          <span class="res-total-val" id="r-total">—</span>
        </div>
        <div id="r-total-ct" style="font-family:var(--font-cond);font-size:11px;color:var(--blue-light);margin-top:6px;letter-spacing:1px;"></div>
        <div style="font-size:10px;color:var(--gray);font-family:var(--font-cond);letter-spacing:1px;margin-top:4px;line-height:1.6;">
          * Estimation indicative. Prix confirmé après visite technique sur site.
        </div>

        <button class="calc-btn" style="margin-top:16px" onclick="showPage('contact')">📋 DEMANDER UN DEVIS OFFICIEL</button>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════ CONTACT ══════════════════════════ -->
<div class="page" id="page-contact">
  <div class="contact-wrap">
    <div class="contact-left">
      <h2 class="contact-title">NOUS <span>CONTACTER</span></h2>
      <p style="font-size:14px;color:var(--gray);margin-bottom:30px;line-height:1.7;max-width:380px;">
        De la prise de mesures jusqu'à la réception des travaux, notre équipe Chihani vous accompagne à chaque étape.
      </p>
      <div class="c-detail"><div class="c-icon">📍</div><div class="c-text"><strong>Adresse</strong>Zone Industrielle, Oran — Algérie</div></div>
      <div class="c-detail"><div class="c-icon">📞</div><div class="c-text"><strong>Téléphone</strong>+213 (0)XX XX XX XX</div></div>
      <div class="c-detail"><div class="c-icon">📧</div><div class="c-text"><strong>Email</strong><a href="/cdn-cgi/l/email-protection" class="__cf_email__" data-cfemail="c0a3afaeb4a1a3b480a3a8a9a8a1aea9eda9aea4b5b3b4b2a9a1aceea4ba">[email&#160;protected]</a></div></div>
      <div class="c-detail"><div class="c-icon">🕐</div><div class="c-text"><strong>Horaires</strong>Dim – Jeu : 08h00 – 17h00<br>Sam : 08h00 – 12h00</div></div>
    </div>
    <div>
      <div style="font-family:var(--font-cond);font-size:12px;letter-spacing:3px;color:var(--blue-light);margin-bottom:16px;">FORMULAIRE DE DEVIS GRATUIT</div>
      <div class="contact-form">
        <div class="form-2col">
          <div class="field"><label>Prénom & Nom</label><input type="text" class="finput" placeholder="Votre nom"></div>
          <div class="field"><label>Entreprise</label><input type="text" class="finput" placeholder="Votre société"></div>
        </div>
        <div class="field"><label>Téléphone</label><input type="text" class="finput" placeholder="+213..."></div>
        <div class="field"><label>Wilaya</label>
          <select class="finput">
            <option>Sélectionner votre wilaya...</option>
            <option>31 – Oran</option><option>16 – Alger</option><option>25 – Constantine</option>
            <option>23 – Annaba</option><option>09 – Blida</option>
          </select>
        </div>
        <div class="field"><label>Type de projet</label>
          <select class="finput">
            <option>Monte-charge industriel</option>
            <option>Monte-charge commercial</option>
            <option>Maintenance / SAV</option><option>Autre</option>
          </select>
        </div>
        <div class="field"><label>Description du projet</label>
          <textarea class="finput" placeholder="Dimensions approximatives, nombre de niveaux, type de charge..."></textarea>
        </div>
        <button class="calc-btn" style="margin-top:0">📤 ENVOYER LA DEMANDE</button>
      </div>
    </div>
  </div>
</div>

<!-- FOOTER -->
<footer>
  <div class="footer-logo">
    <svg width="32" height="32" viewBox="0 0 100 100" fill="none">
      <path d="M50 8 C26 8 8 26 8 50 C8 74 26 92 50 92 C74 92 92 74 92 50 C92 36 85 24 74 16" stroke="#1a7fe8" stroke-width="14" stroke-linecap="round" fill="none"/>
      <path d="M50 22 C34 22 22 34 22 50 C22 66 34 78 50 78 C58 78 65 75 70 70" stroke="#1a7fe8" stroke-width="13" stroke-linecap="round" fill="none"/>
      <circle cx="62" cy="58" r="7" fill="#0f2d6b" stroke="#1a7fe8" stroke-width="2"/>
      <circle cx="62" cy="58" r="3" fill="#1a7fe8"/>
    </svg>
    <div class="logo-text">
      <span class="logo-name" style="font-size:16px">CHIHANI</span>
      <span class="logo-sub" style="font-size:9px">Industrial Solution</span>
    </div>
  </div>
  <span>© 2025 Chihani Industrial Solution. Tous droits réservés.</span>
  <span>Fabriqué en Algérie 🇩🇿</span>
</footer>

<!-- WF NAV -->
<div class="wf-panel">
  <div class="wf-panel-title">🗺 PAGES DU WIREFRAME</div>
  <div class="wf-btns">
    <button class="wf-btn active" onclick="showPage('home')" id="wb-home">Accueil</button>
    <button class="wf-btn" onclick="showPage('services')" id="wb-services">Services</button>
    <button class="wf-btn" onclick="showPage('calculator')" id="wb-calculator">Calculateur</button>
    <button class="wf-btn" onclick="showPage('contact')" id="wb-contact">Contact</button>
  </div>
</div>

<script>
/* ── PAGE NAV ── */
function showPage(p){
  document.querySelectorAll('.page').forEach(e=>e.classList.remove('active'));
  document.getElementById('page-'+p).classList.add('active');
  document.querySelectorAll('.nav-links a').forEach(a=>a.classList.remove('active'));
  const na=document.getElementById('nav-'+p); if(na) na.classList.add('active');
  document.querySelectorAll('.wf-btn').forEach(b=>b.classList.remove('active'));
  const wb=document.getElementById('wb-'+p); if(wb) wb.classList.add('active');
  if(p==='calculator'){ refreshPrices(); calc(); }
}

/* ── LANG ── */
const T={
  fr:{eyebrow:'Algérie — Industrie Lourde',h1a:'MONTE-CHARGES',h1b:'INDUSTRIELS',h1c:'SUR MESURE',
      desc:"Conception, fabrication et installation de monte-charges à grande capacité pour les entreprises algériennes.",
      cta1:'CALCULER MON DEVIS',cta2:'NOS SERVICES',k1:'Projets',k2:'Wilayas',k3:'Charge max',k4:"Ans d'exp.",
      schem:'SCHÉMA MONTE-CHARGE',cabin:'CABINE',dimw:'LARGEUR NETTE',dimh:'HAUTEUR DE COURSE',
      ptag:'Méthode de travail',ptitle:"DE LA MESURE À L'INSTALLATION",
      p1t:'RELEVÉ DES COTES',p1d:"Hauteur de course + largeur + profondeur du puits.",
      p2t:"ESTIMATION DES COÛTS",p2d:"Calcul automatique basé sur les cours actuels de l'acier.",
      p3t:"CARCASSE & CABINE",p3d:"Largeur cabine = largeur puits − (épaisseur rail × 2).",
      p4t:"MONTAGE & RÉCEPTION",p4d:"Installation, tests de charge, câblage, certification.",
      navcta:'DEVIS GRATUIT',dir:'ltr'},
  ar:{eyebrow:'الجزائر — الصناعة الثقيلة',h1a:'مصاعد',h1b:'صناعية',h1c:'على المقاس',
      desc:'تصميم وتصنيع وتركيب مصاعد شحن ثقيلة للشركات الجزائرية. حساب دقيق للأبعاد والتكاليف.',
      cta1:'احسب العرض',cta2:'خدماتنا',k1:'مشروع',k2:'ولاية',k3:'الحمولة',k4:'سنوات خبرة',
      schem:'مخطط المصعد',cabin:'الكابين',dimw:'العرض الصافي',dimh:'ارتفاع المسار',
      ptag:'منهجيتنا',ptitle:'من القياس إلى التركيب',
      p1t:'أخذ القياسات',p1d:'ارتفاع المسار، عرض وعمق البئر. زيارة تقنية مجانية.',
      p2t:'حساب التكاليف',p2d:'تقدير تلقائي بناءً على أسعار الحديد الجزائرية اليومية.',
      p3t:'تصميم الهيكل',p3d:'عرض الكابين = عرض البئر − (سماكة السكة × 2).',
      p4t:'التركيب والتسليم',p4d:'تركيب كامل، اختبار الحمولة، توصيل كهربائي، شهادة.',
      navcta:'طلب عرض',dir:'rtl'},
  en:{eyebrow:'Algeria — Heavy Industry',h1a:'HEAVY-DUTY',h1b:'FREIGHT LIFTS',h1c:'CUSTOM BUILT',
      desc:'Design, fabrication and installation of heavy-capacity freight elevators for Algerian businesses.',
      cta1:'CALCULATE MY QUOTE',cta2:'OUR SERVICES',k1:'Projects',k2:'Wilayas',k3:'Max load',k4:'Yrs exp.',
      schem:'LIFT SCHEMATIC',cabin:'CABIN',dimw:'NET WIDTH',dimh:'TRAVEL HEIGHT',
      ptag:'Our Process',ptitle:'FROM SURVEY TO INSTALLATION',
      p1t:'SITE SURVEY',p1d:'Travel height, shaft width & depth. Free technical visit.',
      p2t:'COST ESTIMATE',p2d:'Automatic calculation based on live Algerian steel market prices.',
      p3t:'CARCASS & CABIN',p3d:'Cabin width = shaft width − (rail thickness × 2).',
      p4t:'INSTALLATION & HANDOVER',p4d:'Full assembly, load tests, wiring, certification.',
      navcta:'FREE QUOTE',dir:'ltr'}
};
function setLang(l){
  const t=T[l];
  document.documentElement.setAttribute('dir',t.dir);
  document.querySelectorAll('.lang-btn').forEach(b=>b.classList.remove('active'));
  document.querySelector(`.lang-btn[onclick="setLang('${l}')"]`).classList.add('active');
  const s=(id,v)=>{const e=document.getElementById(id);if(e)e.textContent=v;};
  s('t-eyebrow',t.eyebrow);s('t-h1a',t.h1a);s('t-h1b',t.h1b);s('t-h1c',t.h1c);
  s('t-desc',t.desc);s('t-cta1',t.cta1);s('t-cta2',t.cta2);
  s('t-k1',t.k1);s('t-k2',t.k2);s('t-k3',t.k3);s('t-k4',t.k4);
  s('t-schem',t.schem);s('t-cabin',t.cabin);s('t-dimw',t.dimw);s('t-dimh',t.dimh);
  s('t-ptag',t.ptag);s('t-ptitle',t.ptitle);
  s('t-p1t',t.p1t);s('t-p1d',t.p1d);s('t-p2t',t.p2t);s('t-p2d',t.p2d);
  s('t-p3t',t.p3t);s('t-p3d',t.p3d);s('t-p4t',t.p4t);s('t-p4d',t.p4d);
  s('t-navcta',t.navcta);
  document.querySelectorAll('.nav-links a[data-'+l+']').forEach(a=>{a.textContent=a.getAttribute('data-'+l);});
}

/* ── RAIL FREE INPUT ── */
let curRailThick=0.056, curRailName='T114', curRailKgm=13.0, curRailPkey='t114';
function showRailSugg(){document.getElementById('rail-sugg').style.display='block';}
function hideRailSugg(){setTimeout(()=>{document.getElementById('rail-sugg').style.display='none';},180);}
function filterRail(){
  const v=document.getElementById('i-rail-text').value.toUpperCase().trim();
  document.querySelectorAll('.rail-item').forEach(el=>{
    el.style.display=el.textContent.toUpperCase().includes(v)?'flex':'none';
  });
  showRailSugg();
  const known=[['T140',0.070,20.0,'t127'],['T127',0.063,16.5,'t127'],
               ['T114',0.056,13.0,'t114'],['T89',0.045,8.9,'t89'],
               ['T70',0.035,7.0,'t89'],['T50',0.025,5.0,'t89']];
  for(const [n,t,k,p] of known){
    if(v.includes(n)){
      curRailThick=t; curRailName=n; curRailKgm=k; curRailPkey=p;
      document.getElementById('rail-status').textContent=
        '✓ '+n+' — ép. '+(t*1000|0)+'mm · '+k+' kg/m';
      calc(); break;
    }
  }
}
function pickRail(name,thick,kgm,pkey,cap){
  document.getElementById('i-rail-text').value=name;
  curRailThick=thick; curRailName=name; curRailKgm=kgm; curRailPkey=pkey;
  document.getElementById('rail-status').textContent=
    '✓ '+name+' — ép. '+(thick*1000|0)+'mm · '+kgm+' kg/m · max '+cap.toLocaleString()+' kg';
  document.getElementById('rail-sugg').style.display='none';
  calc();
}

/* ── STEEL PRICES (DZD) ── */
const base={ha10:148000,ha12:145000,prof:152000,t89:185000,t114:210000,t127:228000};
const fmt=new Intl.NumberFormat('fr-DZ');
function fmtDA(n){return fmt.format(Math.round(n))+' DA';}

function refreshPrices(){
  const fl=b=>b+Math.floor((Math.random()-.48)*b*.025);
  ['ha10','ha12','prof','t89','t114','t127'].forEach(k=>{
    const np=fl(base[k]), d=np-base[k], up=d>=0;
    document.getElementById('p-'+k).textContent=fmtDA(np);
    const ce=document.getElementById('c-'+k);
    ce.textContent=(up?'+':'')+Math.round(d/1000)+'K';
    ce.className='tick-ch '+(up?'up':'dn');
    base[k]=np;
  });
  document.getElementById('tick-time').textContent=
    '✓ Mise à jour: '+new Date().toLocaleTimeString('fr-DZ')+' — Marché local DZ';
}

/* ── CALCULATOR ── */
function calc(){
  const h    = parseFloat(document.getElementById('i-h').value)||6;
  const w    = parseFloat(document.getElementById('i-w').value)||1.80;
  const d    = parseFloat(document.getElementById('i-d').value)||2.20;
  const load = parseFloat(document.getElementById('i-load').value)||3000;
  const floors=parseInt(document.getElementById('i-floors').value)||3;
  const mf   = parseFloat(document.getElementById('i-motor').value)||1;
  const elec = parseInt(document.getElementById('i-elec').value)||1;

  const cw = +(w - curRailThick*2).toFixed(3);
  const cd = +(d - curRailThick*2).toFixed(3);
  const area= +(cw*cd).toFixed(3);

  // motor: P = (m*g*v)/(1000*η)
  const vSpeed = load<=2000?0.15:load<=5000?0.20:0.25;
  const pRaw   = (load*9.81*vSpeed)/(1000*0.75);
  const pRec   = Math.ceil(pRaw/1.5)*1.5;
  const motorNames={'1':'Treuil std. 50Hz','1.3':'Variateur (VFD)','1.6':'Hydraulique'};

  // costs
  const railM    = h*2;
  const costRail = (curRailKgm*railM/1000)*base[curRailPkey];
  const steelKg  = (cw*cd*(h*0.5)+(cw+cd)*2*h*0.05)*7.85*3/1000+load*0.10;
  const costSteel= (steelKg/1000)*base['prof'];
  const costLabor= 150000*(1+h/8)*(load/3000)*0.8*Math.max(1,floors*0.25);
  const costMotor= 280000*mf+(elec?100000:0)+floors*20000;
  const costSafety=80000+floors*8000;
  const total    = costRail+costSteel+costLabor+costMotor+costSafety;
  const totalCt  = Math.round(total*100);

  const s=(id,v)=>{const e=document.getElementById(id);if(e)e.textContent=v;};
  s('r-cw',   cw.toFixed(3)+' m');
  s('r-cd',   cd.toFixed(3)+' m');
  s('r-h',    h.toFixed(2)+' m');
  s('r-area', area.toFixed(3)+' m²');
  s('r-rail', curRailName+' ('+Math.round(curRailThick*1000)+' mm)');
  s('r-motor-kw',  pRaw.toFixed(2)+' kW');
  s('r-motor-rec', pRec.toFixed(1)+' kW');
  s('r-speed',     (vSpeed*60).toFixed(1)+' m/min');
  s('r-motor-type',motorNames[String(mf)]||'Standard');
  s('r-rail-cost',   fmtDA(costRail));
  s('r-steel-cost',  fmtDA(costSteel));
  s('r-labor-cost',  fmtDA(costLabor));
  s('r-motor-cost',  fmtDA(costMotor));
  s('r-safety-cost', fmtDA(costSafety));
  s('r-total', fmtDA(total));
  s('r-total-ct','≈ '+fmt.format(totalCt)+' centimes');

  // update 3D SVG dimension labels
  s('d3d-w', w.toFixed(2)+' m');
  s('d3d-h', h.toFixed(2)+' m');
  s('d3d-d', d.toFixed(2)+' m');
  s('d3d-cw','L = '+cw.toFixed(2)+' m');
  s('d3d-cd','P = '+cd.toFixed(2)+' m');
}

/* ── INIT ── */
window.onload=()=>{
  document.getElementById('i-rail-text').value='T114';
  document.getElementById('rail-status').textContent='✓ T114 — ép. 56mm · 13.0 kg/m · max 5 000 kg';
  refreshPrices();
  calc();
  setInterval(()=>{
    if(document.getElementById('page-calculator').classList.contains('active')){
      refreshPrices(); calc();
    }
  },40000);
};
</script>
</body>
</html>
