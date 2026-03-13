# Nexus-AI
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nexus AI — Intelligent Automation Platform</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --bg: #080c14;
    --bg2: #0d1220;
    --bg3: #111827;
    --accent: #4f8eff;
    --accent2: #a78bfa;
    --accent3: #34d399;
    --text: #f0f4ff;
    --muted: #7a8aab;
    --border: rgba(255,255,255,0.07);
    --card: rgba(255,255,255,0.04);
    --glow: rgba(79,142,255,0.15);
  }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--bg);
    color: var(--text);
    overflow-x: hidden;
    line-height: 1.6;
  }

  /* ─── GRID NOISE BG ─── */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image:
      linear-gradient(rgba(79,142,255,0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(79,142,255,0.03) 1px, transparent 1px);
    background-size: 48px 48px;
    pointer-events: none;
    z-index: 0;
  }

  /* ─── NAV ─── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 5%;
    height: 68px;
    background: rgba(8,12,20,0.85);
    backdrop-filter: blur(16px);
    border-bottom: 1px solid var(--border);
  }

  .logo {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: 22px;
    letter-spacing: -0.5px;
    color: var(--text);
    text-decoration: none;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .logo-mark {
    width: 28px; height: 28px;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    border-radius: 8px;
    display: grid;
    place-items: center;
  }

  .logo-mark svg { width: 16px; height: 16px; fill: white; }

  .nav-links {
    display: flex;
    gap: 36px;
    list-style: none;
  }

  .nav-links a {
    color: var(--muted);
    text-decoration: none;
    font-size: 14px;
    font-weight: 400;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--text); }

  .nav-actions { display: flex; gap: 12px; align-items: center; }

  .btn-ghost {
    background: transparent;
    border: 1px solid var(--border);
    color: var(--muted);
    padding: 8px 20px;
    border-radius: 8px;
    font-family: 'DM Sans', sans-serif;
    font-size: 14px;
    cursor: pointer;
    transition: all 0.2s;
    text-decoration: none;
  }
  .btn-ghost:hover { border-color: var(--accent); color: var(--accent); }

  .btn-primary {
    background: var(--accent);
    border: none;
    color: white;
    padding: 9px 22px;
    border-radius: 8px;
    font-family: 'DM Sans', sans-serif;
    font-size: 14px;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.2s;
    text-decoration: none;
    display: inline-block;
    position: relative;
    overflow: hidden;
  }
  .btn-primary::after {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, rgba(255,255,255,0.15), transparent);
    opacity: 0;
    transition: opacity 0.2s;
  }
  .btn-primary:hover::after { opacity: 1; }
  .btn-primary:hover { transform: translateY(-1px); box-shadow: 0 6px 24px rgba(79,142,255,0.35); }

  /* ─── HERO ─── */
  .hero {
    position: relative;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 120px 5% 80px;
    overflow: hidden;
    z-index: 1;
  }

  .hero-orbs {
    position: absolute;
    inset: 0;
    pointer-events: none;
    overflow: hidden;
  }

  .orb {
    position: absolute;
    border-radius: 50%;
    filter: blur(100px);
    opacity: 0.18;
    animation: drift 12s ease-in-out infinite;
  }
  .orb-1 { width: 600px; height: 600px; background: var(--accent); top: -200px; left: -100px; animation-delay: 0s; }
  .orb-2 { width: 500px; height: 500px; background: var(--accent2); top: 100px; right: -150px; animation-delay: -4s; }
  .orb-3 { width: 400px; height: 400px; background: var(--accent3); bottom: -100px; left: 30%; animation-delay: -8s; }

  @keyframes drift {
    0%, 100% { transform: translate(0, 0) scale(1); }
    33% { transform: translate(30px, -20px) scale(1.05); }
    66% { transform: translate(-20px, 30px) scale(0.95); }
  }

  .hero-badge {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: rgba(79,142,255,0.1);
    border: 1px solid rgba(79,142,255,0.3);
    border-radius: 100px;
    padding: 6px 16px;
    font-size: 13px;
    color: var(--accent);
    margin-bottom: 28px;
    animation: fadeUp 0.6s ease both;
  }

  .badge-dot {
    width: 6px; height: 6px;
    background: var(--accent3);
    border-radius: 50%;
    animation: pulse 2s ease infinite;
  }

  @keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.5; transform: scale(0.8); }
  }

  .hero-title {
    font-family: 'Syne', sans-serif;
    font-size: clamp(40px, 7vw, 80px);
    font-weight: 800;
    line-height: 1.05;
    letter-spacing: -2px;
    margin-bottom: 24px;
    animation: fadeUp 0.6s 0.1s ease both;
  }

  .hero-title .gradient-text {
    background: linear-gradient(90deg, var(--accent), var(--accent2));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .hero-sub {
    font-size: clamp(16px, 2vw, 20px);
    color: var(--muted);
    max-width: 560px;
    margin: 0 auto 40px;
    font-weight: 300;
    line-height: 1.7;
    animation: fadeUp 0.6s 0.2s ease both;
  }

  .hero-cta {
    display: flex;
    gap: 14px;
    justify-content: center;
    flex-wrap: wrap;
    animation: fadeUp 0.6s 0.3s ease both;
  }

  .btn-large {
    padding: 14px 32px;
    font-size: 16px;
    border-radius: 10px;
  }

  .hero-stats {
    display: flex;
    gap: 48px;
    justify-content: center;
    margin-top: 72px;
    flex-wrap: wrap;
    animation: fadeUp 0.6s 0.4s ease both;
  }

  .stat-item { text-align: center; }
  .stat-value {
    font-family: 'Syne', sans-serif;
    font-size: 32px;
    font-weight: 700;
    background: linear-gradient(90deg, var(--text), var(--muted));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  .stat-label { font-size: 13px; color: var(--muted); margin-top: 4px; }

  /* ─── MARQUEE ─── */
  .marquee-section {
    padding: 32px 0;
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
    background: var(--bg2);
    overflow: hidden;
    position: relative;
    z-index: 1;
  }

  .marquee-track {
    display: flex;
    gap: 64px;
    animation: marquee 25s linear infinite;
    width: max-content;
  }

  .marquee-item {
    display: flex;
    align-items: center;
    gap: 10px;
    color: var(--muted);
    font-size: 14px;
    font-weight: 500;
    white-space: nowrap;
    letter-spacing: 0.5px;
    text-transform: uppercase;
  }

  .marquee-icon {
    width: 20px; height: 20px;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 6px;
    display: grid;
    place-items: center;
    font-size: 10px;
  }

  @keyframes marquee {
    from { transform: translateX(0); }
    to { transform: translateX(-50%); }
  }

  /* ─── SECTIONS ─── */
  section { position: relative; z-index: 1; }

  .section-label {
    display: inline-block;
    font-size: 12px;
    font-weight: 500;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--accent);
    margin-bottom: 12px;
  }

  .section-title {
    font-family: 'Syne', sans-serif;
    font-size: clamp(28px, 4vw, 44px);
    font-weight: 700;
    letter-spacing: -1px;
    line-height: 1.15;
    margin-bottom: 16px;
  }

  .section-desc {
    color: var(--muted);
    font-size: 17px;
    max-width: 500px;
    line-height: 1.7;
    font-weight: 300;
  }

  /* ─── FEATURES ─── */
  .features {
    padding: 100px 5%;
  }

  .features-header {
    margin-bottom: 64px;
  }

  .features-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 20px;
  }

  .feat-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 32px;
    transition: all 0.3s;
    cursor: default;
    position: relative;
    overflow: hidden;
  }

  .feat-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--accent), transparent);
    opacity: 0;
    transition: opacity 0.3s;
  }

  .feat-card:hover { border-color: rgba(79,142,255,0.3); transform: translateY(-4px); background: rgba(255,255,255,0.06); }
  .feat-card:hover::before { opacity: 1; }

  .feat-icon {
    width: 48px; height: 48px;
    border-radius: 12px;
    display: grid;
    place-items: center;
    margin-bottom: 20px;
    font-size: 22px;
  }

  .feat-title {
    font-family: 'Syne', sans-serif;
    font-size: 18px;
    font-weight: 600;
    margin-bottom: 10px;
  }

  .feat-desc { font-size: 14px; color: var(--muted); line-height: 1.7; }

  .feat-tag {
    display: inline-block;
    margin-top: 20px;
    font-size: 11px;
    font-weight: 500;
    letter-spacing: 1px;
    text-transform: uppercase;
    padding: 4px 10px;
    border-radius: 100px;
  }

  /* ─── DASHBOARD PREVIEW ─── */
  .dashboard-section {
    padding: 100px 5%;
    background: var(--bg2);
  }

  .dash-layout {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 48px;
    align-items: center;
    margin-top: 64px;
  }

  .dash-ui {
    background: var(--bg3);
    border: 1px solid var(--border);
    border-radius: 16px;
    overflow: hidden;
    position: relative;
  }

  .dash-topbar {
    display: flex;
    align-items: center;
    gap: 6px;
    padding: 14px 18px;
    border-bottom: 1px solid var(--border);
    background: rgba(255,255,255,0.02);
  }

  .dash-dot { width: 10px; height: 10px; border-radius: 50%; }

  .dash-body { padding: 20px; }

  .dash-metrics {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 12px;
    margin-bottom: 16px;
  }

  .dash-metric {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 14px;
  }

  .dash-metric-val {
    font-family: 'Syne', sans-serif;
    font-size: 22px;
    font-weight: 700;
    margin-bottom: 4px;
  }

  .dash-metric-label { font-size: 11px; color: var(--muted); }

  .dash-chart {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 16px;
    margin-bottom: 16px;
    height: 120px;
    overflow: hidden;
  }

  .chart-bars {
    display: flex;
    align-items: flex-end;
    gap: 6px;
    height: 80px;
    margin-top: 12px;
  }

  .chart-bar {
    flex: 1;
    background: linear-gradient(180deg, var(--accent) 0%, rgba(79,142,255,0.2) 100%);
    border-radius: 4px 4px 0 0;
    transition: height 1s ease;
  }

  .dash-table {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    overflow: hidden;
  }

  .dash-table-row {
    display: flex;
    align-items: center;
    padding: 10px 14px;
    font-size: 12px;
    border-bottom: 1px solid var(--border);
    gap: 12px;
  }

  .dash-table-row:last-child { border-bottom: none; }

  .row-dot { width: 8px; height: 8px; border-radius: 50%; flex-shrink: 0; }
  .row-name { flex: 1; color: var(--text); }
  .row-val { color: var(--muted); }
  .row-badge {
    font-size: 10px;
    padding: 2px 8px;
    border-radius: 100px;
    font-weight: 500;
  }

  /* ─── RIGHT SIDE ─── */
  .dash-text .section-desc { margin-bottom: 32px; }

  .feature-list { list-style: none; display: flex; flex-direction: column; gap: 16px; }

  .feature-list li {
    display: flex;
    align-items: flex-start;
    gap: 12px;
    font-size: 15px;
    color: var(--muted);
  }

  .check-icon {
    width: 20px; height: 20px;
    border-radius: 50%;
    background: rgba(52,211,153,0.15);
    border: 1px solid rgba(52,211,153,0.3);
    display: grid;
    place-items: center;
    flex-shrink: 0;
    margin-top: 2px;
  }

  .check-icon svg { width: 10px; height: 10px; stroke: var(--accent3); fill: none; stroke-width: 2.5; }

  /* ─── HOW IT WORKS ─── */
  .how-section { padding: 100px 5%; }

  .how-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 0;
    margin-top: 64px;
    position: relative;
  }

  .how-grid::before {
    content: '';
    position: absolute;
    top: 36px; left: 10%;
    right: 10%;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--accent), var(--accent2), var(--accent3), transparent);
    opacity: 0.3;
  }

  .how-step {
    text-align: center;
    padding: 0 24px;
    position: relative;
  }

  .step-num {
    width: 72px; height: 72px;
    border-radius: 50%;
    background: var(--bg2);
    border: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 0 auto 24px;
    font-family: 'Syne', sans-serif;
    font-size: 24px;
    font-weight: 700;
    position: relative;
    z-index: 1;
  }

  .step-title {
    font-family: 'Syne', sans-serif;
    font-size: 17px;
    font-weight: 600;
    margin-bottom: 10px;
  }

  .step-desc { font-size: 14px; color: var(--muted); line-height: 1.6; }

  /* ─── PRICING ─── */
  .pricing { padding: 100px 5%; background: var(--bg2); }

  .pricing-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 24px;
    margin-top: 64px;
    max-width: 1000px;
  }

  .price-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 36px;
    position: relative;
    transition: transform 0.3s;
  }

  .price-card:hover { transform: translateY(-6px); }

  .price-card.featured {
    border-color: rgba(79,142,255,0.5);
    background: rgba(79,142,255,0.07);
  }

  .popular-badge {
    position: absolute;
    top: -12px; left: 50%;
    transform: translateX(-50%);
    background: var(--accent);
    color: white;
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 1px;
    text-transform: uppercase;
    padding: 4px 16px;
    border-radius: 100px;
    white-space: nowrap;
  }

  .plan-name {
    font-size: 13px;
    font-weight: 500;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: var(--muted);
    margin-bottom: 16px;
  }

  .plan-price {
    font-family: 'Syne', sans-serif;
    font-size: 52px;
    font-weight: 800;
    letter-spacing: -2px;
    line-height: 1;
    margin-bottom: 4px;
  }

  .plan-price span { font-size: 22px; vertical-align: top; margin-top: 10px; display: inline-block; font-weight: 500; }

  .plan-period { font-size: 13px; color: var(--muted); margin-bottom: 28px; }

  .plan-divider {
    height: 1px;
    background: var(--border);
    margin-bottom: 24px;
  }

  .plan-features { list-style: none; display: flex; flex-direction: column; gap: 12px; margin-bottom: 32px; }

  .plan-features li {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 14px;
    color: var(--muted);
  }

  .plan-features li .check { color: var(--accent3); font-size: 16px; }

  .btn-plan {
    width: 100%;
    padding: 14px;
    border-radius: 10px;
    font-family: 'DM Sans', sans-serif;
    font-size: 15px;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.2s;
    text-align: center;
  }

  .btn-plan-outline {
    background: transparent;
    border: 1px solid var(--border);
    color: var(--text);
  }
  .btn-plan-outline:hover { border-color: var(--accent); color: var(--accent); background: rgba(79,142,255,0.05); }

  .btn-plan-filled {
    background: var(--accent);
    border: none;
    color: white;
  }
  .btn-plan-filled:hover { background: #6aa0ff; box-shadow: 0 6px 24px rgba(79,142,255,0.4); }

  /* ─── TESTIMONIALS ─── */
  .testimonials { padding: 100px 5%; }

  .testi-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 24px;
    margin-top: 64px;
  }

  .testi-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 28px;
    transition: border-color 0.3s;
  }
  .testi-card:hover { border-color: rgba(79,142,255,0.3); }

  .testi-quote {
    font-size: 15px;
    color: var(--muted);
    line-height: 1.7;
    margin-bottom: 24px;
    font-style: italic;
  }

  .testi-author {
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .testi-avatar {
    width: 40px; height: 40px;
    border-radius: 50%;
    display: grid;
    place-items: center;
    font-size: 14px;
    font-weight: 700;
    font-family: 'Syne', sans-serif;
  }

  .testi-name { font-size: 14px; font-weight: 500; }
  .testi-role { font-size: 12px; color: var(--muted); }

  .stars { color: #fbbf24; font-size: 13px; margin-bottom: 12px; }

  /* ─── CTA SECTION ─── */
  .cta-section {
    padding: 120px 5%;
    text-align: center;
    position: relative;
    overflow: hidden;
  }

  .cta-section::before {
    content: '';
    position: absolute;
    width: 600px; height: 600px;
    background: radial-gradient(circle, rgba(79,142,255,0.1) 0%, transparent 70%);
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
  }

  .cta-section .section-title { font-size: clamp(32px, 5vw, 56px); max-width: 700px; margin: 0 auto 20px; }
  .cta-section .section-desc { margin: 0 auto 40px; }

  /* ─── FOOTER ─── */
  footer {
    background: var(--bg2);
    border-top: 1px solid var(--border);
    padding: 60px 5% 40px;
  }

  .footer-grid {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr 1fr;
    gap: 48px;
    margin-bottom: 48px;
  }

  .footer-brand .logo { margin-bottom: 16px; }
  .footer-brand p { font-size: 14px; color: var(--muted); line-height: 1.7; max-width: 280px; }

  .footer-col h4 {
    font-size: 13px;
    font-weight: 600;
    letter-spacing: 1px;
    text-transform: uppercase;
    color: var(--text);
    margin-bottom: 16px;
  }

  .footer-col ul { list-style: none; display: flex; flex-direction: column; gap: 10px; }
  .footer-col ul li a { font-size: 14px; color: var(--muted); text-decoration: none; transition: color 0.2s; }
  .footer-col ul li a:hover { color: var(--text); }

  .footer-bottom {
    border-top: 1px solid var(--border);
    padding-top: 28px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    font-size: 13px;
    color: var(--muted);
    flex-wrap: wrap;
    gap: 12px;
  }

  .footer-socials { display: flex; gap: 12px; }

  .social-btn {
    width: 36px; height: 36px;
    border: 1px solid var(--border);
    border-radius: 8px;
    display: grid;
    place-items: center;
    color: var(--muted);
    text-decoration: none;
    font-size: 14px;
    transition: all 0.2s;
  }
  .social-btn:hover { border-color: var(--accent); color: var(--accent); }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .fade-in {
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.6s ease, transform 0.6s ease;
  }
  .fade-in.visible { opacity: 1; transform: translateY(0); }

  /* ─── MOBILE ─── */
  @media (max-width: 768px) {
    .nav-links { display: none; }
    .dash-layout { grid-template-columns: 1fr; }
    .footer-grid { grid-template-columns: 1fr 1fr; }
    .how-grid::before { display: none; }
    .hero-stats { gap: 28px; }
    .pricing-grid { grid-template-columns: 1fr; max-width: 400px; }
  }
</style>
</head>
<body>

<!-- ─── NAV ─── -->
<nav>
  <a href="#" class="logo">
    <div class="logo-mark">
      <svg viewBox="0 0 16 16"><path d="M8 1L14 4.5V11.5L8 15L2 11.5V4.5L8 1Z"/></svg>
    </div>
    Nexus<span style="color:var(--accent)">AI</span>
  </a>
  <ul class="nav-links">
    <li><a href="#features">Features</a></li>
    <li><a href="#dashboard">Platform</a></li>
    <li><a href="#how">How it works</a></li>
    <li><a href="#pricing">Pricing</a></li>
    <li><a href="#testimonials">Reviews</a></li>
  </ul>
  <div class="nav-actions">
    <a href="login.html" class="btn-ghost">Sign in</a>
    <a href="#" class="btn-primary">Get started free</a>
  </div>
</nav>

<!-- ─── HERO ─── -->
<section class="hero">
  <div class="hero-orbs">
    <div class="orb orb-1"></div>
    <div class="orb orb-2"></div>
    <div class="orb orb-3"></div>
  </div>
  <div>
    <div class="hero-badge">
      <div class="badge-dot"></div>
      Now with GPT-4o + Claude integration
    </div>
    <h1 class="hero-title">
      Build smarter workflows<br>with <span class="gradient-text">AI automation</span>
    </h1>
    <p class="hero-sub">
      Nexus AI transforms your business operations with intelligent automation, real-time analytics, and adaptive AI agents — deployed in minutes.
    </p>
    <div class="hero-cta">
      <a href="#" class="btn-primary btn-large">Start for free →</a>
      <a href="#dashboard" class="btn-ghost btn-large">View demo</a>
    </div>
    <div class="hero-stats">
      <div class="stat-item">
        <div class="stat-value">98.7%</div>
        <div class="stat-label">Uptime SLA</div>
      </div>
      <div class="stat-item">
        <div class="stat-value">12K+</div>
        <div class="stat-label">Companies using Nexus</div>
      </div>
      <div class="stat-item">
        <div class="stat-value">4.2B</div>
        <div class="stat-label">API calls / month</div>
      </div>
      <div class="stat-item">
        <div class="stat-value">&lt;50ms</div>
        <div class="stat-label">Avg response time</div>
      </div>
    </div>
  </div>
</section>

<!-- ─── MARQUEE ─── -->
<div class="marquee-section">
  <div class="marquee-track" id="marquee">
    <div class="marquee-item"><div class="marquee-icon">✦</div> Automated Pipelines</div>
    <div class="marquee-item"><div class="marquee-icon">◆</div> Real-Time Analytics</div>
    <div class="marquee-item"><div class="marquee-icon">◈</div> AI Copilot</div>
    <div class="marquee-item"><div class="marquee-icon">✦</div> Smart Routing</div>
    <div class="marquee-item"><div class="marquee-icon">◆</div> Auto-Scaling</div>
    <div class="marquee-item"><div class="marquee-icon">◈</div> SOC 2 Certified</div>
    <div class="marquee-item"><div class="marquee-icon">✦</div> 200+ Integrations</div>
    <div class="marquee-item"><div class="marquee-icon">◆</div> Vector Search</div>
    <div class="marquee-item"><div class="marquee-icon">◈</div> Fine-Tuning API</div>
    <div class="marquee-item"><div class="marquee-icon">✦</div> Automated Pipelines</div>
    <div class="marquee-item"><div class="marquee-icon">◆</div> Real-Time Analytics</div>
    <div class="marquee-item"><div class="marquee-icon">◈</div> AI Copilot</div>
    <div class="marquee-item"><div class="marquee-icon">✦</div> Smart Routing</div>
    <div class="marquee-item"><div class="marquee-icon">◆</div> Auto-Scaling</div>
    <div class="marquee-item"><div class="marquee-icon">◈</div> SOC 2 Certified</div>
    <div class="marquee-item"><div class="marquee-icon">✦</div> 200+ Integrations</div>
    <div class="marquee-item"><div class="marquee-icon">◆</div> Vector Search</div>
    <div class="marquee-item"><div class="marquee-icon">◈</div> Fine-Tuning API</div>
  </div>
</div>

<!-- ─── FEATURES ─── -->
<section id="features" class="features">
  <div class="features-header fade-in">
    <span class="section-label">Features</span>
    <h2 class="section-title">Everything you need<br>to scale with AI</h2>
    <p class="section-desc">A unified platform for building, deploying, and monitoring AI-powered workflows at enterprise scale.</p>
  </div>
  <div class="features-grid">
    <div class="feat-card fade-in">
      <div class="feat-icon" style="background:rgba(79,142,255,0.12)">🤖</div>
      <div class="feat-title">AI Agent Builder</div>
      <div class="feat-desc">Drag-and-drop interface to compose multi-step AI agents. Connect models, tools, and APIs without writing a single line of code.</div>
      <span class="feat-tag" style="background:rgba(79,142,255,0.1);color:var(--accent)">New</span>
    </div>
    <div class="feat-card fade-in">
      <div class="feat-icon" style="background:rgba(167,139,250,0.12)">⚡</div>
      <div class="feat-title">Real-Time Inference</div>
      <div class="feat-desc">Sub-50ms latency for inference requests across 12 global regions. Automatic failover and load balancing built in.</div>
      <span class="feat-tag" style="background:rgba(167,139,250,0.1);color:var(--accent2)">Core</span>
    </div>
    <div class="feat-card fade-in">
      <div class="feat-icon" style="background:rgba(52,211,153,0.12)">📊</div>
      <div class="feat-title">Analytics & Observability</div>
      <div class="feat-desc">Full-stack observability with token usage, cost tracking, latency histograms, and anomaly detection alerts.</div>
      <span class="feat-tag" style="background:rgba(52,211,153,0.1);color:var(--accent3)">Popular</span>
    </div>
    <div class="feat-card fade-in">
      <div class="feat-icon" style="background:rgba(251,191,36,0.12)">🔒</div>
      <div class="feat-title">Enterprise Security</div>
      <div class="feat-desc">SOC 2 Type II, GDPR, HIPAA compliant. Data never leaves your VPC with private deployment options.</div>
      <span class="feat-tag" style="background:rgba(251,191,36,0.1);color:#fbbf24">Enterprise</span>
    </div>
    <div class="feat-card fade-in">
      <div class="feat-icon" style="background:rgba(79,142,255,0.12)">🔗</div>
      <div class="feat-title">200+ Integrations</div>
      <div class="feat-desc">Connect Slack, Salesforce, HubSpot, Notion, Zapier, GitHub and hundreds more with one-click integrations.</div>
      <span class="feat-tag" style="background:rgba(79,142,255,0.1);color:var(--accent)">Ecosystem</span>
    </div>
    <div class="feat-card fade-in">
      <div class="feat-icon" style="background:rgba(167,139,250,0.12)">🧠</div>
      <div class="feat-title">Fine-Tuning Studio</div>
      <div class="feat-desc">Train custom models on your proprietary data with a simple UI. RLHF support and automatic evaluation pipelines.</div>
      <span class="feat-tag" style="background:rgba(167,139,250,0.1);color:var(--accent2)">Advanced</span>
    </div>
  </div>
</section>

<!-- ─── DASHBOARD ─── -->
<section id="dashboard" class="dashboard-section">
  <div class="fade-in">
    <span class="section-label">Platform</span>
    <h2 class="section-title">A command center<br>for your AI stack</h2>
  </div>
  <div class="dash-layout">
    <div class="dash-ui fade-in">
      <div class="dash-topbar">
        <div class="dash-dot" style="background:#ff5f56"></div>
        <div class="dash-dot" style="background:#ffbd2e"></div>
        <div class="dash-dot" style="background:#27c93f"></div>
        <span style="font-size:12px;color:var(--muted);margin-left:12px;">Nexus Dashboard — Production</span>
      </div>
      <div class="dash-body">
        <div class="dash-metrics">
          <div class="dash-metric">
            <div class="dash-metric-val" style="color:var(--accent)">4.2B</div>
            <div class="dash-metric-label">Requests / mo</div>
          </div>
          <div class="dash-metric">
            <div class="dash-metric-val" style="color:var(--accent3)">99.97%</div>
            <div class="dash-metric-label">Uptime</div>
          </div>
          <div class="dash-metric">
            <div class="dash-metric-val" style="color:var(--accent2)">$1.24</div>
            <div class="dash-metric-label">Cost / 1M tokens</div>
          </div>
        </div>
        <div class="dash-chart">
          <div style="font-size:11px;color:var(--muted);">API Requests — Last 7 days</div>
          <div class="chart-bars">
            <div class="chart-bar" style="height:55%"></div>
            <div class="chart-bar" style="height:70%"></div>
            <div class="chart-bar" style="height:60%"></div>
            <div class="chart-bar" style="height:85%"></div>
            <div class="chart-bar" style="height:72%"></div>
            <div class="chart-bar" style="height:90%"></div>
            <div class="chart-bar" style="height:78%"></div>
          </div>
        </div>
        <div class="dash-table">
          <div class="dash-table-row" style="background:rgba(255,255,255,0.02)">
            <span style="font-size:11px;color:var(--muted);flex:1">Agent</span>
            <span style="font-size:11px;color:var(--muted)">Requests</span>
            <span style="font-size:11px;color:var(--muted);width:60px;text-align:right">Status</span>
          </div>
          <div class="dash-table-row">
            <div class="row-dot" style="background:var(--accent3)"></div>
            <div class="row-name">support-agent-v2</div>
            <div class="row-val">128K</div>
            <span class="row-badge" style="background:rgba(52,211,153,0.1);color:var(--accent3)">Active</span>
          </div>
          <div class="dash-table-row">
            <div class="row-dot" style="background:var(--accent)"></div>
            <div class="row-name">sales-copilot</div>
            <div class="row-val">94K</div>
            <span class="row-badge" style="background:rgba(79,142,255,0.1);color:var(--accent)">Active</span>
          </div>
          <div class="dash-table-row">
            <div class="row-dot" style="background:var(--accent2)"></div>
            <div class="row-name">data-extractor</div>
            <div class="row-val">61K</div>
            <span class="row-badge" style="background:rgba(167,139,250,0.1);color:var(--accent2)">Active</span>
          </div>
          <div class="dash-table-row">
            <div class="row-dot" style="background:#fbbf24"></div>
            <div class="row-name">email-classifier</div>
            <div class="row-val">32K</div>
            <span class="row-badge" style="background:rgba(251,191,36,0.1);color:#fbbf24">Staging</span>
          </div>
        </div>
      </div>
    </div>
    <div class="dash-text fade-in">
      <span class="section-label">Live dashboard</span>
      <h2 class="section-title">Monitor everything,<br>in real time</h2>
      <p class="section-desc">Get a bird's eye view of all your AI agents, costs, latency, and errors from a single unified dashboard.</p>
      <ul class="feature-list">
        <li>
          <div class="check-icon"><svg viewBox="0 0 10 10"><polyline points="1,5 4,8 9,2"/></svg></div>
          Real-time token usage and cost attribution per agent
        </li>
        <li>
          <div class="check-icon"><svg viewBox="0 0 10 10"><polyline points="1,5 4,8 9,2"/></svg></div>
          P50/P95/P99 latency tracking with automated alerts
        </li>
        <li>
          <div class="check-icon"><svg viewBox="0 0 10 10"><polyline points="1,5 4,8 9,2"/></svg></div>
          One-click rollback and A/B testing for model versions
        </li>
        <li>
          <div class="check-icon"><svg viewBox="0 0 10 10"><polyline points="1,5 4,8 9,2"/></svg></div>
          Team access controls with audit logging
        </li>
      </ul>
      <a href="#" class="btn-primary btn-large" style="margin-top:32px;display:inline-block;">Explore the platform →</a>
    </div>
  </div>
</section>

<!-- ─── HOW IT WORKS ─── -->
<section id="how" class="how-section">
  <div class="fade-in" style="text-align:center;margin-bottom:0">
    <span class="section-label">Process</span>
    <h2 class="section-title">From idea to production<br>in four steps</h2>
  </div>
  <div class="how-grid">
    <div class="how-step fade-in">
      <div class="step-num" style="color:var(--accent);border-color:rgba(79,142,255,0.3)">01</div>
      <div class="step-title">Connect your data</div>
      <div class="step-desc">Import from any source — databases, APIs, files, or streams. Automatic schema detection and transformation.</div>
    </div>
    <div class="how-step fade-in">
      <div class="step-num" style="color:var(--accent2);border-color:rgba(167,139,250,0.3)">02</div>
      <div class="step-title">Build your agent</div>
      <div class="step-desc">Use the visual builder or write code. Chain models, add tools, set memory and routing logic.</div>
    </div>
    <div class="how-step fade-in">
      <div class="step-num" style="color:var(--accent3);border-color:rgba(52,211,153,0.3)">03</div>
      <div class="step-title">Test & evaluate</div>
      <div class="step-desc">Run automated eval suites, compare model outputs, and measure against golden datasets before deploying.</div>
    </div>
    <div class="how-step fade-in">
      <div class="step-num" style="color:#fbbf24;border-color:rgba(251,191,36,0.3)">04</div>
      <div class="step-title">Deploy & monitor</div>
      <div class="step-desc">One-click deploy to production with auto-scaling, uptime monitoring, and real-time performance dashboards.</div>
    </div>
  </div>
</section>

<!-- ─── PRICING ─── -->
<section id="pricing" class="pricing">
  <div class="fade-in">
    <span class="section-label">Pricing</span>
    <h2 class="section-title">Simple, transparent pricing</h2>
    <p class="section-desc">Start free, scale as you grow. No hidden fees, no surprise bills.</p>
  </div>
  <div class="pricing-grid fade-in">
    <div class="price-card">
      <div class="plan-name">Starter</div>
      <div class="plan-price"><span>$</span>0</div>
      <div class="plan-period">Free forever</div>
      <div class="plan-divider"></div>
      <ul class="plan-features">
        <li><span class="check">✓</span> 1M tokens / month</li>
        <li><span class="check">✓</span> 3 AI agents</li>
        <li><span class="check">✓</span> Community support</li>
        <li><span class="check">✓</span> Basic analytics</li>
        <li style="color:rgba(255,255,255,0.2)"><span style="opacity:0.2">✕</span> Fine-tuning</li>
        <li style="color:rgba(255,255,255,0.2)"><span style="opacity:0.2">✕</span> Custom models</li>
      </ul>
      <button class="btn-plan btn-plan-outline">Get started free</button>
    </div>
    <div class="price-card featured">
      <div class="popular-badge">Most popular</div>
      <div class="plan-name">Pro</div>
      <div class="plan-price"><span>$</span>79</div>
      <div class="plan-period">per month, billed annually</div>
      <div class="plan-divider"></div>
      <ul class="plan-features">
        <li><span class="check">✓</span> 50M tokens / month</li>
        <li><span class="check">✓</span> Unlimited agents</li>
        <li><span class="check">✓</span> Priority support</li>
        <li><span class="check">✓</span> Advanced analytics</li>
        <li><span class="check">✓</span> Fine-tuning (5 models)</li>
        <li style="color:rgba(255,255,255,0.2)"><span style="opacity:0.2">✕</span> Custom models</li>
      </ul>
      <button class="btn-plan btn-plan-filled">Start Pro trial</button>
    </div>
    <div class="price-card">
      <div class="plan-name">Enterprise</div>
      <div class="plan-price" style="font-size:38px">Custom</div>
      <div class="plan-period">Volume pricing available</div>
      <div class="plan-divider"></div>
      <ul class="plan-features">
        <li><span class="check">✓</span> Unlimited tokens</li>
        <li><span class="check">✓</span> Unlimited agents</li>
        <li><span class="check">✓</span> 24/7 dedicated support</li>
        <li><span class="check">✓</span> Full observability</li>
        <li><span class="check">✓</span> Unlimited fine-tuning</li>
        <li><span class="check">✓</span> Private VPC deployment</li>
      </ul>
      <button class="btn-plan btn-plan-outline">Contact sales</button>
    </div>
  </div>
</section>

<!-- ─── TESTIMONIALS ─── -->
<section id="testimonials" class="testimonials">
  <div class="fade-in" style="text-align:center">
    <span class="section-label">Testimonials</span>
    <h2 class="section-title">Trusted by thousands<br>of engineering teams</h2>
  </div>
  <div class="testi-grid">
    <div class="testi-card fade-in">
      <div class="stars">★★★★★</div>
      <p class="testi-quote">"Nexus AI reduced our customer support response time by 78%. The AI agent handles 90% of tickets automatically now. We went from 10 agents to 3."</p>
      <div class="testi-author">
        <div class="testi-avatar" style="background:rgba(79,142,255,0.15);color:var(--accent)">SR</div>
        <div>
          <div class="testi-name">Sarah Rodriguez</div>
          <div class="testi-role">VP Engineering, Shopflow</div>
        </div>
      </div>
    </div>
    <div class="testi-card fade-in">
      <div class="stars">★★★★★</div>
      <p class="testi-quote">"We built a data extraction pipeline in 2 days that would have taken our team 3 months to build from scratch. The observability tools are second to none."</p>
      <div class="testi-author">
        <div class="testi-avatar" style="background:rgba(167,139,250,0.15);color:var(--accent2)">MK</div>
        <div>
          <div class="testi-name">Marcus Kim</div>
          <div class="testi-role">CTO, DataLayer Inc</div>
        </div>
      </div>
    </div>
    <div class="testi-card fade-in">
      <div class="stars">★★★★★</div>
      <p class="testi-quote">"The enterprise security features and HIPAA compliance were critical for us. Nexus AI was the only platform that could meet our requirements out of the box."</p>
      <div class="testi-author">
        <div class="testi-avatar" style="background:rgba(52,211,153,0.15);color:var(--accent3)">AT</div>
        <div>
          <div class="testi-name">Anita Thomas</div>
          <div class="testi-role">Head of AI, MedCore Systems</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ─── CTA ─── -->
<section class="cta-section">
  <div class="fade-in">
    <span class="section-label">Get started</span>
    <h2 class="section-title">Ready to build your<br><span style="background:linear-gradient(90deg,var(--accent),var(--accent2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text">AI-powered future?</span></h2>
    <p class="section-desc" style="margin-bottom:40px">Join 12,000+ companies using Nexus AI to automate, scale, and outperform. Free to start, no credit card required.</p>
    <div style="display:flex;gap:14px;justify-content:center;flex-wrap:wrap">
      <a href="#" class="btn-primary btn-large">Start for free →</a>
      <a href="#" class="btn-ghost btn-large">Schedule a demo</a>
    </div>
    <p style="font-size:13px;color:var(--muted);margin-top:20px">No credit card • Free tier forever • 14-day Pro trial</p>
  </div>
</section>

<!-- ─── FOOTER ─── -->
<footer>
  <div class="footer-grid">
    <div class="footer-brand">
      <a href="#" class="logo">
        <div class="logo-mark">
          <svg viewBox="0 0 16 16"><path d="M8 1L14 4.5V11.5L8 15L2 11.5V4.5L8 1Z"/></svg>
        </div>
        Nexus<span style="color:var(--accent)">AI</span>
      </a>
      <p>The unified AI automation platform for engineering teams that want to move fast without breaking things.</p>
    </div>
    <div class="footer-col">
      <h4>Product</h4>
      <ul>
        <li><a href="#">Features</a></li>
        <li><a href="#">Platform</a></li>
        <li><a href="#">Integrations</a></li>
        <li><a href="#">Changelog</a></li>
        <li><a href="#">Roadmap</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>Developers</h4>
      <ul>
        <li><a href="#">Documentation</a></li>
        <li><a href="#">API Reference</a></li>
        <li><a href="#">SDKs</a></li>
        <li><a href="#">Status</a></li>
        <li><a href="#">GitHub</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>Company</h4>
      <ul>
        <li><a href="#">About</a></li>
        <li><a href="#">Blog</a></li>
        <li><a href="#">Careers</a></li>
        <li><a href="#">Privacy</a></li>
        <li><a href="#">Terms</a></li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    <span>© 2026 NexusAI Inc. All rights reserved.</span>
    <div class="footer-socials">
      <a href="#" class="social-btn">𝕏</a>
      <a href="#" class="social-btn">in</a>
      <a href="#" class="social-btn">gh</a>
    </div>
  </div>
</footer>

<script>
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('visible');
      }
    });
  }, { threshold: 0.1 });

  document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));

  document.querySelectorAll('a[href^="#"]').forEach(a => {
    a.addEventListener('click', e => {
      const target = document.querySelector(a.getAttribute('href'));
      if (target) {
        e.preventDefault();
        target.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    });
  });
</script>
</body>
</html>
