<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TECHS • ETERNALS</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Outfit:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
  <style>
    /* ─── RESET & BASE ─────────────────────────────────────────────────────── */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: 'Outfit', sans-serif;
      color: #f0f4ff;
      background: #020409;
      overflow-x: hidden;
      min-height: 100vh;
      cursor: none;
    }

    /* ─── CURSOR ───────────────────────────────────────────────────────────── */
    .cursor-dot {
      position: fixed; width: 10px; height: 10px;
      background: #ffd700; border-radius: 50%;
      pointer-events: none; z-index: 9999;
      transform: translate(-50%,-50%);
      mix-blend-mode: difference;
      transition: width .2s, height .2s;
    }
    .cursor-ring {
      position: fixed; width: 38px; height: 38px;
      border: 1.5px solid rgba(255,215,0,.55); border-radius: 50%;
      pointer-events: none; z-index: 9998;
      transform: translate(-50%,-50%);
    }
    * { cursor: none !important; }

    /* ─── BACKGROUND SCENE ─────────────────────────────────────────────────── */
    .scene {
      position: fixed; inset: 0; z-index: 0;
      pointer-events: none; overflow: hidden;
      background: linear-gradient(180deg, #020409 0%, #050919 50%, #020409 100%);
    }
    .scene-grid {
      position: absolute; inset: 0;
      background-image:
        linear-gradient(rgba(255,255,255,.022) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255,255,255,.022) 1px, transparent 1px);
      background-size: 64px 64px;
      mask-image: radial-gradient(ellipse 80% 80% at 50% 50%, black 20%, transparent 100%);
      -webkit-mask-image: radial-gradient(ellipse 80% 80% at 50% 50%, black 20%, transparent 100%);
    }
    .scene-noise {
      position: absolute; inset: 0; opacity: .38;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 512 512' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
    }
    .orb {
      position: absolute; border-radius: 999px;
      filter: blur(90px); pointer-events: none;
    }
    .orb-1 { width:600px;height:600px;background:rgba(79,141,255,.10);top:-180px;left:-140px;animation:orb1 22s ease-in-out infinite; }
    .orb-2 { width:440px;height:440px;background:rgba(255,215,0,.08);bottom:-100px;right:-100px;animation:orb2 26s ease-in-out infinite; }
    .orb-3 { width:360px;height:360px;background:rgba(168,85,247,.09);bottom:160px;left:50%;animation:orb3 19s ease-in-out infinite; }
    .orb-4 { width:300px;height:300px;background:rgba(255,140,0,.06);top:40%;right:10%;animation:orb1 28s ease-in-out infinite reverse; }

    @keyframes orb1  { 0%,100%{transform:translate(0,0) scale(1)}  50%{transform:translate(50px,35px) scale(1.05)} }
    @keyframes orb2  { 0%,100%{transform:translate(0,0) scale(1)}  50%{transform:translate(-40px,-50px) scale(1.08)} }
    @keyframes orb3  { 0%,100%{transform:translate(-50%,0) scale(1)} 50%{transform:translate(calc(-50% + 60px),40px) scale(.95)} }

    /* Scanline */
    .scanline {
      position: fixed; left:0; right:0; height:2px; z-index: 1; pointer-events: none;
      background: linear-gradient(90deg, transparent, rgba(79,141,255,.06), rgba(255,215,0,.04), transparent);
      animation: scanAnim 14s linear infinite;
    }
    @keyframes scanAnim { 0%{top:-2px} 100%{top:100vh} }

    /* Particle canvas */
    #particles { position:fixed;inset:0;pointer-events:none;z-index:0; }

    /* ─── KEYFRAMES ─────────────────────────────────────────────────────────── */
    @keyframes spinHalo   { to{transform:rotate(360deg)} }
    @keyframes dotPulse   { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:.3;transform:scale(.7)} }
    @keyframes shimmer    { 0%{background-position:200% center} 100%{background-position:-200% center} }
    @keyframes fadeUp     { from{opacity:0;transform:translateY(32px)} to{opacity:1;transform:translateY(0)} }
    @keyframes fadeRight  { from{opacity:0;transform:translateX(-28px)} to{opacity:1;transform:translateX(0)} }
    @keyframes fadeLeft   { from{opacity:0;transform:translateX(28px)}  to{opacity:1;transform:translateX(0)} }
    @keyframes scaleIn    { from{opacity:0;transform:scale(.9) translateY(20px)} to{opacity:1;transform:scale(1) translateY(0)} }
    @keyframes modalIn    { from{opacity:0;transform:scale(.88) translateY(28px)} to{opacity:1;transform:scale(1) translateY(0)} }
    @keyframes stagger1   { 0%,20%{opacity:0;transform:translateY(40px)} 100%{opacity:1;transform:translateY(0)} }
    @keyframes stagger2   { 0%,35%{opacity:0;transform:translateY(40px)} 100%{opacity:1;transform:translateY(0)} }
    @keyframes stagger3   { 0%,50%{opacity:0;transform:translateY(40px)} 100%{opacity:1;transform:translateY(0)} }

    /* ─── LAYOUT ─────────────────────────────────────────────────────────────── */
    .page-wrap {
      position: relative; z-index: 2;
      width: min(1280px, calc(100% - 32px));
      margin: 0 auto;
      padding: 32px 0 80px;
      display: flex; flex-direction: column; gap: 28px;
    }

    /* ─── NAV ────────────────────────────────────────────────────────────────── */
    .nav {
      position: sticky; top: 0; z-index: 100;
      display: flex; align-items: center; justify-content: space-between;
      padding: 14px 32px;
      background: rgba(2,4,9,.72);
      backdrop-filter: blur(24px);
      border-bottom: 1px solid rgba(255,255,255,.06);
      margin-bottom: 4px;
    }
    .nav-brand { display:flex; align-items:center; gap:14px; }
    .nav-logo-wrap {
      position: relative; width:36px; height:36px; flex-shrink:0;
    }
    .nav-logo-halo {
      position:absolute;inset:-2px;border-radius:10px;
      background:conic-gradient(from 0deg,#ffd700,#4f8dff,#a855f7,#ffd700);
      animation:spinHalo 5s linear infinite;opacity:.6;
    }
    .nav-logo {
      position:relative;width:100%;height:100%;
      object-fit:cover;border-radius:8px;display:block;
      border:2px solid #020409;
    }
    .nav-title {
      font-family:'Bebas Neue',sans-serif;
      font-size:1.25rem;letter-spacing:.1em;color:#f0f4ff;
    }
    .nav-title span { color:rgba(255,215,0,.7); }
    .nav-links { display:flex; gap:6px; }
    .nav-link {
      padding:7px 16px;border-radius:10px;font-size:13px;
      font-weight:600;color:#7a8baa;text-decoration:none;
      border:1px solid transparent;
      transition:color .2s,background .2s,border-color .2s;
      letter-spacing:.02em;
    }
    .nav-link:hover { color:#f0f4ff;background:rgba(255,255,255,.06);border-color:rgba(255,255,255,.1); }

    /* ─── HERO ───────────────────────────────────────────────────────────────── */
    .hero {
      position:relative;overflow:hidden;border-radius:40px;
      border:1px solid rgba(255,215,0,.14);
      background:linear-gradient(145deg,rgba(8,12,22,.97),rgba(12,18,32,.94));
      backdrop-filter:blur(24px);
      padding:56px 52px;
      box-shadow:0 40px 100px rgba(0,0,0,.55),inset 0 1px 0 rgba(255,255,255,.07),0 0 80px rgba(255,215,0,.04);
    }
    .hero::before {
      content:'';position:absolute;inset:0;pointer-events:none;
      background:linear-gradient(135deg,rgba(79,141,255,.1) 0%,transparent 45%),
                 linear-gradient(315deg,rgba(255,215,0,.08) 0%,transparent 45%);
    }
    .hero::after {
      content:'';position:absolute;top:0;right:140px;width:1px;height:100%;pointer-events:none;
      background:linear-gradient(180deg,transparent,rgba(255,215,0,.22),transparent);
    }
    .hero-corner-glow {
      position:absolute;top:-60px;right:-60px;
      width:280px;height:280px;
      background:rgba(255,215,0,.06);border-radius:50%;
      filter:blur(60px);pointer-events:none;
    }
    .hero-inner {
      position:relative;z-index:1;
      display:grid;grid-template-columns:1fr auto;gap:40px;align-items:center;
    }
    .hero-left { display:flex;flex-direction:column;gap:24px; }

    /* Brand row */
    .brand-row { display:flex;align-items:center;gap:22px;animation:fadeRight .7s ease both; }
    .logo-wrap { position:relative;flex-shrink:0; }
    .logo-halo {
      position:absolute;inset:-4px;border-radius:30px;
      background:conic-gradient(from 0deg,#ffd700,#4f8dff,#a855f7,#ffd700);
      animation:spinHalo 6s linear infinite;opacity:.55;
    }
    .logo {
      position:relative;width:96px;height:96px;object-fit:cover;
      border-radius:24px;display:block;border:3px solid #020409;
    }
    .eyebrow-wrap {}
    .eyebrow {
      display:inline-flex;align-items:center;gap:8px;
      padding:6px 16px;border-radius:999px;
      border:1px solid rgba(79,141,255,.3);
      background:rgba(79,141,255,.1);
      color:#b8d0ff;font-size:11.5px;font-weight:700;
      letter-spacing:.14em;text-transform:uppercase;
      margin-bottom:8px;
    }
    .eyebrow-dot {
      width:6px;height:6px;border-radius:50%;
      background:#4f8dff;display:inline-block;
      animation:dotPulse 2s ease-in-out infinite;
    }
    .eyebrow-sub { font-size:13px;color:#7a8baa;font-weight:500;letter-spacing:.04em; }

    /* Title */
    .hero-title-wrap { animation:fadeUp .8s .1s ease both; }
    .hero-title {
      font-family:'Bebas Neue',sans-serif;
      font-size:clamp(5rem,12vw,9rem);
      line-height:.86;letter-spacing:.04em;
      background:linear-gradient(135deg,#fff 20%,rgba(255,215,0,.95) 55%,rgba(255,255,255,.9) 85%,rgba(255,215,0,.8) 100%);
      background-size:200% auto;
      -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
      filter:drop-shadow(0 0 50px rgba(255,215,0,.18));
      animation:shimmer 6s linear infinite, fadeUp .8s .1s ease both;
    }
    .hero-subtitle-brand {
      font-family:'Bebas Neue',sans-serif;
      font-size:clamp(1.4rem,3vw,2.2rem);
      letter-spacing:.35em;color:rgba(255,215,0,.6);
      margin-top:6px;padding-left:4px;
    }

    .hero-subtitle {
      font-size:1.05rem;color:#8fa3c0;line-height:1.75;max-width:480px;
      animation:fadeUp .8s .2s ease both;
    }
    .hero-subtitle strong { color:#b8d0ff;font-weight:700; }

    /* Actions */
    .hero-actions { display:flex;gap:12px;flex-wrap:wrap;animation:fadeUp .7s .3s ease both; }
    .btn {
      display:inline-flex;align-items:center;gap:10px;
      text-decoration:none;padding:14px 28px;border-radius:16px;
      font-weight:700;font-size:.95rem;border:1px solid transparent;
      transition:transform .25s,box-shadow .25s,background .25s,border-color .25s,color .25s;
      font-family:'Outfit',sans-serif;letter-spacing:.02em;
    }
    .btn:hover { transform:translateY(-3px) scale(1.02); }
    .btn-gold {
      color:#fff4b0;
      background:linear-gradient(135deg,rgba(255,215,0,.22),rgba(255,175,0,.14));
      border-color:rgba(255,215,0,.45);
      box-shadow:0 12px 32px rgba(255,215,0,.1),inset 0 1px 0 rgba(255,215,0,.2);
    }
    .btn-gold:hover { box-shadow:0 18px 44px rgba(255,215,0,.18),inset 0 1px 0 rgba(255,215,0,.2); }
    .btn-ghost {
      color:#7a8baa;
      background:rgba(255,255,255,.04);
      border-color:rgba(255,255,255,.1);
    }
    .btn-ghost:hover { color:#f0f4ff;border-color:rgba(255,255,255,.2);background:rgba(255,255,255,.07); }

    /* Stats */
    .hero-stats {
      display:flex;flex-direction:column;gap:14px;align-items:flex-end;
      animation:fadeLeft .7s .25s ease both;
    }
    .stat-card {
      display:flex;align-items:center;gap:14px;
      padding:14px 20px;border-radius:18px;
      background:rgba(255,255,255,.04);
      border:1px solid rgba(255,255,255,.08);
      backdrop-filter:blur(10px);
      min-width:165px;
      transition:transform .25s,box-shadow .25s;
    }
    .stat-card:hover { transform:translateY(-2px) scale(1.03); }
    .stat-icon { font-size:1.4rem; }
    .stat-label { font-size:11px;color:#7a8baa;font-weight:600;letter-spacing:.1em;text-transform:uppercase; }
    .stat-val { font-size:1.1rem;font-weight:800;color:#f0f4ff;margin-top:2px; }
    .elite-badge {
      margin-top:8px;padding:10px 18px;border-radius:14px;
      background:rgba(255,215,0,.05);border:1px solid rgba(255,215,0,.15);
      font-size:11px;color:rgba(255,215,0,.6);font-weight:700;
      letter-spacing:.12em;text-align:center;
    }

    /* ─── SECTION BASE ──────────────────────────────────────────────────────── */
    .section {
      position:relative;overflow:hidden;border-radius:32px;
      border:1px solid rgba(255,255,255,.07);
      background:rgba(6,10,20,.9);
      backdrop-filter:blur(18px);padding:36px 40px;
      box-shadow:0 24px 70px rgba(0,0,0,.45),inset 0 1px 0 rgba(255,255,255,.04);
    }
    .section-tag {
      font-size:10px;font-weight:700;letter-spacing:.16em;
      color:#7a8baa;text-transform:uppercase;margin-bottom:6px;
    }
    .section-title {
      font-family:'Bebas Neue',sans-serif;font-size:2.4rem;
      letter-spacing:.05em;
      background:linear-gradient(90deg,#f0f4ff,#7a8baa);
      -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
    }

    /* ─── ABOUT ─────────────────────────────────────────────────────────────── */
    .about-layout { display:flex;align-items:flex-start;gap:36px;position:relative;z-index:1; }
    .about-corner-glow {
      position:absolute;top:-30px;right:-30px;width:200px;height:200px;
      background:rgba(79,141,255,.06);border-radius:50%;filter:blur(50px);
    }
    .about-title-block { flex-shrink:0; }
    .about-block {
      flex:1;padding-top:4px;
    }
    .about-quote-block {
      padding:28px 32px;border-radius:20px;
      background:rgba(255,255,255,.025);
      border:1px solid rgba(255,255,255,.06);
      border-left:3px solid #ffd700;
      position:relative;overflow:hidden;
    }
    .about-big-quote {
      position:absolute;top:-10px;left:20px;
      font-family:Georgia,serif;font-size:8rem;
      color:rgba(255,215,0,.06);line-height:1;user-select:none;
    }
    .about-text { color:#c0cfe0;line-height:1.85;font-size:1rem;position:relative;z-index:1; }
    .about-text .hl-gold { color:#ffd700;font-weight:700; }
    .about-text .hl-blue { color:#b8d0ff;font-weight:700; }

    /* ─── VIDEOS SECTION ────────────────────────────────────────────────────── */
    .videos-header {
      display:flex;align-items:flex-end;justify-content:space-between;
      margin-bottom:32px;flex-wrap:wrap;gap:16px;
    }
    .videos-status {
      display:flex;align-items:center;gap:8px;
      padding:8px 18px;border-radius:12px;
      background:rgba(255,255,255,.04);border:1px solid rgba(255,255,255,.08);
      font-size:12px;color:#7a8baa;font-weight:600;letter-spacing:.06em;
    }
    .status-dot {
      width:7px;height:7px;border-radius:50%;background:#22c55e;
      box-shadow:0 0 8px rgba(34,197,94,.6);
    }
    .video-grid {
      display:grid;
      grid-template-columns:repeat(auto-fill,minmax(330px,1fr));
      gap:24px;
    }

    /* ─── VIDEO CARD ─────────────────────────────────────────────────────────── */
    .video-card {
      border-radius:28px;overflow:hidden;position:relative;
      background:rgba(8,12,22,.92);
      border:1px solid rgba(var(--cr),.18);
      box-shadow:0 10px 40px rgba(0,0,0,.35),inset 0 1px 0 rgba(255,255,255,.04);
      transition:transform .35s cubic-bezier(.34,1.56,.64,1),box-shadow .3s,border-color .3s;
    }
    .video-card:hover {
      transform:translateY(-12px) scale(1.015);
      border-color:rgba(var(--cr),.5);
      box-shadow:0 30px 75px rgba(0,0,0,.5),0 0 55px rgba(var(--cr),.15),inset 0 1px 0 rgba(255,255,255,.06);
    }

    /* Top glow */
    .card-top-glow {
      position:absolute;top:0;left:0;right:0;height:50%;
      background:linear-gradient(180deg,rgba(var(--cr),.09) 0%,transparent 100%);
      pointer-events:none;z-index:0;
      transition:opacity .3s;
    }
    .video-card:hover .card-top-glow { opacity:2; }

    /* Watermark number */
    .card-watermark {
      position:absolute;bottom:-20px;right:-10px;
      font-family:'Bebas Neue',sans-serif;
      font-size:11rem;line-height:1;
      color:rgba(var(--cr),.07);
      user-select:none;pointer-events:none;z-index:0;
      transition:color .3s,transform .4s;
      letter-spacing:-0.02em;
    }
    .video-card:hover .card-watermark { color:rgba(var(--cr),.13);transform:translateY(-6px); }

    /* Thumbnail */
    .card-thumb { position:relative;aspect-ratio:16/9;overflow:hidden;z-index:1; }
    .card-thumb img {
      width:100%;height:100%;object-fit:cover;display:block;
      filter:brightness(.85);
      transition:transform .55s ease,filter .3s;
    }
    .video-card:hover .card-thumb img { transform:scale(1.08);filter:brightness(1.05); }
    .thumb-overlay {
      position:absolute;inset:0;
      background:linear-gradient(0deg,rgba(4,6,13,.72) 0%,rgba(4,6,13,.18) 50%,transparent 100%);
    }
    .thumb-color-tint {
      position:absolute;inset:0;
      background:linear-gradient(135deg,rgba(var(--cr),.22) 0%,transparent 60%);
      opacity:.4;transition:opacity .3s;
    }
    .video-card:hover .thumb-color-tint { opacity:1; }

    .play-btn {
      position:absolute;bottom:16px;left:16px;
      width:56px;height:56px;border-radius:18px;
      display:grid;place-items:center;
      background:rgba(6,10,20,.72);backdrop-filter:blur(14px);
      border:1.5px solid rgba(var(--cr),.55);
      color:rgb(var(--cr));font-size:1.1rem;z-index:2;
      transition:transform .25s,background .25s;
    }
    .video-card:hover .play-btn { transform:scale(1.12);background:rgba(var(--cr),.18); }

    .card-tag {
      position:absolute;top:14px;right:14px;
      padding:5px 12px;border-radius:10px;
      background:rgba(0,0,0,.65);backdrop-filter:blur(10px);
      font-size:11px;font-weight:700;color:#fff;
      letter-spacing:.06em;z-index:2;
      border:1px solid rgba(255,255,255,.1);
    }

    /* Card body */
    .card-body { padding:22px 24px 24px;position:relative;z-index:1; }
    .card-badge-row {
      display:flex;align-items:center;justify-content:space-between;
      margin-bottom:14px;
    }
    .card-badge {
      display:inline-flex;align-items:center;gap:6px;
      padding:5px 13px;border-radius:999px;
      font-size:10.5px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;
      background:rgba(var(--cr),.12);
      border:1px solid rgba(var(--cr),.3);
      color:rgb(var(--cr));
    }
    .card-badge-dot {
      width:5px;height:5px;border-radius:50%;
      background:rgb(var(--cr));display:inline-block;
    }
    .card-num {
      font-family:'Bebas Neue',sans-serif;font-size:1.6rem;
      color:rgba(var(--cr),.35);line-height:1;
    }
    .card-title {
      font-family:'Bebas Neue',sans-serif;font-size:1.6rem;
      letter-spacing:.04em;line-height:1.08;color:#f0f4ff;margin-bottom:10px;
    }
    .card-desc {
      color:#7a8baa;font-size:.875rem;line-height:1.75;
      display:-webkit-box;-webkit-line-clamp:3;-webkit-box-orient:vertical;overflow:hidden;
      margin-bottom:18px;
    }
    .card-footer {
      display:flex;align-items:center;gap:10px;
      padding-top:16px;border-top:1px solid rgba(255,255,255,.06);
    }
    .card-footer-cta {
      display:flex;align-items:center;gap:6px;
      font-size:12px;color:rgb(var(--cr));font-weight:600;
      transition:gap .2s;
    }
    .video-card:hover .card-footer-cta { gap:10px; }
    .card-footer-brand { flex:1;text-align:right;font-size:11px;color:rgba(122,139,170,.6);letter-spacing:.06em; }
    .card-bottom-bar {
      position:absolute;bottom:0;left:0;right:0;height:2px;
      background:linear-gradient(90deg,rgb(var(--cr)),rgba(var(--cr),.15));
      transform:scaleX(.4);transform-origin:left;opacity:.4;
      transition:transform .35s ease,opacity .35s;
    }
    .video-card:hover .card-bottom-bar { transform:scaleX(1);opacity:1; }

    /* ─── FOOTER ─────────────────────────────────────────────────────────────── */
    .footer {
      text-align:center;padding:24px 0 8px;
      display:flex;flex-direction:column;align-items:center;gap:10px;
    }
    .footer-line {
      display:flex;align-items:center;gap:12px;
      font-size:12px;color:rgba(122,139,170,.5);
      letter-spacing:.14em;font-weight:600;text-transform:uppercase;
    }
    .footer-rule {
      width:40px;height:1px;
      background:linear-gradient(90deg,transparent,rgba(122,139,170,.3));
    }
    .footer-rule.r { background:linear-gradient(90deg,rgba(122,139,170,.3),transparent); }
    .footer-sub { font-size:11px;color:rgba(122,139,170,.3);letter-spacing:.08em; }

    /* ─── SCROLL REVEAL ─────────────────────────────────────────────────────── */
    .reveal { opacity:0;transform:translateY(36px);transition:opacity .7s cubic-bezier(.22,1,.36,1),transform .7s cubic-bezier(.22,1,.36,1); }
    .reveal.visible { opacity:1;transform:translateY(0); }

    /* ─── VIDEO MODAL ────────────────────────────────────────────────────────── */
    .modal {
      position:fixed;inset:0;
      background:rgba(0,0,0,.88);
      backdrop-filter:blur(22px) saturate(.7);
      display:none;align-items:center;justify-content:center;
      padding:20px;z-index:9000;
    }
    .modal.show { display:flex; }
    .modal-card {
      width:min(980px,100%);border-radius:32px;overflow:hidden;
      background:linear-gradient(180deg,rgba(12,16,28,.99),rgba(6,9,18,1));
      border:1px solid rgba(var(--mcr),.22);
      box-shadow:0 50px 120px rgba(0,0,0,.75),0 0 60px rgba(var(--mcr),.1);
      position:relative;
      animation:modalIn .4s cubic-bezier(.34,1.56,.64,1) both;
    }
    .modal-bar { height:3px; }
    .modal-close {
      position:absolute;top:16px;right:16px;
      width:44px;height:44px;border-radius:14px;
      border:1px solid rgba(255,255,255,.12);
      background:rgba(255,255,255,.06);
      color:#7a8baa;display:grid;place-items:center;
      z-index:2;font-size:16px;
      transition:background .2s,color .2s,transform .2s;
    }
    .modal-close:hover { background:rgba(255,255,255,.12);color:#f0f4ff;transform:scale(1.08); }
    .modal-frame { position:relative;aspect-ratio:16/9;background:#000;overflow:hidden; }
    .modal-frame video { width:100%;height:100%;display:block; }
    .modal-frame-inset {
      position:absolute;inset:0;pointer-events:none;
      box-shadow:inset 0 0 80px rgba(var(--mcr),.07);
    }
    .modal-body { padding:28px 32px 32px; }
    .modal-header { display:flex;align-items:flex-start;justify-content:space-between;gap:20px; }
    .modal-badge {
      display:inline-flex;align-items:center;gap:7px;
      padding:5px 14px;border-radius:999px;
      font-size:11px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;
      margin-bottom:14px;
    }
    .modal-badge-dot { width:5px;height:5px;border-radius:50%;display:inline-block; }
    .modal-title {
      font-family:'Bebas Neue',sans-serif;
      font-size:clamp(1.6rem,4vw,2.4rem);
      letter-spacing:.04em;color:#f0f4ff;
      line-height:1.05;margin-bottom:14px;
    }
    .modal-desc { color:#7a8baa;line-height:1.8;font-size:.95rem;max-width:600px; }
    .modal-num {
      font-family:'Bebas Neue',sans-serif;
      font-size:5rem;color:rgba(var(--mcr),.12);
      line-height:1;flex-shrink:0;user-select:none;
    }

    /* ─── RESPONSIVE ────────────────────────────────────────────────────────── */
    @media(max-width:900px) {
      .hero { padding:36px 28px; }
      .hero-inner { grid-template-columns:1fr; }
      .hero-stats { flex-direction:row;flex-wrap:wrap;align-items:flex-start; }
      .stat-card { flex:1;min-width:130px; }
      .about-layout { flex-direction:column;gap:20px; }
      .nav { padding:12px 20px; }
      .nav-links { display:none; }
      .section { padding:24px 24px; }
    }
    @media(max-width:600px) {
      .hero-title { font-size:4.5rem; }
      .video-grid { grid-template-columns:1fr; }
      .modal-body { padding:20px; }
      .modal-num { display:none; }
    }
  </style>
</head>
<body>

<!-- ── CURSOR ── -->
<div class="cursor-dot" id="dot"></div>
<div class="cursor-ring" id="ring"></div>

<!-- ── BACKGROUND ── -->
<canvas id="particles"></canvas>
<div class="scene" aria-hidden="true">
  <div class="scene-grid"></div>
  <div class="scene-noise"></div>
  <div class="orb orb-1"></div>
  <div class="orb orb-2"></div>
  <div class="orb orb-3"></div>
  <div class="orb orb-4"></div>
</div>
<div class="scanline"></div>

<!-- ── NAV ── -->
<nav class="nav">
  <div class="nav-brand">
    <div class="nav-logo-wrap">
      <div class="nav-logo-halo"></div>
      <img class="nav-logo" src="https://i.imgur.com/axTZj4s.png" alt="Logo">
    </div>
    <span class="nav-title">TECHS <span>•</span> ETERNALS</span>
  </div>
  <div class="nav-links">
    <a class="nav-link" href="#top">Início</a>
    <a class="nav-link" href="#sobre">Sobre</a>
    <a class="nav-link" href="#videos">Vídeos</a>
  </div>
</nav>

<div class="page-wrap">

  <!-- ── HERO ── -->
  <section class="hero" id="top">
    <div class="hero-corner-glow"></div>
    <div class="hero-inner">
      <div class="hero-left">

        <!-- Brand row -->
        <div class="brand-row">
          <div class="logo-wrap">
            <div class="logo-halo"></div>
            <img class="logo" src="https://i.imgur.com/axTZj4s.png" alt="Logo ETERNALS">
          </div>
          <div class="eyebrow-wrap">
            <div class="eyebrow">
              <span class="eyebrow-dot"></span>
              TECHS • ETERNALS
            </div>
            <div class="eyebrow-sub">Canal de Técnicas Avançadas</div>
          </div>
        </div>

        <!-- Title -->
        <div class="hero-title-wrap">
          <div class="hero-title">TECHS</div>
          <div class="hero-subtitle-brand">BY ETERNALS</div>
        </div>

        <p class="hero-subtitle">
          Canal de ensinamentos de técnicas eficientes do time
          <strong>ETERNALS</strong> — fazendo o impossível parecer simples.
        </p>

        <div class="hero-actions">
          <a class="btn btn-gold" href="#videos">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg>
            Ver Vídeos
          </a>
          <a class="btn btn-ghost" href="#sobre">Sobre o TECHS</a>
        </div>
      </div>

      <!-- Stats -->
      <div class="hero-stats">
        <div class="stat-card">
          <span class="stat-icon">🎬</span>
          <div>
            <div class="stat-label">Vídeos</div>
            <div class="stat-val">3</div>
          </div>
        </div>
        <div class="stat-card">
          <span class="stat-icon">⚽</span>
          <div>
            <div class="stat-label">Time</div>
            <div class="stat-val">ETERNALS</div>
          </div>
        </div>
        <div class="stat-card">
          <span class="stat-icon">🏆</span>
          <div>
            <div class="stat-label">Foco</div>
            <div class="stat-val">Técnica</div>
          </div>
        </div>
        <div class="elite-badge">✦ ELITE CONTENT ✦</div>
      </div>
    </div>
  </section>

  <!-- ── ABOUT ── -->
  <section class="section reveal" id="sobre">
    <div class="about-corner-glow"></div>
    <div class="about-layout">
      <div class="about-title-block">
        <div class="section-tag">// sobre</div>
        <div class="section-title">Sobre o<br>TECHS</div>
      </div>
      <div class="about-block">
        <div class="about-quote-block">
          <div class="about-big-quote">"</div>
          <p class="about-text">
            TECHS é um canal de ensinamentos de <span class="hl-gold">técnicas eficientes</span> e importante para aprender muito na parte do ensinamento, fazendo o impossível parecer simples. Conteúdo de qualidade do time <span class="hl-blue">ETERNALS</span> para elevar o seu nível de jogo.
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- ── VIDEOS ── -->
  <section class="section reveal" id="videos">
    <div class="videos-header">
      <div>
        <div class="section-tag">// conteúdo</div>
        <div class="section-title">Todos os Vídeos</div>
      </div>
      <div class="videos-status">
        <span class="status-dot"></span>
        3 DISPONÍVEIS
      </div>
    </div>

    <div class="video-grid">

      <!-- CARD 1 — GOLD -->
      <article class="video-card" style="--cr:255,215,0"
        data-title="O BÁSICO NÃO É O SUFICIENTE"
        data-num="01"
        data-color="255,215,0"
        data-category="Visão de Jogo"
        data-video="https://files.catbox.moe/tg4d6f.mp4"
        data-desc="Neste vídeo você aprenderá a importância da Visão de Drible, como ela pode transformar um jogador, como aplicar contra adversários, como utilizá-la de forma eficiente e por que ela é uma habilidade tão importante dentro de uma partida. Porém, lembre-se: o drible não é tudo. O futebol é um jogo coletivo, e saber passar a bola para sua equipe é tão importante quanto superar um adversário.">
        <div class="card-top-glow"></div>
        <div class="card-watermark">01</div>
        <div class="card-thumb">
          <img src="https://i.imgur.com/pGQn3mB.jpeg" alt="O BÁSICO NÃO É O SUFICIENTE" loading="lazy">
          <div class="thumb-overlay"></div>
          <div class="thumb-color-tint"></div>
          <div class="play-btn">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg>
          </div>
          <div class="card-tag">Tech #01</div>
        </div>
        <div class="card-body">
          <div class="card-badge-row">
            <span class="card-badge"><span class="card-badge-dot"></span>Visão de Jogo</span>
            <span class="card-num">01</span>
          </div>
          <div class="card-title">O BÁSICO NÃO É O SUFICIENTE</div>
          <p class="card-desc">Visão de drible, aplicação no adversário e a importância de jogar em equipe.</p>
          <div class="card-footer">
            <span class="card-footer-cta">
              <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7" stroke-linecap="round" stroke-linejoin="round"/></svg>
              Clique para assistir
            </span>
            <span class="card-footer-brand">ETERNALS</span>
          </div>
          <div class="card-bottom-bar"></div>
        </div>
      </article>

      <!-- CARD 2 — ORANGE -->
      <article class="video-card" style="--cr:255,140,0"
        data-title="TÉCNICA DE DESARME"
        data-num="02"
        data-color="255,140,0"
        data-category="Defesa"
        data-video="https://files.catbox.moe/t5cf4c.mp4"
        data-desc="O melhor jeito para desarmar adversário fominha que não gosta de passar com lógica e estratégia fácil. Aprenda posicionamento, timing e como ler as intenções do adversário antes de agir.">
        <div class="card-top-glow"></div>
        <div class="card-watermark">02</div>
        <div class="card-thumb">
          <img src="https://i.imgur.com/t8k1gCB.jpeg" alt="TÉCNICA DE DESARME" loading="lazy">
          <div class="thumb-overlay"></div>
          <div class="thumb-color-tint"></div>
          <div class="play-btn">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg>
          </div>
          <div class="card-tag">Tech #02</div>
        </div>
        <div class="card-body">
          <div class="card-badge-row">
            <span class="card-badge"><span class="card-badge-dot"></span>Defesa</span>
            <span class="card-num">02</span>
          </div>
          <div class="card-title">TÉCNICA DE DESARME</div>
          <p class="card-desc">O melhor jeito para desarmar adversário fominha com lógica e estratégia fácil.</p>
          <div class="card-footer">
            <span class="card-footer-cta">
              <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7" stroke-linecap="round" stroke-linejoin="round"/></svg>
              Clique para assistir
            </span>
            <span class="card-footer-brand">ETERNALS</span>
          </div>
          <div class="card-bottom-bar"></div>
        </div>
      </article>

      <!-- CARD 3 — PURPLE -->
      <article class="video-card" style="--cr:168,85,247"
        data-title="DRIBLE BÁSICO"
        data-num="03"
        data-color="168,85,247"
        data-category="Dribles"
        data-video="https://files.catbox.moe/ki8yoj.mp4"
        data-desc="Neste vídeo você aprenderá o drible básico, algumas técnicas de drible, posicionamentos para usar durante as jogadas e como agir sob pressão para manter a posse da bola e tomar melhores decisões em campo.">
        <div class="card-top-glow"></div>
        <div class="card-watermark">03</div>
        <div class="card-thumb">
          <img src="https://i.imgur.com/HTLhjGH.jpeg" alt="DRIBLE BÁSICO" loading="lazy">
          <div class="thumb-overlay"></div>
          <div class="thumb-color-tint"></div>
          <div class="play-btn">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg>
          </div>
          <div class="card-tag">Tech #03</div>
        </div>
        <div class="card-body">
          <div class="card-badge-row">
            <span class="card-badge"><span class="card-badge-dot"></span>Dribles</span>
            <span class="card-num">03</span>
          </div>
          <div class="card-title">DRIBLE BÁSICO</div>
          <p class="card-desc">Técnicas de drible, posicionamentos e como agir sob pressão para manter a posse.</p>
          <div class="card-footer">
            <span class="card-footer-cta">
              <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7" stroke-linecap="round" stroke-linejoin="round"/></svg>
              Clique para assistir
            </span>
            <span class="card-footer-brand">ETERNALS</span>
          </div>
          <div class="card-bottom-bar"></div>
        </div>
      </article>

    </div>
  </section>

  <!-- ── FOOTER ── -->
  <footer class="footer reveal">
    <div class="footer-line">
      <div class="footer-rule"></div>
      ✦ TECHS • Projeto do time ETERNALS ✦
      <div class="footer-rule r"></div>
    </div>
    <div class="footer-sub">Fazendo o impossível parecer simples</div>
  </footer>

</div><!-- /page-wrap -->

<!-- ── VIDEO MODAL ── -->
<div class="modal" id="modal" style="--mcr:255,215,0">
  <div class="modal-card">
    <div class="modal-bar" id="modalBar"></div>
    <button class="modal-close" id="closeBtn" aria-label="Fechar">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M18 6 6 18M6 6l12 12" stroke-linecap="round"/></svg>
    </button>
    <div class="modal-frame" id="frame">
      <div class="modal-frame-inset"></div>
    </div>
    <div class="modal-body">
      <div class="modal-header">
        <div>
          <div class="modal-badge" id="modalBadge">
            <span class="modal-badge-dot" id="modalBadgeDot"></span>
            <span id="modalBadgeText"></span>
          </div>
          <div class="modal-title" id="modalTitle"></div>
          <p class="modal-desc" id="modalDesc"></p>
        </div>
        <div class="modal-num" id="modalNum"></div>
      </div>
    </div>
  </div>
</div>

<script>
/* ─── PARTICLE CANVAS ─────────────────────────────────────────────────── */
(function(){
  const c=document.getElementById('particles');
  const ctx=c.getContext('2d');
  let W,H;
  const colors=['rgba(255,215,0,','rgba(79,141,255,','rgba(168,85,247,','rgba(255,255,255,'];
  const COUNT=200;
  let pts=[];

  function init(){
    W=c.width=window.innerWidth;
    H=c.height=window.innerHeight;
    pts=Array.from({length:COUNT},()=>({
      x:Math.random()*W,y:Math.random()*H,
      r:Math.random()*1.8+.3,
      vx:(Math.random()-.5)*.18,vy:(Math.random()-.5)*.18,
      a:Math.random()*.6+.1,da:(Math.random()>.5?1:-1)*.003,
      c:colors[Math.floor(Math.random()*colors.length)]
    }));
  }
  init();
  window.addEventListener('resize',init);

  function draw(){
    ctx.clearRect(0,0,W,H);
    for(const p of pts){
      p.x+=p.vx;p.y+=p.vy;p.a+=p.da;
      if(p.a>=.7||p.a<=.05)p.da*=-1;
      if(p.x<0)p.x=W;if(p.x>W)p.x=0;
      if(p.y<0)p.y=H;if(p.y>H)p.y=0;
      ctx.beginPath();ctx.arc(p.x,p.y,p.r,0,Math.PI*2);
      ctx.fillStyle=p.c+p.a+')';ctx.fill();
    }
    requestAnimationFrame(draw);
  }
  draw();
})();

/* ─── CURSOR ──────────────────────────────────────────────────────────── */
(function(){
  const dot=document.getElementById('dot');
  const ring=document.getElementById('ring');
  let mx=-200,my=-200,rx=-200,ry=-200;
  document.addEventListener('mousemove',e=>{
    mx=e.clientX;my=e.clientY;
    dot.style.left=mx+'px';dot.style.top=my+'px';
  });
  (function loop(){
    rx+=(mx-rx)*.11;ry+=(my-ry)*.11;
    ring.style.left=rx+'px';ring.style.top=ry+'px';
    requestAnimationFrame(loop);
  })();
})();

/* ─── SCROLL REVEAL ───────────────────────────────────────────────────── */
const obs=new IntersectionObserver(entries=>{
  entries.forEach(e=>{
    if(e.isIntersecting){e.target.classList.add('visible');obs.unobserve(e.target);}
  });
},{threshold:.08});
document.querySelectorAll('.reveal').forEach(el=>obs.observe(el));

/* ─── VIDEO CARDS STAGGER ─────────────────────────────────────────────── */
(function(){
  const cards=document.querySelectorAll('.video-card');
  const cObs=new IntersectionObserver(entries=>{
    entries.forEach(e=>{
      if(e.isIntersecting){
        const idx=Array.from(cards).indexOf(e.target);
        e.target.style.opacity='1';
        e.target.style.transform='translateY(0)';
        e.target.style.transitionDelay=(idx*.12)+'s';
        cObs.unobserve(e.target);
      }
    });
  },{threshold:.06});
  cards.forEach(c=>{
    c.style.opacity='0';
    c.style.transform='translateY(50px)';
    c.style.transitionProperty='opacity,transform,border-color,box-shadow';
    c.style.transitionDuration='.65s';
    c.style.transitionTimingFunction='cubic-bezier(.22,1,.36,1)';
    cObs.observe(c);
  });
})();

/* ─── MODAL ───────────────────────────────────────────────────────────── */
const modal=document.getElementById('modal');
const frame=document.getElementById('frame');
const modalBar=document.getElementById('modalBar');
const modalBadge=document.getElementById('modalBadge');
const modalBadgeDot=document.getElementById('modalBadgeDot');
const modalBadgeText=document.getElementById('modalBadgeText');
const modalTitle=document.getElementById('modalTitle');
const modalDesc=document.getElementById('modalDesc');
const modalNum=document.getElementById('modalNum');
const closeBtn=document.getElementById('closeBtn');

function openVideo(card){
  const rgb=card.dataset.color||'255,215,0';
  const num=card.dataset.num||'01';
  const category=card.dataset.category||'Tech';

  modal.style.setProperty('--mcr',rgb);

  // bar
  modalBar.style.background=`linear-gradient(90deg,rgb(${rgb}),rgba(${rgb},.15))`;

  // badge
  modalBadge.style.background=`rgba(${rgb},.12)`;
  modalBadge.style.border=`1px solid rgba(${rgb},.3)`;
  modalBadge.style.color=`rgb(${rgb})`;
  modalBadgeDot.style.background=`rgb(${rgb})`;
  modalBadgeText.textContent=`Tech #${num} • ${category}`;

  // video — replace while keeping inset glow
  const inset=frame.querySelector('.modal-frame-inset');
  frame.innerHTML='';
  const vid=document.createElement('video');
  vid.src=card.dataset.video;
  vid.controls=true;vid.autoplay=true;vid.playsInline=true;
  frame.appendChild(vid);
  const newInset=document.createElement('div');
  newInset.className='modal-frame-inset';
  newInset.style.boxShadow=`inset 0 0 80px rgba(${rgb},.07)`;
  frame.appendChild(newInset);

  modalTitle.textContent=card.dataset.title;
  modalDesc.textContent=card.dataset.desc;
  modalNum.textContent=num;

  modal.classList.add('show');
  document.body.style.overflow='hidden';
}

function closeModal(){
  modal.classList.remove('show');
  frame.innerHTML='<div class="modal-frame-inset"></div>';
  document.body.style.overflow='';
}

document.querySelectorAll('.video-card').forEach(c=>c.addEventListener('click',()=>openVideo(c)));
closeBtn.addEventListener('click',closeModal);
modal.addEventListener('click',e=>{if(e.target===modal)closeModal();});
document.addEventListener('keydown',e=>{if(e.key==='Escape')closeModal();});
</script>
</body>
</html>
