<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SaaS Creator — Roadmap</title>
<style>


*, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

:root {
  --bg: #ffffff;
  --sidebar: #f8f8f8;
  --border: #ebebeb;
  --text: #0a0a0a;
  --muted: #909090;
  --light: #f4f4f4;
  --accent: #1d4ed8;
  --accent-light: rgba(29, 78, 216, .07);
  --accent-mid: rgba(29, 78, 216, .15);
  --black: #0a0a0a;
  --card: #fcfcfc;
}

html { scroll-behavior: smooth; }

body {
  background: var(--bg);
  color: var(--text);
  font-family: -apple-system, BlinkMacSystemFont, 'SF Pro Display', 'SF Pro Text', 'Helvetica Neue', Arial, sans-serif;
  display: flex;
  min-height: 100vh;
  font-size: 14px;
  line-height: 1.65;
  -webkit-font-smoothing: antialiased;
}

/* ─── SIDEBAR ─── */
#sidebar {
  width: 230px;
  min-height: 100vh;
  background: var(--sidebar);
  border-right: 1px solid var(--border);
  position: fixed;
  left: 0; top: 0;
  display: flex;
  flex-direction: column;
  overflow-y: auto;
  z-index: 100;
}

.logo {
  padding: 30px 24px 22px;
  border-bottom: 1px solid var(--border);
}

.logo h1 {
  font-size: 12px;
  font-weight: 700;
  letter-spacing: .1em;
  text-transform: uppercase;
  color: var(--text);
}

.logo p { font-size: 11px; color: var(--muted); margin-top: 3px; }

nav { padding: 14px 0 24px; flex: 1; }

.nav-label {
  font-size: 10px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: .12em;
  color: var(--muted);
  padding: 16px 24px 6px;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 24px;
  font-size: 13px;
  color: var(--muted);
  cursor: pointer;
  border-left: 2px solid transparent;
  transition: color .2s, background .2s, border-color .2s;
  text-decoration: none;
  user-select: none;
}

.nav-item:hover { color: var(--text); background: rgba(0,0,0,.03); }

.nav-item.active {
  color: var(--accent);
  border-left-color: var(--accent);
  background: var(--accent-light);
  font-weight: 500;
}

.nav-dot {
  width: 6px; height: 6px;
  border-radius: 50%;
  background: var(--border);
  flex-shrink: 0;
  transition: background .2s;
}
.nav-item.active .nav-dot { background: var(--accent); }

/* ─── MAIN ─── */
#main {
  margin-left: 230px;
  flex: 1;
  min-height: 100vh;
}

.page { display: none; }
.page.active { display: block; }

/* ─── HERO SECTION ─── */
.hero {
  padding: 80px 72px 64px;
  border-bottom: 1px solid var(--border);
  position: relative;
  overflow: hidden;
}

.hero::before {
  content: '';
  position: absolute;
  top: -120px; right: -120px;
  width: 400px; height: 400px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(29,78,216,.06) 0%, transparent 70%);
  pointer-events: none;
}

.hero-label {
  font-size: 10px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: .14em;
  color: var(--accent);
  margin-bottom: 16px;
}

.hero h2 {
  font-size: 40px;
  font-weight: 800;
  line-height: 1.15;
  color: var(--text);
  max-width: 600px;
  letter-spacing: -.02em;
}

.hero p {
  font-size: 15px;
  color: var(--muted);
  margin-top: 14px;
  max-width: 520px;
  line-height: 1.7;
}

.hero-meta {
  display: flex;
  gap: 32px;
  margin-top: 40px;
}

.hero-stat { }
.hero-stat .val {
  font-size: 28px;
  font-weight: 800;
  color: var(--text);
  letter-spacing: -.02em;
}
.hero-stat .desc { font-size: 12px; color: var(--muted); margin-top: 2px; font-weight: 500; }

/* ─── CONTENT SECTIONS ─── */
.content { padding: 0 72px 80px; }

/* ─── PHASE OVERVIEW ─── */
.phase-overview {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1px;
  background: var(--border);
  border: 1px solid var(--border);
  border-radius: 12px;
  overflow: hidden;
  margin: 48px 0;
}

.phase-cell {
  background: var(--bg);
  padding: 28px 32px;
  cursor: pointer;
  transition: background .2s;
  position: relative;
}

.phase-cell:hover { background: var(--light); }

.phase-cell .phase-n {
  font-size: 10px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: .1em;
  color: var(--muted);
  margin-bottom: 8px;
}

.phase-cell h3 {
  font-size: 15px;
  font-weight: 700;
  margin-bottom: 6px;
  color: var(--text);
}

.phase-cell p { font-size: 12.5px; color: var(--muted); line-height: 1.6; }

.phase-cell .weeks {
  display: inline-block;
  margin-top: 14px;
  font-size: 11px;
  font-weight: 600;
  color: var(--accent);
  background: var(--accent-light);
  padding: 3px 10px;
  border-radius: 20px;
}

/* ─── SECTION LABEL ─── */
.section-label {
  font-size: 10px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: .14em;
  color: var(--muted);
  margin: 56px 0 24px;
  display: flex;
  align-items: center;
  gap: 16px;
}
.section-label::after { content: ''; flex: 1; height: 1px; background: var(--border); }

/* ─── RESOURCE ROW ─── */
.res-block {
  border: 1px solid var(--border);
  border-radius: 10px;
  margin-bottom: 10px;
  overflow: hidden;
  transition: border-color .2s, box-shadow .2s;
}

.res-block:hover {
  border-color: rgba(29,78,216,.25);
  box-shadow: 0 2px 16px rgba(29,78,216,.06);
}

.res-header {
  padding: 20px 24px;
  display: flex;
  align-items: flex-start;
  gap: 16px;
  cursor: pointer;
}

.res-num {
  font-size: 11px;
  font-weight: 700;
  color: var(--muted);
  width: 22px;
  flex-shrink: 0;
  padding-top: 1px;
  font-family: 'SF Mono', 'Fira Code', 'Fira Mono', 'Roboto Mono', Menlo, Monaco, 'Courier New', monospace;
}

.res-main { flex: 1; }
.res-main h3 { font-size: 14px; font-weight: 600; color: var(--text); margin-bottom: 4px; }
.res-main p { font-size: 13px; color: var(--muted); line-height: 1.6; }

.res-tags { display: flex; gap: 6px; margin-top: 10px; flex-wrap: wrap; }

.tag {
  font-size: 10px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: .05em;
  padding: 3px 8px;
  border-radius: 4px;
  border: 1px solid var(--border);
  color: var(--muted);
  background: transparent;
}

.tag.blue {
  color: var(--accent);
  border-color: rgba(29,78,216,.25);
  background: var(--accent-light);
}

.tag.dark { color: var(--text); border-color: #ccc; }

.res-links-row {
  padding: 14px 24px 18px 62px;
  border-top: 1px solid var(--border);
  background: var(--light);
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
  align-items: center;
}

.res-link {
  font-size: 12.5px;
  font-weight: 500;
  color: var(--accent);
  text-decoration: none;
  display: flex;
  align-items: center;
  gap: 5px;
  transition: opacity .15s;
}
.res-link:hover { opacity: .7; }
.res-link::after { content: '→'; font-size: 11px; }

/* ─── GUIDE SECTION ─── */
.guide-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-bottom: 10px;
}

.guide-card {
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 24px;
  transition: border-color .2s;
}
.guide-card:hover { border-color: rgba(29,78,216,.2); }

.guide-card .guide-title {
  font-size: 12px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: .08em;
  color: var(--muted);
  margin-bottom: 12px;
}

.guide-card ul { list-style: none; }
.guide-card ul li {
  font-size: 13px;
  color: var(--text);
  padding: 5px 0;
  border-bottom: 1px solid var(--border);
  display: flex;
  align-items: flex-start;
  gap: 8px;
  line-height: 1.5;
}
.guide-card ul li:last-child { border: none; }
.guide-card ul li::before {
  content: '';
  width: 4px; height: 4px;
  border-radius: 50%;
  background: var(--accent);
  flex-shrink: 0;
  margin-top: 7px;
}

/* ─── OBJECTIVE BANNER ─── */
.objective {
  background: var(--black);
  color: #fff;
  border-radius: 12px;
  padding: 32px 36px;
  margin: 48px 0 40px;
  position: relative;
  overflow: hidden;
}

.objective::before {
  content: '';
  position: absolute;
  right: -60px; top: -60px;
  width: 200px; height: 200px;
  border-radius: 50%;
  background: rgba(29,78,216,.15);
}

.objective .obj-label {
  font-size: 10px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: .14em;
  color: rgba(255,255,255,.4);
  margin-bottom: 10px;
}

