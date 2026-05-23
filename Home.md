
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Downstream Analysis AI – IBM Cloud Deployment Architecture</title>
<style>
  :root {
    /* Palette */
    --sky:      #4F86F7;
    --sky-lt:   #EEF4FF;
    --sky-md:   #C7DBFD;
    --teal:     #0C9B8E;
    --teal-lt:  #E4F7F5;
    --teal-md:  #9EE4DC;
    --violet:   #7C3AED;
    --violet-lt:#F0EBFF;
    --violet-md:#C4B0FB;
    --amber:    #D97706;
    --amber-lt: #FFF7E6;
    --amber-md: #FCD38C;
    --green:    #16A34A;
    --green-lt: #EDFAF3;
    --green-md: #86EFAC;
    --rose:     #E11D48;
    --rose-lt:  #FFF0F3;
    --slate:    #475569;
    --slate-lt: #F1F5F9;
    --slate-md: #CBD5E1;

    --bg:       #F8FAFC;
    --surface:  #FFFFFF;
    --border:   #E2E8F0;
    --text:     #1E293B;
    --text-md:  #475569;
    --text-lt:  #94A3B8;

    --shadow-sm: 0 1px 3px rgba(0,0,0,0.07), 0 1px 2px rgba(0,0,0,0.05);
    --shadow:    0 4px 12px rgba(0,0,0,0.08), 0 2px 4px rgba(0,0,0,0.05);
    --shadow-lg: 0 10px 24px rgba(0,0,0,0.10), 0 4px 8px rgba(0,0,0,0.06);
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', system-ui, sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
    padding: 36px 28px;
  }

  /* ── PAGE HEADER ── */
  .page-header {
    text-align: center;
    margin-bottom: 36px;
    padding: 32px 24px 28px;
    background: linear-gradient(135deg, #1E3A8A 0%, #1D4ED8 40%, #0891B2 100%);
    border-radius: 16px;
    box-shadow: var(--shadow-lg);
    position: relative;
    overflow: hidden;
  }

  .page-header::before {
    content: '';
    position: absolute;
    inset: 0;
    background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23ffffff' fill-opacity='0.04'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
  }

  .header-badges {
    display: flex;
    justify-content: center;
    gap: 8px;
    flex-wrap: wrap;
    margin-bottom: 14px;
    position: relative;
  }

  .hbadge {
    font-size: 10px;
    font-family: 'Courier New', monospace;
    font-weight: 700;
    letter-spacing: 0.8px;
    padding: 4px 10px;
    border-radius: 20px;
    border: 1px solid rgba(255,255,255,0.3);
    background: rgba(255,255,255,0.15);
    color: #fff;
    backdrop-filter: blur(4px);
  }

  .page-header h1 {
    font-size: 26px;
    font-weight: 800;
    color: #fff;
    letter-spacing: -0.5px;
    margin-bottom: 8px;
    position: relative;
  }

  .page-header .subtitle {
    font-size: 13px;
    color: rgba(255,255,255,0.7);
    font-family: 'Courier New', monospace;
    position: relative;
  }

  /* ── SECTION HEADER ── */
  .section-header {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 16px;
  }

  .section-header h2 {
    font-size: 16px;
    font-weight: 700;
    color: var(--text);
  }

  .section-pill {
    font-size: 9px;
    font-family: 'Courier New', monospace;
    font-weight: 700;
    letter-spacing: 1px;
    padding: 3px 10px;
    border-radius: 20px;
    text-transform: uppercase;
  }

  .pill-blue   { background: var(--sky-lt);    color: var(--sky); }
  .pill-teal   { background: var(--teal-lt);   color: var(--teal); }
  .pill-violet { background: var(--violet-lt); color: var(--violet); }

  /* ── CARD / PANEL ── */
  .panel {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 24px;
    box-shadow: var(--shadow);
    margin-bottom: 24px;
    overflow-x: auto;
  }

  /* ── SECTION DIVIDER ── */
  .divider {
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--border), transparent);
    margin: 28px 0;
  }

  /* ── CHECKLIST GRID ── */
  .check-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 14px;
  }

  .check-card {
    border-radius: 10px;
    padding: 16px;
    border: 1px solid;
    position: relative;
    transition: transform 0.15s, box-shadow 0.15s;
  }

  .check-card:hover {
    transform: translateY(-2px);
    box-shadow: var(--shadow);
  }

  .check-card.sky    { background: var(--sky-lt);    border-color: var(--sky-md);    }
  .check-card.teal   { background: var(--teal-lt);   border-color: var(--teal-md);   }
  .check-card.green  { background: var(--green-lt);  border-color: var(--green-md);  }
  .check-card.violet { background: var(--violet-lt); border-color: var(--violet-md); }
  .check-card.amber  { background: var(--amber-lt);  border-color: var(--amber-md);  }
  .check-card.slate  { background: var(--slate-lt);  border-color: var(--slate-md);  }

  .card-tag {
    position: absolute;
    top: -10px;
    left: 14px;
    font-size: 8px;
    font-family: 'Courier New', monospace;
    font-weight: 800;
    letter-spacing: 1px;
    padding: 2px 9px;
    border-radius: 20px;
    color: #fff;
  }

  .sky    .card-tag  { background: var(--sky);    }
  .teal   .card-tag  { background: var(--teal);   }
  .green  .card-tag  { background: var(--green);  }
  .violet .card-tag  { background: var(--violet); }
  .amber  .card-tag  { background: var(--amber);  }
  .slate  .card-tag  { background: var(--slate);  }

  .card-title {
    font-size: 13px;
    font-weight: 700;
    margin-bottom: 8px;
    margin-top: 4px;
  }

  .sky    .card-title { color: #1D4ED8; }
  .teal   .card-title { color: #0C7A6E; }
  .green  .card-title { color: #15803D; }
  .violet .card-title { color: #6D28D9; }
  .amber  .card-title { color: #B45309; }
  .slate  .card-title { color: #334155; }

  .card-body {
    font-size: 11px;
    color: var(--text-md);
    line-height: 1.7;
    font-family: 'Courier New', monospace;
  }

  /* ── FLOW CARDS ── */
  .flow-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 12px;
  }

  .flow-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 14px;
    display: flex;
    align-items: flex-start;
    gap: 12px;
    box-shadow: var(--shadow-sm);
    transition: box-shadow 0.15s;
  }

  .flow-card:hover { box-shadow: var(--shadow); }

  .flow-num {
    width: 28px;
    height: 28px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 13px;
    font-weight: 800;
    flex-shrink: 0;
    color: #fff;
  }

  .flow-num.n1 { background: linear-gradient(135deg,#F59E0B,#D97706); }
  .flow-num.n2 { background: linear-gradient(135deg,#10B981,#059669); }
  .flow-num.n3 { background: linear-gradient(135deg,#8B5CF6,#7C3AED); }
  .flow-num.n4 { background: linear-gradient(135deg,#EF4444,#DC2626); }
  .flow-num.n5 { background: linear-gradient(135deg,#06B6D4,#0891B2); }
  .flow-num.n6 { background: linear-gradient(135deg,#3B82F6,#2563EB); }

  .flow-body { font-size: 11px; color: var(--text-md); line-height: 1.6; }
  .flow-body strong { display: block; color: var(--text); font-size: 12px; margin-bottom: 4px; font-weight: 700; }
  .flow-body code { font-size: 10px; font-family: 'Courier New', monospace; padding: 1px 4px; border-radius: 3px; }

  .flow-card:nth-child(1) .flow-body code { background: var(--amber-lt); color: var(--amber); }
  .flow-card:nth-child(2) .flow-body code { background: var(--green-lt);  color: var(--green); }
  .flow-card:nth-child(3) .flow-body code { background: var(--violet-lt); color: var(--violet); }
  .flow-card:nth-child(4) .flow-body code { background: var(--rose-lt);   color: var(--rose); }
  .flow-card:nth-child(5) .flow-body code { background: var(--teal-lt);   color: var(--teal); }
  .flow-card:nth-child(6) .flow-body code { background: var(--sky-lt);    color: var(--sky); }

  /* ── API TABLE ── */
  .api-table {
    width: 100%;
    border-collapse: collapse;
    font-size: 12px;
  }

  .api-table thead {
    background: linear-gradient(90deg, #EEF4FF, #F0EBFF);
  }

  .api-table th {
    font-size: 10px;
    font-family: 'Courier New', monospace;
    font-weight: 700;
    letter-spacing: 0.8px;
    text-transform: uppercase;
    color: var(--slate);
    text-align: left;
    padding: 10px 14px;
    border-bottom: 2px solid var(--border);
  }

  .api-table td {
    padding: 10px 14px;
    border-bottom: 1px solid #F1F5F9;
    vertical-align: top;
    line-height: 1.5;
    color: var(--text-md);
  }

  .api-table tr:hover td { background: #FAFBFF; }

  .method {
    font-family: 'Courier New', monospace;
    font-size: 10px;
    font-weight: 800;
    padding: 3px 8px;
    border-radius: 5px;
    display: inline-block;
    letter-spacing: 0.5px;
  }

  .get  { background: var(--green-lt); color: var(--green); border: 1px solid var(--green-md); }
  .post { background: var(--sky-lt);   color: var(--sky);   border: 1px solid var(--sky-md);   }

  .ep-path {
    font-family: 'Courier New', monospace;
    font-size: 11px;
    color: #4338CA;
    font-weight: 600;
  }

  .ttag {
    font-size: 10px;
    font-family: 'Courier New', monospace;
    padding: 2px 8px;
    border-radius: 20px;
    font-weight: 600;
    display: inline-block;
    margin: 1px 2px;
  }

  .ttag-green  { background: var(--green-lt);  color: var(--green);  }
  .ttag-teal   { background: var(--teal-lt);   color: var(--teal);   }
  .ttag-violet { background: var(--violet-lt); color: var(--violet); }
  .ttag-amber  { background: var(--amber-lt);  color: var(--amber);  }
  .ttag-slate  { background: var(--slate-lt);  color: var(--slate);  }

  /* ── NOTE BOX ── */
  .note-box {
    background: linear-gradient(135deg, var(--sky-lt), #EEF8FF);
    border: 1px solid var(--sky-md);
    border-left: 4px solid var(--sky);
    border-radius: 10px;
    padding: 14px 18px;
    font-size: 12px;
    color: var(--text-md);
    line-height: 1.7;
    margin-top: 20px;
  }

  .note-box strong { color: #1D4ED8; }

  /* ── LEGEND ── */
  .legend {
    display: flex;
    gap: 18px;
    flex-wrap: wrap;
    padding: 14px 18px;
    background: var(--slate-lt);
    border-radius: 10px;
    margin-top: 20px;
    border: 1px solid var(--border);
  }

  .legend-item {
    display: flex;
    align-items: center;
    gap: 7px;
    font-size: 11px;
    color: var(--text-md);
    font-weight: 500;
  }

  .legend-dot {
    width: 11px;
    height: 11px;
    border-radius: 50%;
    flex-shrink: 0;
    box-shadow: 0 0 0 2px rgba(0,0,0,0.08);
  }

  /* ── SVG PANEL ── */
  .svg-panel-label {
    font-size: 11px;
    font-family: 'Courier New', monospace;
    font-weight: 700;
    letter-spacing: 0.8px;
    text-transform: uppercase;
    color: var(--text-lt);
    margin-bottom: 14px;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .svg-panel-label::before {
    content: '';
    display: inline-block;
    width: 4px;
    height: 14px;
    background: linear-gradient(180deg, var(--sky), var(--violet));
    border-radius: 2px;
  }

  svg text { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', system-ui, sans-serif; }

  /* max-width wrapper */
  .wrap { max-width: 1160px; margin: 0 auto; }
</style>
</head>
<body>
<div class="wrap">

<!-- ══════════════════════════════════════════
     PAGE HEADER
══════════════════════════════════════════ -->
<div class="page-header">
  <div class="header-badges">
    <span class="hbadge">☁ IBM CLOUD · SAAS</span>
    <span class="hbadge">FASTAPI · ANGULAR · MONGODB</span>
    <span class="hbadge">✦ AI POWERED</span>
    <span class="hbadge">WATSONX · MS GRAPH</span>
  </div>
  <h1>Downstream Analysis AI</h1>
  <p class="subtitle">// Deployment Architecture — Incident Impact Scoring & Stakeholder Notification</p>
</div>

<!-- ══════════════════════════════════════════
     DIAGRAM 1 — DEPLOYMENT TOPOLOGY
══════════════════════════════════════════ -->
<div class="panel">
  <div class="svg-panel-label">Deployment Topology — IBM Cloud (SaaS)</div>
  <svg viewBox="0 0 1060 570" xmlns="http://www.w3.org/2000/svg" style="width:100%;min-width:700px;height:auto">
    <defs>
      <!-- Gradients -->
      <linearGradient id="g-sky" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#3B82F6" stop-opacity="0.18"/>
        <stop offset="100%" stop-color="#6366F1" stop-opacity="0.08"/>
      </linearGradient>
      <linearGradient id="g-teal" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#0D9488" stop-opacity="0.18"/>
        <stop offset="100%" stop-color="#06B6D4" stop-opacity="0.08"/>
      </linearGradient>
      <linearGradient id="g-violet" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#7C3AED" stop-opacity="0.18"/>
        <stop offset="100%" stop-color="#A855F7" stop-opacity="0.08"/>
      </linearGradient>
      <linearGradient id="g-amber" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#F59E0B" stop-opacity="0.18"/>
        <stop offset="100%" stop-color="#FB923C" stop-opacity="0.08"/>
      </linearGradient>
      <linearGradient id="g-green" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#10B981" stop-opacity="0.18"/>
        <stop offset="100%" stop-color="#34D399" stop-opacity="0.08"/>
      </linearGradient>
      <linearGradient id="g-slate" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#94A3B8" stop-opacity="0.15"/>
        <stop offset="100%" stop-color="#CBD5E1" stop-opacity="0.08"/>
      </linearGradient>
      <linearGradient id="g-cloud" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#EEF4FF"/>
        <stop offset="100%" stop-color="#F0F9FF"/>
      </linearGradient>
      <!-- Arrows -->
      <marker id="arr" markerWidth="9" markerHeight="9" refX="7" refY="3.5" orient="auto">
        <path d="M0,0 L0,7 L9,3.5 z" fill="#94A3B8"/>
      </marker>
      <marker id="arr-sky" markerWidth="9" markerHeight="9" refX="7" refY="3.5" orient="auto">
        <path d="M0,0 L0,7 L9,3.5 z" fill="#3B82F6"/>
      </marker>
      <marker id="arr-teal" markerWidth="9" markerHeight="9" refX="7" refY="3.5" orient="auto">
        <path d="M0,0 L0,7 L9,3.5 z" fill="#0D9488"/>
      </marker>
      <marker id="arr-green" markerWidth="9" markerHeight="9" refX="7" refY="3.5" orient="auto">
        <path d="M0,0 L0,7 L9,3.5 z" fill="#10B981"/>
      </marker>
      <marker id="arr-amber" markerWidth="9" markerHeight="9" refX="7" refY="3.5" orient="auto">
        <path d="M0,0 L0,7 L9,3.5 z" fill="#F59E0B"/>
      </marker>
      <marker id="arr-violet" markerWidth="9" markerHeight="9" refX="7" refY="3.5" orient="auto">
        <path d="M0,0 L0,7 L9,3.5 z" fill="#7C3AED"/>
      </marker>
      <!-- Drop shadow filter -->
      <filter id="shadow" x="-10%" y="-10%" width="120%" height="120%">
        <feDropShadow dx="0" dy="2" stdDeviation="3" flood-color="#000" flood-opacity="0.08"/>
      </filter>
    </defs>

    <!-- ── IBM CLOUD BOUNDARY ── -->
    <rect x="148" y="10" width="752" height="548" rx="14"
          fill="url(#g-cloud)" stroke="#BFDBFE" stroke-width="1.5" stroke-dasharray="7,4"/>
    <rect x="162" y="2" width="166" height="18" rx="4" fill="#EEF4FF"/>
    <text x="170" y="14" font-size="10" fill="#2563EB" font-weight="700" letter-spacing="0.6">☁  IBM CLOUD — SaaS Zone</text>

    <!-- ── CODE ENGINE ZONE ── -->
    <rect x="166" y="30" width="360" height="230" rx="10"
          fill="rgba(239,246,255,0.7)" stroke="#BFDBFE" stroke-width="1" stroke-dasharray="4,3"/>
    <text x="180" y="48" font-size="9" fill="#3B82F6" font-weight="700" letter-spacing="1">IBM CODE ENGINE  (Containers)</text>

    <!-- Angular Box -->
    <rect x="180" y="58" width="152" height="78" rx="8" fill="url(#g-sky)" stroke="#3B82F6" stroke-width="1.5" filter="url(#shadow)"/>
    <rect x="180" y="58" width="152" height="16" rx="8" fill="#3B82F6"/>
    <rect x="180" y="66" width="152" height="8" rx="0" fill="#3B82F6"/>
    <text x="256" y="69" font-size="9" fill="#fff" font-weight="700" text-anchor="middle" letter-spacing="0.5">ANGULAR FRONTEND</text>
    <text x="256" y="92" font-size="12" fill="#1D4ED8" font-weight="700" text-anchor="middle">Angular SPA</text>
    <text x="256" y="107" font-size="9" fill="#3B82F6" text-anchor="middle">IBM Code Engine · Container</text>
    <text x="256" y="120" font-size="9" fill="#64748B" text-anchor="middle">nginx:alpine · Port 80/443</text>
    <text x="256" y="132" font-size="9" fill="#94A3B8" text-anchor="middle">Static assets via CDN</text>

    <!-- FastAPI Box -->
    <rect x="352" y="58" width="158" height="78" rx="8" fill="url(#g-teal)" stroke="#0D9488" stroke-width="1.5" filter="url(#shadow)"/>
    <rect x="352" y="58" width="158" height="16" rx="8" fill="#0D9488"/>
    <rect x="352" y="66" width="158" height="8" rx="0" fill="#0D9488"/>
    <text x="431" y="69" font-size="9" fill="#fff" font-weight="700" text-anchor="middle" letter-spacing="0.5">FASTAPI BACKEND</text>
    <text x="431" y="92" font-size="12" fill="#0C7A6E" font-weight="700" text-anchor="middle">FastAPI Service</text>
    <text x="431" y="107" font-size="9" fill="#0D9488" text-anchor="middle">IBM Code Engine · Container</text>
    <text x="431" y="120" font-size="9" fill="#64748B" text-anchor="middle">Gunicorn + Uvicorn · Port 8000</text>
    <text x="431" y="132" font-size="9" fill="#94A3B8" text-anchor="middle">Min 2 instances (HA)</text>

    <!-- Arrow Angular → FastAPI -->
    <line x1="332" y1="97" x2="350" y2="97" stroke="#3B82F6" stroke-width="1.5" marker-end="url(#arr-sky)"/>
    <text x="341" y="91" font-size="8" fill="#3B82F6" text-anchor="middle" font-family="'Courier New',monospace">REST</text>

    <!-- API Gateway -->
    <rect x="180" y="158" width="330" height="46" rx="8" fill="url(#g-slate)" stroke="#CBD5E1" stroke-width="1" filter="url(#shadow)"/>
    <text x="345" y="178" font-size="11" fill="#334155" font-weight="700" text-anchor="middle">IBM API Connect / API Gateway</text>
    <text x="345" y="194" font-size="9" fill="#64748B" text-anchor="middle" font-family="'Courier New',monospace">Rate Limiting · OAuth2 Auth · TLS Termination · WAF</text>

    <line x1="256" y1="136" x2="256" y2="156" stroke="#94A3B8" stroke-width="1" stroke-dasharray="3,2" marker-end="url(#arr)"/>
    <line x1="431" y1="136" x2="431" y2="156" stroke="#94A3B8" stroke-width="1" stroke-dasharray="3,2" marker-end="url(#arr)"/>

    <!-- Scheduler Worker -->
    <rect x="180" y="224" width="330" height="46" rx="8" fill="url(#g-violet)" stroke="#A78BFA" stroke-width="1.5" filter="url(#shadow)"/>
    <text x="345" y="244" font-size="11" fill="#5B21B6" font-weight="700" text-anchor="middle">APScheduler — Background Polling Worker</text>
    <text x="345" y="259" font-size="9" fill="#7C3AED" text-anchor="middle" font-family="'Courier New',monospace">Polls ServiceNow OpenData every 5 minutes</text>
    <line x1="345" y1="204" x2="345" y2="222" stroke="#7C3AED" stroke-width="1.5" stroke-dasharray="3,2" marker-end="url(#arr-violet)"/>

    <!-- ── DATA LAYER ZONE ── -->
    <rect x="166" y="290" width="360" height="248" rx="10"
          fill="rgba(240,253,244,0.7)" stroke="#86EFAC" stroke-width="1" stroke-dasharray="4,3"/>
    <text x="180" y="308" font-size="9" fill="#16A34A" font-weight="700" letter-spacing="1">DATA LAYER — IBM Cloud Databases</text>

    <!-- MongoDB -->
    <rect x="180" y="316" width="152" height="72" rx="8" fill="url(#g-green)" stroke="#10B981" stroke-width="1.5" filter="url(#shadow)"/>
    <rect x="180" y="316" width="152" height="16" rx="8" fill="#10B981"/>
    <rect x="180" y="324" width="152" height="8" rx="0" fill="#10B981"/>
    <text x="256" y="327" font-size="9" fill="#fff" font-weight="700" text-anchor="middle" letter-spacing="0.5">MONGODB</text>
    <text x="256" y="348" font-size="12" fill="#15803D" font-weight="700" t