.objective h3 {
  font-size: 20px;
  font-weight: 700;
  color: #fff;
  line-height: 1.3;
  margin-bottom: 10px;
}

.objective p { font-size: 13.5px; color: rgba(255,255,255,.6); line-height: 1.7; }

/* ─── CODE BLOCK ─── */
.code-block {
  background: #0a0a0a;
  border-radius: 8px;
  padding: 20px 22px;
  margin: 12px 0;
  overflow-x: auto;
}

.code-block pre {
  font-family: 'SF Mono', 'Fira Code', 'Fira Mono', 'Roboto Mono', Menlo, Monaco, 'Courier New', monospace;
  font-size: 12px;
  line-height: 1.7;
  color: #e2e8f0;
}

.code-label {
  font-size: 10px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: .1em;
  color: var(--muted);
  margin-bottom: 8px;
}

/* ─── STEP GUIDE ─── */
.step-list { counter-reset: step; }

.step {
  display: flex;
  gap: 20px;
  padding: 22px 0;
  border-bottom: 1px solid var(--border);
  position: relative;
}
.step:last-child { border: none; }

.step-num {
  width: 32px; height: 32px;
  border-radius: 50%;
  background: var(--light);
  border: 1px solid var(--border);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  font-weight: 700;
  color: var(--text);
  flex-shrink: 0;
  font-family: 'SF Mono', 'Fira Code', 'Fira Mono', 'Roboto Mono', Menlo, Monaco, 'Courier New', monospace;
}

.step-body { flex: 1; }
.step-body h4 { font-size: 14px; font-weight: 700; margin-bottom: 5px; }
.step-body p { font-size: 13px; color: var(--muted); line-height: 1.6; }
.step-body .step-detail {
  margin-top: 12px;
  padding: 12px 16px;
  background: var(--light);
  border-radius: 8px;
  border-left: 3px solid var(--accent);
  font-size: 12.5px;
  color: var(--text);
  line-height: 1.6;
}

/* ─── RULE BOX ─── */
.rule-box {
  border: 1px solid var(--border);
  border-left: 3px solid var(--accent);
  border-radius: 0 8px 8px 0;
  padding: 16px 20px;
  margin: 16px 0;
  background: var(--accent-light);
}
.rule-box p { font-size: 13px; color: var(--text); line-height: 1.6; }
.rule-box p strong { font-weight: 600; color: var(--accent); }

/* ─── DIVIDER ─── */
.divider { height: 1px; background: var(--border); margin: 48px 0; }

/* ─── TABLE ─── */
.simple-table { width: 100%; border-collapse: collapse; font-size: 13px; }
.simple-table th {
  text-align: left;
  padding: 10px 14px;
  font-size: 10px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: .1em;
  color: var(--muted);
  border-bottom: 2px solid var(--border);
}
.simple-table td { padding: 12px 14px; border-bottom: 1px solid var(--border); color: var(--text); }
.simple-table tr:last-child td { border: none; }
.simple-table tr:hover td { background: var(--light); }
.simple-table td strong { font-weight: 600; }
.simple-table td .mono { font-family: 'SF Mono', 'Fira Code', 'Fira Mono', 'Roboto Mono', Menlo, Monaco, 'Courier New', monospace; font-size: 11.5px; color: var(--accent); }

/* ─── ANIMATIONS ─── */
.reveal {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity .6s cubic-bezier(.22,1,.36,1), transform .6s cubic-bezier(.22,1,.36,1);
}
.reveal.visible { opacity: 1; transform: none; }

.reveal-delay-1 { transition-delay: .08s; }
.reveal-delay-2 { transition-delay: .16s; }
.reveal-delay-3 { transition-delay: .24s; }
.reveal-delay-4 { transition-delay: .32s; }
.reveal-delay-5 { transition-delay: .40s; }

.slide-in {
  opacity: 0;
  transform: translateX(-16px);
  transition: opacity .5s ease, transform .5s ease;
}
.slide-in.visible { opacity: 1; transform: none; }

/* SCROLL PROGRESS */
#progress-bar {
  position: fixed;
  top: 0; left: 230px; right: 0;
  height: 2px;
  background: var(--border);
  z-index: 200;
}
#progress-fill {
  height: 100%;
  background: var(--accent);
  width: 0%;
  transition: width .1s linear;
}

/* PAGE TRANSITION */
.page { animation: none; }
.page.entering { animation: pageIn .35s cubic-bezier(.22,1,.36,1) forwards; }

@keyframes pageIn {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: none; }
}

/* HOVER LIFT */
.lift {
  transition: transform .2s ease, box-shadow .2s ease;
}
.lift:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(0,0,0,.07);
}

/* PILL BADGE */
.pill {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-size: 11px;
  font-weight: 600;
  padding: 4px 12px;
  border-radius: 20px;
  border: 1px solid var(--border);
  color: var(--muted);
}
.pill.accent { color: var(--accent); border-color: rgba(29,78,216,.3); background: var(--accent-light); }
.pill.dark { color: var(--text); border-color: #bbb; background: var(--light); }

/* CHECKLIST */
.checklist { list-style: none; }
.checklist li {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  padding: 8px 0;
  border-bottom: 1px solid var(--border);
  font-size: 13px;
  color: var(--text);
  line-height: 1.5;
}
.checklist li:last-child { border: none; }
.checklist li::before {
  content: '';
  width: 16px; height: 16px;
  border: 1.5px solid var(--border);
  border-radius: 4px;
  flex-shrink: 0;
  margin-top: 1px;
  background: var(--bg);
}

/* SCROLLBAR */
::-webkit-scrollbar { width: 4px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: var(--border); border-radius: 2px; }

/* RESPONSIVE GRID */
.g2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
.g3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 10px; }

/* INLINE CODE */
code {
  font-family: 'SF Mono', 'Fira Code', 'Fira Mono', 'Roboto Mono', Menlo, Monaco, 'Courier New', monospace;
  font-size: 12px;
  background: var(--light);
  padding: 2px 6px;
  border-radius: 4px;
  color: var(--accent);
  border: 1px solid var(--border);
}

/* STAT ROW */
.stat-row {
  display: flex;
  border: 1px solid var(--border);
  border-radius: 10px;
  overflow: hidden;
  margin: 20px 0;
}
.stat-cell {
  flex: 1;
  padding: 24px;
  border-right: 1px solid var(--border);
  text-align: center;
}
.stat-cell:last-child { border: none; }
.stat-cell .v { font-size: 30px; font-weight: 800; color: var(--text); letter-spacing: -.02em; }
.stat-cell .l { font-size: 11px; color: var(--muted); margin-top: 4px; font-weight: 500; }
</style>
</head>
<body>

<div id="progress-bar"><div id="progress-fill"></div></div>

<div id="sidebar">
  <div class="logo">
    <h1>SaaS Creator</h1>
    <p>Roadmap — 6 mois</p>
  </div>
  <nav>
    <div class="nav-label">Vue generale</div>
    <a class="nav-item active" onclick="show('accueil')"><div class="nav-dot"></div>Accueil</a>
    <a class="nav-item" onclick="show('ressources')"><div class="nav-dot"></div>Ressources</a>

    <div class="nav-label">Phases</div>
    <a class="nav-item" onclick="show('p1')"><div class="nav-dot"></div>Phase 1 — Fondations</a>
    <a class="nav-item" onclick="show('p2')"><div class="nav-dot"></div>Phase 2 — React & Next.js</a>
    <a class="nav-item" onclick="show('p3')"><div class="nav-dot"></div>Phase 3 — Backend & BDD</a>
    <a class="nav-item" onclick="show('p4')"><div class="nav-dot"></div>Phase 4 — IA & Features</a>
    <a class="nav-item" onclick="show('p5')"><div class="nav-dot"></div>Phase 5 — Landing Page</a>
    <a class="nav-item" onclick="show('p6')"><div class="nav-dot"></div>Phase 6 — Lancement</a>
  </nav>
</div>

<div id="main">

<!-- ══════════════════════════════ ACCUEIL ══════════════════════════════ -->
<div id="page-accueil" class="page active">
  <div class="hero">
    <div class="hero-label reveal">Roadmap personnelle — Hugo</div>
    <h2 class="reveal reveal-delay-1">De zero a un SaaS qui fait 10k par mois.</h2>
    <p class="reveal reveal-delay-2">Pas une formation. Un plan de construction. Tu apprends en buildant SaaS Creator depuis la semaine 1. Chaque concept appris est applique le jour meme dans ton produit.</p>
    <div class="hero-meta">
      <div class="hero-stat reveal reveal-delay-3"><div class="val">24</div><div class="desc">semaines</div></div>
      <div class="hero-stat reveal reveal-delay-4"><div class="val">5</div><div class="desc">outils dans le SaaS</div></div>
      <div class="hero-stat reveal reveal-delay-5"><div class="val">10k</div><div class="desc">objectif mensuel</div></div>
    </div>
  </div>

  <div class="content">
    <div class="rule-box reveal">
      <p><strong>La regle d'or :</strong> Tu regardes 20 minutes de video. Tu codes la meme chose dans SaaS Creator le meme jour. Pas d'exception. Quelqu'un qui regarde des tutos sans construire reste debutant au bout d'un an. Quelqu'un qui construit depuis le debut est developpeur en 6 mois.</p>
    </div>

    <div class="section-label reveal">Les 6 phases</div>

    <div class="phase-overview reveal">
      <div class="phase-cell" onclick="show('p1')">
        <div class="phase-n">Phase 1</div>
        <h3>Les fondations web</h3>
        <p>HTML, CSS, JavaScript. Tu comprends comment le web fonctionne et tu construis la structure statique du dashboard.</p>
        <div class="weeks">Semaines 1 a 3</div>
      </div>
      <div class="phase-cell" onclick="show('p2')">
        <div class="phase-n">Phase 2</div>
        <h3>React et Next.js</h3>
        <p>Le framework de SaaS Creator. Composants, routing, API routes. Tu construis le vrai dashboard avec navigation.</p>
        <div class="weeks">Semaines 4 a 7</div>
      </div>
      <div class="phase-cell" onclick="show('p3')">
        <div class="phase-n">Phase 3</div>
        <h3>Backend et base de donnees</h3>
        <p>Supabase pour les comptes et les donnees. Stripe pour les paiements. C'est la que ca devient un vrai SaaS.</p>
        <div class="weeks">Semaines 8 a 13</div>
      </div>
      <div class="phase-cell" onclick="show('p4')">
        <div class="phase-n">Phase 4</div>
        <h3>IA et features</h3>
        <p>Claude API pour les analyses. Scraping pour collecter les donnees. Les 5 outils de SaaS Creator prennent vie.</p>
        <div class="weeks">Semaines 14 a 19</div>
      </div>
      <div class="phase-cell" onclick="show('p5')">
        <div class="phase-n">Phase 5</div>
        <h3>Design et landing page</h3>
        <p>Dashboard peaufine avec Shadcn. Landing page sur Framer qui convertit les visiteurs en clients.</p>
        <div class="weeks">Semaines 20 a 22</div>
      </div>
      <div class="phase-cell" onclick="show('p6')">
        <div class="phase-n">Phase 6</div>
        <h3>Deploiement et lancement</h3>
        <p>Vercel, Sentry, domaine. Premiers clients via outreach LinkedIn et groupes e-commerce.</p>
        <div class="weeks">Semaines 23 a 24</div>
      </div>
    </div>

    <div class="section-label reveal">Ce que tu maitrises a la fin</div>

    <div class="g2 reveal">
      <div class="guide-card lift">
        <div class="guide-title">Coder</div>
        <ul>
          <li>HTML, CSS, JavaScript, TypeScript</li>
          <li>React — composants, hooks, state</li>
          <li>Next.js — pages, routing, API routes</li>
          <li>Tailwind CSS et Shadcn/ui</li>
          <li>Async/await, appels API, JSON</li>
          <li>Git — versionner et deployer ton code</li>
        </ul>
      </div>
      <div class="guide-card lift">
        <div class="guide-title">Construire et faire evoluer</div>
        <ul>
          <li>Ajouter une nouvelle feature seul</li>
          <li>Corriger un bug sans etre bloque</li>
          <li>Integrer n'importe quelle API</li>
          <li>Creer et appeler une IA dans ton app</li>
          <li>Gerer une BDD et l'authentification</li>
          <li>Deployer et monitorer un SaaS en prod</li>
        </ul>
      </div>
    </div>

    <div class="section-label reveal">Setup — Jour 1</div>

    <div class="guide-card reveal">
      <div class="guide-title">Logiciels a installer et comptes a creer</div>
      <div class="g2" style="margin-top:16px">
        <div>
          <p style="font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:.08em;color:var(--muted);margin-bottom:10px">Logiciels</p>
          <table class="simple-table">
            <tr><td><strong>VS Code</strong></td><td><span class="mono">code.visualstudio.com</span></td></tr>
            <tr><td><strong>Node.js LTS</strong></td><td><span class="mono">nodejs.org</span></td></tr>
            <tr><td><strong>Git</strong></td><td><span class="mono">git-scm.com</span></td></tr>
          </table>
        </div>
        <div>
          <p style="font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:.08em;color:var(--muted);margin-bottom:10px">Comptes (tous gratuits)</p>
          <table class="simple-table">
            <tr><td><strong>GitHub</strong></td><td><span class="mono">github.com</span></td></tr>
            <tr><td><strong>Supabase</strong></td><td><span class="mono">supabase.com</span></td></tr>
            <tr><td><strong>Vercel</strong></td><td><span class="mono">vercel.com</span></td></tr>
            <tr><td><strong>Stripe</strong></td><td><span class="mono">stripe.com</span></td></tr>
          </table>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════ RESSOURCES ══════════════════════════════ -->
<div id="page-ressources" class="page">
  <div class="hero">
    <div class="hero-label reveal">Catalogue complet</div>
    <h2 class="reveal reveal-delay-1">Les ressources. Rien que les bonnes.</h2>
    <p class="reveal reveal-delay-2">Chaque ressource est choisie parce qu'elle correspond exactement a ce que tu construis. Pas une liste de liens — un chemin avec une logique.</p>
  </div>

  <div class="content">

    <div class="section-label reveal">Apprendre a coder</div>

    <div class="res-block reveal lift">
      <div class="res-header">
        <div class="res-num">01</div>
        <div class="res-main">
          <h3>Grafikart — HTML, CSS, JavaScript, React</h3>
          <p>Le meilleur contenu de developpement web en francais. Des series completes, progressives, avec des projets concrets. C'est ton point de depart — tu suis chaque formation dans l'ordre et tu appliques directement dans SaaS Creator.</p>
          <div class="res-tags">
            <span class="tag dark">Francais</span>
            <span class="tag dark">Gratuit</span>
            <span class="tag blue">Prioritaire</span>
          </div>
        </div>
      </div>
      <div class="res-links-row">
        <a href="https://grafikart.fr/formations/html" target="_blank" class="res-link">Formation HTML</a>
        <a href="https://grafikart.fr/formations/css" target="_blank" class="res-link">Formation CSS</a>
        <a href="https://grafikart.fr/formations/javascript" target="_blank" class="res-link">Formation JavaScript</a>
        <a href="https://grafikart.fr/formations/react" target="_blank" class="res-link">Formation React</a>
        <a href="https://www.youtube.com/c/grafikart/playlists" target="_blank" class="res-link">YouTube</a>
      </div>
    </div>

    <div class="res-block reveal lift">
      <div class="res-header">
        <div class="res-num">02</div>
        <div class="res-main">
          <h3>javascript.info</h3>
          <p>La reference JavaScript. Pas une formation video — un site de documentation pedagogique que tu consultes quand tu bloques sur un concept. Toujours ouvert dans un onglet pendant que tu codes.</p>
          <div class="res-tags">
            <span class="tag dark">Francais / Anglais</span>
            <span class="tag dark">Gratuit</span>
          </div>
        </div>
      </div>
      <div class="res-links-row">
        <a href="https://javascript.info" target="_blank" class="res-link">javascript.info</a>
      </div>
    </div>

    <div class="res-block reveal lift">
      <div class="res-header">
        <div class="res-num">03</div>
        <div class="res-main">
          <h3>The Net Ninja — Series React et Next.js</h3>
          <p>La meilleure chaine anglophone pour les series progressives. Chaque episode construit sur le precedent, avec un projet a la fin. A utiliser apres Grafikart React pour consolider et passer a Next.js. Sous-titres FR disponibles sur YouTube.</p>
          <div class="res-tags">
            <span class="tag dark">Anglais</span>
            <span class="tag dark">Gratuit</span>
            <span class="tag blue">Prioritaire</span>
          </div>
        </div>
      </div>
      <div class="res-links-row">
        <a href="https://www.youtube.com/@NetNinja/playlists" target="_blank" class="res-link">Toutes les playlists</a>
      </div>
    </div>

    <div class="res-block reveal lift">
      <div class="res-header">
        <div class="res-num">04</div>
        <div class="res-main">
          <h3>Documentation officielle React</h3>
          <p>Reecrite en 2023, pedagogique et progressive. Quand tu bloques sur un hook ou un pattern, tu viens ici avant Google. Traduite en francais.</p>
          <div class="res-tags">
            <span class="tag dark">Francais</span>
            <span class="tag dark">Gratuit</span>
          </div>
        </div>
      </div>
      <div class="res-links-row">
        <a href="https://fr.react.dev/learn" target="_blank" class="res-link">Doc React FR</a>
        <a href="https://nextjs.org/docs" target="_blank" class="res-link">Doc Next.js</a>
      </div>
    </div>

    <div class="section-label reveal">Construire un SaaS complet</div>

    <div class="res-block reveal lift">
      <div class="res-header">
        <div class="res-num">05</div>
        <div class="res-main">
          <h3>JavaScript Mastery — SaaS App Full Course 2025</h3>
          <p>Un SaaS construit de A a Z avec Next.js, Supabase et les paiements. Gratuit sur YouTube. C'est ton cours central — meme stack que SaaS Creator, memes problemes a resoudre. Tu le suis en construisant SaaS Creator en parallele : quand il code l'auth, tu codes l'auth de SaaS Creator.</p>
          <div class="res-tags">
            <span class="tag dark">Anglais</span>
            <span class="tag dark">Gratuit</span>
            <span class="tag blue">Incontournable</span>
          </div>
        </div>
      </div>
      <div class="res-links-row">
        <a href="https://www.youtube.com/watch?v=XUkNR-JfHwo" target="_blank" class="res-link">Regarder le cours</a>
        <a href="https://www.youtube.com/@javascriptmastery" target="_blank" class="res-link">Chaine JavaScript Mastery</a>
      </div>
    </div>

    <div class="res-block reveal lift">
      <div class="res-header">
        <div class="res-num">06</div>
        <div class="res-main">
          <h3>Full Stack AI SaaS — Next.js 16, Stripe, Tailwind (2025)</h3>
          <p>Un SaaS avec IA integree, construit et deploye. Exactement les technos de SaaS Creator. A regarder en complement pour voir comment un autre developpeur resout les memes problemes que toi.</p>
          <div class="res-tags">
            <span class="tag dark">Anglais</span>
            <span class="tag dark">Gratuit</span>
            <span class="tag blue">Incontournable</span>
          </div>
        </div>
      </div>
      <div class="res-links-row">
        <a href="https://www.youtube.com/watch?v=ewxUC_zweBg" target="_blank" class="res-link">Regarder le cours</a>
      </div>
    </div>

    <div class="res-block reveal lift">
      <div class="res-header">
        <div class="res-num">07</div>
        <div class="res-main">
          <h3>Next.js SaaS Starter — Code officiel Vercel</h3>
          <p>Le template officiel Vercel pour un SaaS avec Next.js, Stripe et Shadcn. Pas un cours — du code professionnel que tu lis pour comprendre comment les pros structurent les memes features que toi.</p>
          <div class="res-tags">
            <span class="tag dark">Code source</span>
            <span class="tag dark">Gratuit</span>
          </div>
        </div>
      </div>
      <div class="res-links-row">
        <a href="https://github.com/nextjs/saas-starter" target="_blank" class="res-link">GitHub</a>
        <a href="https://vercel.com/templates/next.js/next-js-saas-starter" target="_blank" class="res-link">Template Vercel</a>
      </div>
    </div>

    <div class="res-block reveal lift">
      <div class="res-header">
        <div class="res-num">08</div>
        <div class="res-main">
          <h3>The Road to Next — Cours Next.js complet</h3>
          <p>Le cours Next.js le plus structure du marche. Server components, server actions, patterns avances. A utiliser si tu veux aller plus loin apres les cours gratuits.</p>
          <div class="res-tags">
            <span class="tag dark">Anglais</span>
            <span class="tag dark">Payant (~50 euros)</span>
          </div>
        </div>
      </div>
      <div class="res-links-row">
        <a href="https://www.road-to-next.com/" target="_blank" class="res-link">road-to-next.com</a>
      </div>
    </div>

    <div class="section-label reveal">Docs officielles — toujours ouvertes</div>

    <div class="guide-card reveal">
      <table class="simple-table">
        <thead><tr><th>Outil</th><th>Usage</th><th>Lien</th></tr></thead>
        <tbody>
          <tr><td><strong>Supabase</strong></td><td>Auth, BDD, guide Next.js</td><td><a href="https://supabase.com/docs" target="_blank" class="res-link" style="font-size:12px">supabase.com/docs</a></td></tr>
          <tr><td><strong>Stripe</strong></td><td>Subscriptions, webhooks</td><td><a href="https://stripe.com/docs" target="_blank" class="res-link" style="font-size:12px">stripe.com/docs</a></td></tr>
          <tr><td><strong>Claude API</strong></td><td>Appels IA, prompt engineering</td><td><a href="https://docs.anthropic.com/fr" target="_blank" class="res-link" style="font-size:12px">docs.anthropic.com</a></td></tr>
          <tr><td><strong>Shadcn/ui</strong></td><td>Composants UI prets a l'emploi</td><td><a href="https://ui.shadcn.com/docs" target="_blank" class="res-link" style="font-size:12px">ui.shadcn.com/docs</a></td></tr>
          <tr><td><strong>Framer</strong></td><td>Landing page no-code</td><td><a href="https://www.framer.com/learn/" target="_blank" class="res-link" style="font-size:12px">framer.com/learn</a></td></tr>
          <tr><td><strong>MDN Web Docs</strong></td><td>Reference HTML, CSS, JS</td><td><a href="https://developer.mozilla.org/fr/" target="_blank" class="res-link" style="font-size:12px">developer.mozilla.org</a></td></tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<!-- ══════════════════════════════ PHASE 1 ══════════════════════════════ -->
<div id="page-p1" class="page">
  <div class="hero">
    <div class="hero-label reveal">Phase 1 — Semaines 1 a 3</div>
    <h2 class="reveal reveal-delay-1">Les fondations du web.</h2>
    <p class="reveal reveal-delay-2">HTML, CSS, JavaScript. Tu n'as pas besoin d'etre expert avant de passer a la suite. Tu as besoin de comprendre comment le web fonctionne pour pouvoir lire et modifier le code que tu genereras avec Next.js.</p>
  </div>

  <div class="content">

    <div class="objective reveal">
      <div class="obj-label">Objectif a atteindre</div>
      <h3>A la fin de la semaine 3, tu as cree une page statique qui ressemble au dashboard de SaaS Creator.</h3>
      <p>Sidebar noire a gauche, zone de contenu a droite, header avec le logo, fausses cartes de donnees. Pas encore de logique, pas encore de donnees reelles — juste la structure visuelle. Tu l'as codee toi-meme en HTML et CSS.</p>
    </div>

    <div class="section-label reveal">Ce que tu dois maitriser</div>

    <div class="g2 reveal">
      <div class="guide-card lift">
        <div class="guide-title">HTML — Semaine 1</div>
        <ul>
          <li>Les balises de structure : div, section, header, nav, main</li>
          <li>Les balises de contenu : h1 a h6, p, a, button, input, label</li>
          <li>Les listes : ul, ol, li</li>
          <li>Les attributs : class, id, href, type, placeholder</li>
          <li>Comprendre l'imbrication des elements</li>
          <li>Creer un formulaire basique</li>
        </ul>
      </div>
      <div class="guide-card lift">
        <div class="guide-title">CSS — Semaine 1</div>
        <ul>
          <li>Selecteurs : class, id, element, combinateurs</li>
          <li>Box model : margin, padding, border, width, height</li>
          <li>Flexbox : display flex, justify-content, align-items, gap</li>
          <li>Couleurs, polices, tailles de texte</li>
          <li>Position : relative, absolute, fixed, sticky</li>
          <li>Variables CSS : --couleur-principale, --fond</li>
        </ul>
      </div>
      <div class="guide-card lift">
        <div class="guide-title">JavaScript — Semaines 2-3</div>
        <ul>
          <li>Variables : const et let — quand utiliser lequel</li>
          <li>Fonctions classiques et arrow functions</li>
          <li>Tableaux : map(), filter(), find(), forEach()</li>
          <li>Objets : creer, acceder aux proprietes, destructurer</li>
          <li>DOM : querySelector, addEventListener, innerHTML</li>
          <li>Async/await : fetch une API et afficher la reponse</li>
        </ul>
      </div>
      <div class="guide-card lift">
        <div class="guide-title">Git — Semaine 1</div>
        <ul>
          <li><code>git init</code> — initialiser un projet</li>
          <li><code>git add .</code> — preparer les fichiers</li>
          <li><code>git commit -m "message"</code> — sauvegarder</li>
          <li><code>git push</code> — envoyer sur GitHub</li>
          <li><code>git pull</code> — recuperer les changements</li>
          <li>Creer un repo sur GitHub et le connecter</li>
        </ul>
      </div>
    </div>

    <div class="section-label reveal">Comment tu l'apprends — etape par etape</div>

    <div class="step-list reveal">
      <div class="step">
        <div class="step-num">1</div>
        <div class="step-body">
          <h4>Installer VS Code et configurer l'environnement</h4>
          <p>Installer VS Code, Node.js, Git. Ajouter les extensions Prettier (formatage automatique), GitLens (historique Git), Tailwind IntelliSense. Creer un compte GitHub et faire un premier repo "trendtrack".</p>
          <div class="step-detail">Dans le terminal VS Code, tape <code>node -v</code> et <code>git --version</code>. Si ca affiche des numeros de version, tu es pret.</div>
        </div>
      </div>
      <div class="step">
        <div class="step-num">2</div>
        <div class="step-body">
          <h4>Suivre Grafikart HTML et CSS — en appliquant dans SaaS Creator</h4>
          <p>Regarder chaque video Grafikart HTML et CSS. Apres chaque video, reproduire ce que tu as vu dans un fichier <code>index.html</code> dans ton repo trendtrack. A la fin de la formation CSS, tu dois avoir une page qui ressemble au layout du dashboard.</p>
          <div class="step-detail">Ressource : <a href="https://grafikart.fr/formations/html" target="_blank" style="color:var(--accent)">grafikart.fr/formations/html</a> puis <a href="https://grafikart.fr/formations/css" target="_blank" style="color:var(--accent)">grafikart.fr/formations/css</a></div>
        </div>
      </div>
      <div class="step">
        <div class="step-num">3</div>
        <div class="step-body">
          <h4>Suivre Grafikart JavaScript Niveau 1 et 2</h4>
          <p>Niveau 1 : variables, fonctions, conditions, DOM. Niveau 2 : async/await, fetch, manipulation de tableaux et objets. C'est le niveau 2 qui est le plus important pour SaaS Creator — presque toute la logique repose sur des appels API asynchrones.</p>
          <div class="step-detail">Ressource : <a href="https://grafikart.fr/formations/javascript" target="_blank" style="color:var(--accent)">grafikart.fr/formations/javascript</a> — pour les questions specifiques : <a href="https://javascript.info" target="_blank" style="color:var(--accent)">javascript.info</a></div>
        </div>
      </div>
      <div class="step">
        <div class="step-num">4</div>
        <div class="step-body">
          <h4>Projet final de la phase : la page statique du dashboard</h4>
          <p>Coder en HTML/CSS une page qui ressemble a ton dashboard. Sidebar a gauche avec les 5 noms d'outils. Header avec "SaaS Creator". Zone de contenu avec 3 fausses cartes de donnees. Bouton "Analyser" qui affiche un faux resultat quand on clique (en JavaScript pur).</p>
          <div class="step-detail">Quand cette page est faite et ressemble a ce que tu imagines, tu passes a la Phase 2. Pas avant.</div>
        </div>
      </div>
    </div>

    <div class="section-label reveal">Ressources</div>

    <div class="res-block reveal lift">
      <div class="res-header">
        <div class="res-num">—</div>
        <div class="res-main">
          <h3>Grafikart — HTML, CSS, JavaScript</h3>
          <p>Ton unique source pour cette phase. Series completes en francais, gratuites, dans le bon ordre.</p>
          <div class="res-tags"><span class="tag dark">Francais</span><span class="tag dark">Gratuit</span><span class="tag blue">Prioritaire</span></div>
        </div>
      </div>
      <div class="res-links-row">
        <a href="https://grafikart.fr/formations/html" target="_blank" class="res-link">HTML</a>
        <a href="https://grafikart.fr/formations/css" target="_blank" class="res-link">CSS</a>
        <a href="https://grafikart.fr/formations/javascript" target="_blank" class="res-link">JavaScript</a>
        <a href="https://javascript.info" target="_blank" class="res-link">javascript.info (reference)</a>
        <a href="https://css-tricks.com/snippets/css/a-guide-to-flexbox/" target="_blank" class="res-link">Guide Flexbox</a>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════ PHASE 2 ══════════════════════════════ -->
<div id="page-p2" class="page">
  <div class="hero">
    <div class="hero-label reveal">Phase 2 — Semaines 4 a 7</div>
    <h2 class="reveal reveal-delay-1">React et Next.js.</h2>
    <p class="reveal reveal-delay-2">Le framework sur lequel SaaS Creator est construit. Tu passes de HTML statique a une application React avec des pages, une navigation et des appels API. C'est la que tu commences a avoir quelque chose qui ressemble a un vrai produit.</p>
  </div>

  <div class="content">

    <div class="objective reveal">
      <div class="obj-label">Objectif a atteindre</div>
      <h3>A la fin de la semaine 7, le dashboard SaaS Creator tourne en Next.js avec les 5 pages d'outils navigables.</h3>
      <p>Sidebar avec navigation, header, pages pour chaque outil, un formulaire d'input qui appelle une fausse API route et affiche un faux resultat. Pas encore de vraies donnees — juste la structure complete de l'application.</p>
    </div>

    <div class="section-label reveal">Ce que tu dois maitriser</div>

    <div class="g2 reveal">
      <div class="guide-card lift">
        <div class="guide-title">React — Semaines 4-5</div>
        <ul>
          <li>Composants : une fonction qui retourne du HTML (JSX)</li>
          <li>Props : passer des donnees entre composants parents et enfants</li>
          <li>useState : stocker et modifier une donnee qui peut changer</li>
          <li>useEffect : declencher du code quand le composant se charge</li>
          <li>Listes : afficher un tableau de donnees avec .map()</li>
          <li>Formulaires controles : input lie a un state</li>
        </ul>
      </div>
      <div class="guide-card lift">
        <div class="guide-title">Next.js — Semaines 6-7</div>
        <ul>
          <li>App Router : un dossier = une URL</li>
          <li>layout.tsx : structure commune a toutes les pages</li>
          <li>API Routes : fichiers route.ts qui fonctionnent comme un backend</li>
          <li>Client vs Server components : savoir quand utiliser lequel</li>
          <li>Link : navigation sans rechargement de page</li>
          <li>Variables d'environnement (.env.local)</li>
        </ul>
      </div>
      <div class="guide-card lift">
        <div class="guide-title">TypeScript — base</div>
        <ul>
          <li>Types basiques : string, number, boolean, string[]</li>
          <li>Interfaces : decrire la forme d'un objet</li>
          <li>Types optionnels avec le point d'interrogation</li>
          <li>Typer les props d'un composant React</li>
          <li>Typer les reponses d'une API</li>
        </ul>
      </div>
      <div class="guide-card lift">
        <div class="guide-title">Tailwind et Shadcn/ui</div>
        <ul>
          <li>Classes Tailwind essentielles : flex, grid, p, m, bg, text, rounded</li>
          <li>Breakpoints responsive : md: et lg:</li>
          <li>Installer Shadcn : <code>npx shadcn@latest init</code></li>
          <li>Ajouter des composants : button, card, input, table, badge</li>
          <li>Copier et adapter les composants dans ton projet</li>
        </ul>
      </div>
    </div>

    <div class="section-label reveal">Comment tu l'apprends — etape par etape</div>

    <div class="step-list reveal">
      <div class="step">
        <div class="step-num">1</div>
        <div class="step-body">
          <h4>Creer le projet Next.js SaaS Creator</h4>
          <p>Dans le terminal, dans le dossier ou tu veux ton projet :</p>
          <div class="code-block" style="margin-top:10px"><pre>npx create-next-app@latest trendtrack --typescript --tailwind --app</pre></div>
          <div class="step-detail">Next.js te pose des questions. Reponds oui a tout. Quand c'est fini, <code>cd trendtrack</code> puis <code>npm run dev</code>. Ton SaaS tourne a l'adresse localhost:3000.</div>
        </div>
      </div>
      <div class="step">
        <div class="step-num">2</div>
        <div class="step-body">
          <h4>Suivre Grafikart React puis The Net Ninja Next.js</h4>
          <p>Grafikart React pour les bases des composants et hooks. The Net Ninja pour le routing Next.js App Router et les API routes. Tu suis chaque episode et tu appliques immediatement dans ton projet SaaS Creator.</p>
          <div class="step-detail">Ressources : <a href="https://grafikart.fr/formations/react" target="_blank" style="color:var(--accent)">Grafikart React</a> puis <a href="https://www.youtube.com/@NetNinja/playlists" target="_blank" style="color:var(--accent)">The Net Ninja — playlists Next.js</a></div>
        </div>
      </div>
      <div class="step">
        <div class="step-num">3</div>
        <div class="step-body">
          <h4>Creer la structure des 5 pages d'outils</h4>
          <p>Creer un dossier par outil dans <code>app/(dashboard)/</code>. Chaque dossier contient un fichier <code>page.tsx</code>. Creer le <code>layout.tsx</code> qui contient la sidebar et le header partages.</p>
          <div class="code-block" style="margin-top:10px"><pre>app/
├── (dashboard)/
│   ├── layout.tsx        ← sidebar + header
│   ├── page.tsx          ← accueil
│   ├── funnel-spy/page.tsx
│   ├── email-spy/page.tsx
│   ├── cro-audit/page.tsx
│   ├── upsell/page.tsx
│   └── ad-tracker/page.tsx</pre></div>
        </div>
      </div>
      <div class="step">
        <div class="step-num">4</div>
        <div class="step-body">
          <h4>Installer Shadcn et construire les composants UI</h4>
          <p>Installer Shadcn, ajouter les composants dont tu as besoin, et construire les formulaires d'input pour chaque outil (un champ URL + un bouton Analyser).</p>
          <div class="code-block" style="margin-top:10px"><pre>npx shadcn@latest init
npx shadcn@latest add button card input table badge dialog</pre></div>
          <div class="step-detail">Quand tu cliques sur "Analyser", ca doit appeler une API route vide qui retourne <code>{"message": "OK"}</code> et l'afficher. C'est la base que tu rempliras en Phase 4.</div>
        </div>
      </div>
    </div>

    <div class="section-label reveal">Ressources</div>

    <div class="res-block reveal lift">
      <div class="res-header">
        <div class="res-num">—</div>
        <div class="res-main">
          <h3>Grafikart React + The Net Ninja + Doc officielle</h3>
          <div class="res-tags"><span class="tag dark">Francais / Anglais</span><span class="tag dark">Gratuit</span><span class="tag blue">Prioritaire</span></div>
        </div>
      </div>
      <div class="res-links-row">
        <a href="https://grafikart.fr/formations/react" target="_blank" class="res-link">Grafikart React</a>
        <a href="https://www.youtube.com/@NetNinja/playlists" target="_blank" class="res-link">The Net Ninja</a>
        <a href="https://fr.react.dev/learn" target="_blank" class="res-link">Doc React FR</a>
        <a href="https://nextjs.org/docs" target="_blank" class="res-link">Doc Next.js</a>
        <a href="https://ui.shadcn.com/docs" target="_blank" class="res-link">Shadcn/ui</a>
        <a href="https://www.shadcnblocks.com" target="_blank" class="res-link">Shadcn Blocks</a>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════ PHASE 3 ══════════════════════════════ -->
<div id="page-p3" class="page">
  <div class="hero">
    <div class="hero-label reveal">Phase 3 — Semaines 8 a 13</div>
    <h2 class="reveal reveal-delay-1">Backend, base de donnees et paiements.</h2>
    <p class="reveal reveal-delay-2">Supabase pour les comptes utilisateurs et les donnees. Stripe pour les abonnements. A la fin de cette phase, quelqu'un peut s'inscrire, choisir un plan, payer, et acceder au dashboard. C'est la que SaaS Creator devient un vrai SaaS.</p>
  </div>

  <div class="content">

    <div class="objective reveal">
      <div class="obj-label">Objectif a atteindre</div>
      <h3>A la fin de la semaine 13, un utilisateur peut creer un compte, payer 49 euros et acceder au dashboard.</h3>
      <p>Pages de connexion et d'inscription fonctionnelles. Redirection automatique vers le dashboard apres connexion. Page de pricing avec les 3 plans. Stripe Checkout qui fonctionne. Acces bloque si pas d'abonnement actif.</p>
    </div>

    <div class="rule-box reveal">
      <p><strong>Ressource principale pour cette phase :</strong> le cours <a href="https://www.youtube.com/watch?v=XUkNR-JfHwo" target="_blank" style="color:var(--accent)">JavaScript Mastery SaaS App Full Course 2025</a> couvre exactement Supabase + Auth + Stripe dans le bon ordre. Tu le suis en construisant SaaS Creator en parallele.</p>
    </div>

    <div class="section-label reveal">Ce que tu dois maitriser</div>

    <div class="g2 reveal">
      <div class="guide-card lift">
        <div class="guide-title">Supabase Auth — Semaines 8-9</div>
        <ul>
          <li>Creer un projet Supabase et recuperer les cles API</li>
          <li>Installer et configurer le client Supabase dans Next.js</li>
          <li>Inscription avec email et mot de passe</li>
          <li>Connexion et deconnexion</li>
          <li>Middleware Next.js : rediriger si pas connecte</li>
          <li>Afficher l'email de l'utilisateur dans le header</li>
        </ul>
      </div>
      <div class="guide-card lift">
        <div class="guide-title">Supabase BDD — Semaines 9-10</div>
        <ul>
          <li>Creer des tables dans l'interface Supabase</li>
          <li>Inserer, lire, modifier et supprimer des donnees (CRUD)</li>
          <li>Row Level Security : chaque user ne voit que ses donnees</li>
          <li>Politique RLS : <code>auth.uid() = user_id</code></li>
          <li>Sauvegarder les resultats d'analyse en BDD</li>
          <li>Afficher l'historique des analyses d'un utilisateur</li>
        </ul>
      </div>
      <div class="guide-card lift">
        <div class="guide-title">Stripe — Semaines 11-12</div>
        <ul>
          <li>Creer les 3 produits dans le dashboard Stripe</li>
          <li>API route qui cree une session Stripe Checkout</li>
          <li>Redirection vers Stripe, puis retour vers l'app</li>
          <li>Webhook Stripe : recevoir les evenements de paiement</li>
          <li>Mettre a jour la BDD quand un paiement est confirme</li>
          <li>Bloquer l'acces si l'abonnement est inactif</li>
        </ul>
      </div>
      <div class="guide-card lift">
        <div class="guide-title">Architecture BDD SaaS Creator</div>
        <ul>
          <li>Table <code>subscriptions</code> : plan, statut, ID Stripe</li>
          <li>Table <code>analyses</code> : outil, URL analysee, resultat JSON</li>
          <li>Table <code>tracked_brands</code> : marques suivies (Ad Tracker)</li>
          <li>Relier chaque table a l'utilisateur par son ID</li>
          <li>RLS active sur toutes les tables</li>
        </ul>
      </div>
    </div>

    <div class="section-label reveal">Comment tu l'apprends — etape par etape</div>

    <div class="step-list reveal">
      <div class="step">
        <div class="step-num">1</div>
        <div class="step-body">
          <h4>Configurer Supabase dans ton projet Next.js</h4>
          <p>Creer un projet Supabase (gratuit). Recuperer les cles dans Settings &gt; API. Installer dans ton projet :</p>
          <div class="code-block" style="margin-top:10px"><pre>npm install @supabase/supabase-js @supabase/ssr</pre></div>
          <div class="step-detail">Ajouter les cles dans <code>.env.local</code> : NEXT_PUBLIC_SUPABASE_URL et NEXT_PUBLIC_SUPABASE_ANON_KEY. Suivre le quickstart officiel Supabase + Next.js.</div>
        </div>
      </div>
      <div class="step">
        <div class="step-num">2</div>
        <div class="step-body">
          <h4>Creer les pages de connexion et d'inscription</h4>
          <p>Pages <code>app/(auth)/login/page.tsx</code> et <code>app/(auth)/signup/page.tsx</code> avec les formulaires Shadcn. Connecter les formulaires a Supabase Auth. Tester en creant un vrai compte.</p>
        </div>
      </div>
      <div class="step">
        <div class="step-num">3</div>
        <div class="step-body">
          <h4>Proteger les routes du dashboard</h4>
          <p>Creer <code>middleware.ts</code> a la racine du projet. Si l'utilisateur n'est pas connecte et essaie d'acceder a /dashboard, il est redirige vers /login automatiquement.</p>
          <div class="step-detail">La doc Supabase explique exactement comment faire ca avec leur helper <code>createMiddlewareClient</code>.</div>
        </div>
      </div>
      <div class="step">
        <div class="step-num">4</div>
        <div class="step-body">
          <h4>Creer les tables Supabase et activer le RLS</h4>
          <p>Dans l'interface Supabase, Table Editor, creer les tables analyses et subscriptions. Dans Authentication &gt; Policies, activer RLS et creer la politique : <code>user_id = auth.uid()</code>.</p>
        </div>
      </div>
      <div class="step">
        <div class="step-num">5</div>
        <div class="step-body">
          <h4>Integrer Stripe et les webhooks</h4>
          <p>Creer les 3 produits dans Stripe Dashboard. Installer Stripe dans le projet. Creer l'API route de checkout. Configurer le webhook pour recevoir les evenements de paiement et mettre a jour Supabase.</p>
          <div class="code-block" style="margin-top:10px"><pre>npm install stripe @stripe/stripe-js</pre></div>
        </div>
      </div>
    </div>

    <div class="section-label reveal">Ressources</div>

    <div class="res-block reveal lift">
      <div class="res-header">
        <div class="res-num">—</div>
        <div class="res-main">
          <h3>JavaScript Mastery SaaS Course + Docs officielles</h3>
          <div class="res-tags"><span class="tag dark">Anglais</span><span class="tag dark">Gratuit</span><span class="tag blue">Incontournable</span></div>
        </div>
      </div>
      <div class="res-links-row">
        <a href="https://www.youtube.com/watch?v=XUkNR-JfHwo" target="_blank" class="res-link">JS Mastery SaaS Course</a>
        <a href="https://supabase.com/docs/guides/getting-started/quickstarts/nextjs" target="_blank" class="res-link">Supabase + Next.js</a>
        <a href="https://www.youtube.com/@Supabase" target="_blank" class="res-link">YouTube Supabase</a>
        <a href="https://stripe.com/docs/billing/subscriptions/overview" target="_blank" class="res-link">Stripe Subscriptions</a>
        <a href="https://stripe.com/docs/webhooks" target="_blank" class="res-link">Stripe Webhooks</a>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════ PHASE 4 ══════════════════════════════ -->
<div id="page-p4" class="page">
  <div class="hero">
    <div class="hero-label reveal">Phase 4 — Semaines 14 a 19</div>
    <h2 class="reveal reveal-delay-1">IA et features. Le coeur du produit.</h2>
    <p class="reveal reveal-delay-2">Claude API pour les analyses intelligentes. Scraping pour extraire le contenu des pages. Les 5 outils de SaaS Creator sont codes un par un. C'est la phase la plus longue et la plus satisfaisante.</p>
  </div>

  <div class="content">

    <div class="objective reveal">
      <div class="obj-label">Objectif a atteindre</div>
      <h3>A la fin de la semaine 19, les 5 outils de SaaS Creator fonctionnent avec de vraies donnees.</h3>
      <p>Un utilisateur peut entrer une URL, recevoir une analyse IA, voir son score, lire les recommandations, et retrouver ses analyses passees dans l'historique. Tout est sauvegarde en BDD Supabase.</p>
    </div>

    <div class="section-label reveal">Ce que tu dois maitriser</div>

    <div class="g2 reveal">
      <div class="guide-card lift">
        <div class="guide-title">Claude API</div>
        <ul>
          <li>Creer un compte Anthropic et recuperer la cle API</li>
          <li>Installer le SDK : <code>npm install @anthropic-ai/sdk</code></li>
          <li>Appeler Claude depuis une API route Next.js</li>
          <li>Ecrire un prompt systeme clair et precis</li>
          <li>Demander une reponse en JSON — toujours</li>
          <li>Parser le JSON et gerer les erreurs</li>
        </ul>
      </div>
      <div class="guide-card lift">
        <div class="guide-title">Prompt Engineering</div>
        <ul>
          <li>Donner un role : "Tu es un expert CRO e-commerce..."</li>
          <li>Specifier le format exact : JSON avec la structure attendue</li>
          <li>Definir les criteres d'evaluation dans le prompt</li>
          <li>Tester et affiner iterativement</li>
          <li>Limiter les tokens pour controler le cout</li>
          <li>Gerer les cas ou la reponse n'est pas du JSON valide</li>
        </ul>
      </div>
      <div class="guide-card lift">
        <div class="guide-title">Scraping — Cheerio</div>
        <ul>
          <li>Installer : <code>npm install cheerio</code></li>
          <li>Fetcher le HTML d'une URL avec fetch()</li>
          <li>Charger le HTML dans Cheerio avec <code>cheerio.load()</code></li>
          <li>Extraire les titres, le texte, les boutons, les liens</li>
          <li>Nettoyer et tronquer le contenu avant de l'envoyer a Claude</li>
          <li>Gerer les erreurs (URL invalide, site inaccessible)</li>
        </ul>
      </div>
      <div class="guide-card lift">
        <div class="guide-title">Build des 5 outils — le process</div>
        <ul>
          <li>1. Page UI : formulaire + zone d'affichage des resultats</li>
          <li>2. API route : endpoint qui recoit les donnees</li>
          <li>3. Scraping : extraire le contenu de la cible</li>
          <li>4. Prompt Claude : envoyer et recevoir le JSON d'analyse</li>
          <li>5. Affichage : parser et afficher dans des composants React</li>
          <li>6. Sauvegarde : stocker en BDD + page historique</li>
        </ul>
      </div>
    </div>

    <div class="section-label reveal">Exemple — Outil 1 : Funnel Spy</div>

    <div class="code-label reveal">lib/claude.ts — client reutilisable</div>
    <div class="code-block reveal"><pre>import Anthropic from '@anthropic-ai/sdk'

const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY })

export async function analyzeWithClaude(content: string, systemPrompt: string) {
  const message = await client.messages.create({
    model: 'claude-opus-4-6',
    max_tokens: 2048,
    system: systemPrompt,
    messages: [{ role: 'user', content }]
  })
  const text = message.content[0].type === 'text' ? message.content[0].text : ''
  return JSON.parse(text) // toujours dans un try/catch
}</pre></div>

    <div class="code-label reveal" style="margin-top:20px">Prompt systeme pour l'analyse de funnel</div>
    <div class="code-block reveal"><pre>const FUNNEL_PROMPT = `
Tu es un expert en funnels de vente e-commerce high ticket.
Analyse le contenu HTML fourni et retourne UNIQUEMENT un JSON valide.

Format obligatoire :
{
  "score": number (0 a 100),
  "headline": "la promesse principale de la page",
  "cta_primary": "texte du bouton principal",
  "stages": ["etape 1", "etape 2"],
  "strengths": ["point fort 1", "point fort 2"],
  "improvements": ["amelioration 1", "amelioration 2"],
  "verdict": "resume en une phrase"
}
`</pre></div>

    <div class="section-label reveal">Ressources</div>

    <div class="res-block reveal lift">
      <div class="res-header">
        <div class="res-num">—</div>
        <div class="res-main">
          <h3>Full Stack AI SaaS 2025 + Claude API Docs</h3>
          <div class="res-tags"><span class="tag dark">Anglais</span><span class="tag dark">Gratuit</span><span class="tag blue">Incontournable</span></div>
        </div>
      </div>
      <div class="res-links-row">
        <a href="https://www.youtube.com/watch?v=ewxUC_zweBg" target="_blank" class="res-link">Full Stack AI SaaS 2025</a>
        <a href="https://docs.anthropic.com/fr" target="_blank" class="res-link">Claude API Docs</a>
        <a href="https://docs.anthropic.com/fr/docs/build-with-claude/prompt-engineering/overview" target="_blank" class="res-link">Guide Prompt Engineering</a>
        <a href="https://github.com/nextjs/saas-starter" target="_blank" class="res-link">SaaS Starter (reference)</a>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════ PHASE 5 ══════════════════════════════ -->
<div id="page-p5" class="page">
  <div class="hero">
    <div class="hero-label reveal">Phase 5 — Semaines 20 a 22</div>
    <h2 class="reveal reveal-delay-1">Design et landing page avec Framer.</h2>
    <p class="reveal reveal-delay-2">Le produit fonctionne. Il faut maintenant le rendre beau et creer la page qui convainc les visiteurs de s'inscrire. Dashboard peaufine avec Shadcn. Landing page sur Framer.</p>
  </div>

  <div class="content">

    <div class="objective reveal">
      <div class="obj-label">Objectif a atteindre</div>
      <h3>A la fin de la semaine 22, SaaS Creator a un dashboard propre et une landing page qui donne envie de s'inscrire.</h3>
      <p>Dashboard avec loading states, empty states, gestion des erreurs visible. Landing page sur Framer avec hero, features, temoignages, pricing et CTA vers l'inscription. Les deux sont relies : le CTA de la landing redirige vers la page d'inscription du SaaS.</p>
    </div>

    <div class="section-label reveal">Ce que tu dois maitriser</div>

    <div class="g2 reveal">
      <div class="guide-card lift">
        <div class="guide-title">Design du dashboard</div>
        <ul>
          <li>Loading states : skeleton loaders pendant les appels API</li>
          <li>Empty states : message quand il n'y a pas encore de donnees</li>
          <li>Error states : afficher l'erreur proprement si ca plante</li>
          <li>Toast notifications : confirmer les actions utilisateur</li>
          <li>Responsive : verifier que ca marche sur mobile</li>
          <li>Coherence visuelle : meme palette, meme espacement partout</li>
        </ul>
      </div>
      <div class="guide-card lift">
        <div class="guide-title">Landing page Framer</div>
        <ul>
          <li>Partir d'un template SaaS Framer existant</li>
          <li>Hero : headline + sous-titre + CTA + screenshot du dashboard</li>
          <li>Section features : les 5 outils avec descriptions courtes</li>
          <li>Section comment ca marche : 3 etapes visuelles</li>
          <li>Pricing : les 3 plans avec les prix et le CTA</li>
          <li>Footer avec liens legaux et contact</li>
        </ul>
      </div>
    </div>

    <div class="rule-box reveal">
      <p><strong>Framer est separe de ton Next.js app.</strong> La landing page est un site Framer independant heberge sur un sous-domaine (trendtrack.fr) qui redirige vers ton app (app.trendtrack.fr). Tu n'as pas besoin de coder la landing en React.</p>
    </div>

    <div class="section-label reveal">Ressources</div>

    <div class="res-block reveal lift">
      <div class="res-header">
        <div class="res-num">—</div>
        <div class="res-main">
          <h3>Framer Learn + Shadcn Blocks</h3>
          <div class="res-tags"><span class="tag dark">Anglais</span><span class="tag dark">Gratuit</span></div>
        </div>
      </div>
      <div class="res-links-row">
        <a href="https://www.framer.com/learn/" target="_blank" class="res-link">Framer Learn</a>
        <a href="https://www.framer.com/templates/" target="_blank" class="res-link">Templates SaaS Framer</a>
        <a href="https://www.shadcnblocks.com" target="_blank" class="res-link">Shadcn Blocks</a>
        <a href="https://magicui.design" target="_blank" class="res-link">Magic UI</a>
        <a href="https://ui.aceternity.com" target="_blank" class="res-link">Aceternity UI</a>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════ PHASE 6 ══════════════════════════════ -->
<div id="page-p6" class="page">
  <div class="hero">
    <div class="hero-label reveal">Phase 6 — Semaines 23 a 24</div>
    <h2 class="reveal reveal-delay-1">Deploiement et premiers clients.</h2>
    <p class="reveal reveal-delay-2">Tout est en ligne. Monitoring en place. Et tu commences a acquérir les premiers clients via outreach direct.</p>
  </div>

  <div class="content">

    <div class="objective reveal">
      <div class="obj-label">Objectif a atteindre</div>
      <h3>A la fin de la semaine 24, SaaS Creator est en ligne et tu as les premiers euros entrants.</h3>
      <p>Domaine configure, Stripe en mode live, Sentry installe, landing page en ligne. Et au moins 3 conversations avec des e-commerçants potentiels.</p>
    </div>

    <div class="section-label reveal">Checklist deploiement</div>

    <div class="guide-card reveal">
      <ul class="checklist">
        <li>Compte Vercel cree et repo GitHub connecte</li>
        <li>Toutes les variables d'environnement ajoutees dans Vercel</li>
        <li>Domaine personnalise configure (trendtrack.fr)</li>
        <li>Stripe passe en mode Live (pas Test)</li>
        <li>Webhooks Stripe configures avec l'URL de production</li>
        <li>Sentry installe et teste (<code>npx @sentry/wizard@latest -i nextjs</code>)</li>
        <li>Flow complet teste : inscription → paiement → acces dashboard</li>
        <li>Les 5 outils testes avec de vraies URLs</li>
        <li>Landing Framer en ligne avec CTA vers l'inscription</li>
        <li>Email de support configure</li>
      </ul>
    </div>

    <div class="section-label reveal">Premiers clients — comment faire</div>

    <div class="step-list reveal">
      <div class="step">
        <div class="step-num">1</div>
        <div class="step-body">
          <h4>Outreach LinkedIn — 20 messages par jour</h4>
          <p>Cibler des e-commerçants avec des produits a 300 euros et plus. Message court, direct, avec une proposition concrete : acces gratuit 14 jours en echange d'un retour.</p>
          <div class="step-detail">"Salut [Prenom], j'ai construit un outil qui montre le funnel complet de n'importe quelle marque e-commerce en 30 secondes. Je cherche des e-commercants pour le tester gratuitement 14 jours. T'as 20 min cette semaine ?"</div>
        </div>
      </div>
      <div class="step">
        <div class="step-num">2</div>
        <div class="step-body">
          <h4>Groupes Facebook e-commerce</h4>
          <p>Publier dans les groupes dropshipping et e-commerce francophones en presentant l'outil comme un projet personnel que tu as construit et que tu cherches a faire tester. Pas de pitch commercial — partage authentique.</p>
        </div>
      </div>
      <div class="step">
        <div class="step-num">3</div>
        <div class="step-body">
          <h4>Contenu LinkedIn et TikTok</h4>
          <p>"J'ai construit un SaaS a 18 ans en 6 mois sans experience." Le parcours attire des clients autant que l'outil. Documenter la construction attire une audience qui devient des clients.</p>
        </div>
      </div>
    </div>

    <div class="section-label reveal">Ressources</div>

    <div class="res-block reveal lift">
      <div class="res-header">
        <div class="res-num">—</div>
        <div class="res-main">
          <h3>Vercel + Sentry + Stripe CLI</h3>
          <div class="res-tags"><span class="tag dark">Anglais</span><span class="tag dark">Gratuit</span></div>
        </div>
      </div>
      <div class="res-links-row">
        <a href="https://vercel.com/docs" target="_blank" class="res-link">Vercel Docs</a>
        <a href="https://sentry.io" target="_blank" class="res-link">Sentry</a>
        <a href="https://stripe.com/docs/stripe-cli" target="_blank" class="res-link">Stripe CLI</a>
      </div>
    </div>
  </div>
</div>

</div><!-- /main -->

<script>
// ─── PAGE SWITCHING ───
function show(pageId) {
  document.querySelectorAll('.page').forEach(p => { p.classList.remove('active', 'entering'); });
  document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));

  const page = document.getElementById('page-' + pageId);
  if (!page) return;
  page.classList.add('active', 'entering');
  window.scrollTo({ top: 0, behavior: 'smooth' });

  // Find and activate matching nav item
  document.querySelectorAll('.nav-item').forEach(n => {
    if (n.getAttribute('onclick') && n.getAttribute('onclick').includes("'" + pageId + "'")) {
      n.classList.add('active');
    }
  });

  // Trigger reveals for new page
  setTimeout(() => triggerReveals(page), 50);
}

// ─── SCROLL REVEAL ───
function triggerReveals(container) {
  const els = (container || document).querySelectorAll('.reveal:not(.visible)');
  els.forEach((el, i) => {
    setTimeout(() => {
      el.classList.add('visible');
    }, i * 60);
  });
}

// Intersection Observer for scroll-triggered reveals
const revealObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      revealObserver.unobserve(entry.target);
    }
  });
}, { threshold: 0.08, rootMargin: '0px 0px -40px 0px' });

function observeReveals() {
  document.querySelectorAll('.reveal').forEach(el => revealObserver.observe(el));
}

// ─── SCROLL PROGRESS ───
const main = document.getElementById('main');
const fill = document.getElementById('progress-fill');

function updateProgress() {
  const activePage = document.querySelector('.page.active');
  if (!activePage) return;
  const scrollTop = window.scrollY;
  const total = document.documentElement.scrollHeight - window.innerHeight;
  const pct = total > 0 ? Math.min(100, (scrollTop / total) * 100) : 0;
  fill.style.width = pct + '%';
}

window.addEventListener('scroll', updateProgress, { passive: true });

// ─── INIT ───
window.addEventListener('DOMContentLoaded', () => {
  observeReveals();
  triggerReveals(document.querySelector('.page.active'));

  // Phase cells click animation
  document.querySelectorAll('.phase-cell').forEach(cell => {
    cell.style.transition = 'background .2s, transform .15s';
    cell.addEventListener('mousedown', () => cell.style.transform = 'scale(.98)');
    cell.addEventListener('mouseup', () => cell.style.transform = '');
    cell.addEventListener('mouseleave', () => cell.style.transform = '');
  });
});
</script>
</body>
</htm
