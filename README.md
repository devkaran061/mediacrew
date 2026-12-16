<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#080812" />
  <meta name="description" content="Creative applicant portfolio for the Parul University Media Crew." />
  <title>Media Crew Applicant | Parul University</title>
    <link rel="stylesheet" href="style.css" />
<style>
  :root {
      --bg: #080812;
      --panel: rgba(19, 19, 38, .78);
      --panel-strong: #121226;
      --text: #f7f5ff;
      --muted: #aaa8c2;
      --line: rgba(197, 183, 255, .16);
      --violet: #a66bff;
      --pink: #ff55c8;
      --cyan: #45d8ff;
      --lime: #d5ff78;
      --radius: 25px;
      --shadow: 0 24px 80px rgba(0,0,0,.42);
      --max: 1180px;
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; scroll-padding-top: 90px; }
    body {
      margin: 0;
      color: var(--text);
      background:
        radial-gradient(ellipse at 8% 12%, rgba(166,107,255,.16), transparent 30%),
        radial-gradient(ellipse at 92% 28%, rgba(69,216,255,.11), transparent 28%),
        radial-gradient(ellipse at 52% 88%, rgba(255,85,200,.09), transparent 35%),
        var(--bg);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      line-height: 1.55;
      overflow-x: hidden;
    }
    a { color: inherit; text-decoration: none; }
    button { font: inherit; }
    .noise {
      pointer-events: none; position: fixed; inset: 0; z-index: 5; opacity: .035;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 180 180' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='.45'/%3E%3C/svg%3E");
    }
    .shell { width: min(var(--max), calc(100% - 44px)); margin: 0 auto; }
    .topbar {
      position: sticky; top: 0; z-index: 20; backdrop-filter: blur(18px);
      background: rgba(8,8,18,.76); border-bottom: 1px solid rgba(255,255,255,.07);
    }
    .nav { min-height: 76px; display: flex; align-items: center; justify-content: space-between; gap: 24px; }
    .brand { display: flex; align-items: center; gap: 12px; font-weight: 800; letter-spacing: -.04em; }
    .brand-mark {
      width: 38px; height: 38px; display: grid; place-items: center; border-radius: 12px;
      background: linear-gradient(135deg, var(--violet), var(--pink) 60%, var(--cyan));
      color: #090914; box-shadow: 0 0 28px rgba(166,107,255,.3);
    }
    .brand small { display: block; font-size: 9px; letter-spacing: .2em; color: var(--muted); font-weight: 700; margin-top: -2px; }
    .links { display: flex; align-items: center; gap: 28px; color: #c9c6dc; font-size: 13px; }
    .links a { transition: color .2s ease; }
    .links a:hover { color: #fff; }
    .nav-cta, .button {
      display: inline-flex; justify-content: center; align-items: center; gap: 10px;
      border: 1px solid rgba(255,255,255,.2); border-radius: 999px; padding: 12px 18px;
      font-size: 12px; font-weight: 750; color: white;
      background: linear-gradient(110deg, rgba(166,107,255,.2), rgba(255,85,200,.12));
      box-shadow: inset 0 0 20px rgba(255,255,255,.025), 0 8px 28px rgba(0,0,0,.18);
      transition: transform .2s ease, border-color .2s ease, box-shadow .2s ease;
    }
    .nav-cta:hover, .button:hover { transform: translateY(-2px); border-color: rgba(255,255,255,.5); box-shadow: 0 10px 32px rgba(166,107,255,.18); }
    .menu-toggle { display: none; border: 1px solid var(--line); color: white; background: var(--panel); border-radius: 12px; padding: 9px 12px; }

    .hero { min-height: 690px; display: grid; align-items: center; position: relative; isolation: isolate; padding: 74px 0 84px; }
    .hero::before {
      content: ""; position: absolute; z-index: -2; inset: 18px -5vw 22px 22%; border-radius: 38px;
      background: url("media-crew-hero.jpg") center / cover no-repeat;
      opacity: .78; filter: saturate(1.08);
      mask-image: linear-gradient(90deg, transparent 0%, #000 24%, #000 100%);
    }
    .hero::after {
      content: ""; position: absolute; z-index: -1; inset: 18px -5vw 22px 15%; border-radius: 38px;
      background: linear-gradient(90deg, var(--bg) 0%, rgba(8,8,18,.91) 18%, rgba(8,8,18,.48) 53%, rgba(8,8,18,.04) 100%),
                  linear-gradient(0deg, var(--bg) 0%, transparent 26%, transparent 74%, var(--bg) 100%);
    }
    .hero-content { max-width: 650px; padding: 34px 0; }
    .eyebrow { display: flex; align-items: center; gap: 12px; color: var(--lime); font-size: 10px; text-transform: uppercase; letter-spacing: .28em; font-weight: 800; }
    .eyebrow::before { content: ""; width: 34px; height: 1px; background: currentColor; box-shadow: 0 0 12px currentColor; }
    h1 { margin: 22px 0 18px; font-size: clamp(46px, 7vw, 88px); line-height: .96; letter-spacing: -.075em; font-weight: 850; }
    .gradient-text { background: linear-gradient(95deg, #bd8bff 0%, #ff70cc 54%, #62dfff 100%); -webkit-background-clip: text; background-clip: text; color: transparent; }
    .hero-sub { color: #e1ddef; font-size: clamp(15px, 2vw, 19px); letter-spacing: .04em; margin: 0 0 16px; }
    .hero-copy { max-width: 480px; color: var(--muted); font-size: 15px; }
    .hero-actions { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 28px; }
    .button.primary { color: #0a0912; border: 0; background: linear-gradient(100deg, #c28fff, #ff7bcc 58%, #84e9ff); }
    .button.ghost { background: rgba(255,255,255,.035); }
    .hero-stamp {
      position: absolute; right: 2%; bottom: 58px; width: 118px; height: 118px; border: 1px solid rgba(255,255,255,.3);
      border-radius: 50%; display: grid; place-items: center; text-align: center; color: #e6dfff;
      font-size: 9px; line-height: 1.6; letter-spacing: .2em; text-transform: uppercase;
      background: rgba(12,11,28,.5); backdrop-filter: blur(10px); transform: rotate(10deg);
    }
    .hero-stamp strong { display: block; font-size: 22px; letter-spacing: -.06em; color: var(--lime); }
    .scroll-cue { display: inline-flex; align-items: center; gap: 10px; color: #88859f; font-size: 10px; letter-spacing: .2em; text-transform: uppercase; margin-top: 52px; }
    .scroll-cue span { width: 36px; height: 1px; background: linear-gradient(90deg, var(--pink), transparent); }

    section { padding: 36px 0 48px; }
    .section-head { display: flex; align-items: end; justify-content: space-between; gap: 24px; margin-bottom: 22px; }
    .kicker { color: var(--pink); text-transform: uppercase; font-size: 10px; letter-spacing: .25em; font-weight: 800; }
    h2 { margin: 7px 0 0; font-size: clamp(28px, 4vw, 43px); line-height: 1; letter-spacing: -.06em; }
    .section-note { max-width: 390px; color: var(--muted); font-size: 13px; }
    .grid-about { display: grid; grid-template-columns: 1.3fr .7fr; gap: 18px; }
    .glass {
      position: relative; border: 1px solid var(--line); border-radius: var(--radius);
      background: linear-gradient(145deg, rgba(26,24,50,.88), rgba(12,12,27,.85));
      box-shadow: var(--shadow); overflow: hidden;
    }
    .glass::before { content: ""; position: absolute; inset: 0; pointer-events: none; border-radius: inherit; padding: 1px;
      background: linear-gradient(135deg, rgba(184,135,255,.45), transparent 36%, rgba(69,216,255,.23));
      -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0); -webkit-mask-composite: xor; mask-composite: exclude; }
    .about-card { padding: 30px; }
    .about-top { display: flex; align-items: start; gap: 18px; }
    .avatar {
      flex: 0 0 82px; height: 82px; display: grid; place-items: center; border-radius: 23px;
      background: radial-gradient(circle at 30% 20%, rgba(255,255,255,.35), transparent 33%), linear-gradient(135deg, #8454cb, #e74fbb 60%, #45d8ff);
      color: #fff; font-size: 25px; font-weight: 850; letter-spacing: -.08em; box-shadow: 0 10px 35px rgba(166,107,255,.24);
    }
    .about-card h3 { margin: 0 0 8px; font-size: 23px; letter-spacing: -.05em; }
    .about-card p { margin: 0; color: var(--muted); font-size: 13px; }
    .detail-row { border-top: 1px solid var(--line); margin-top: 24px; padding-top: 19px; display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; }
    .detail small { display: block; font-size: 9px; text-transform: uppercase; letter-spacing: .17em; color: #83809d; margin-bottom: 4px; }
    .detail strong { font-size: 12px; color: #f0edff; font-weight: 650; }
    .skills-card { padding: 28px; }
    .skills-card h3 { margin: 0 0 7px; font-size: 21px; letter-spacing: -.045em; }
    .skills-card > p { font-size: 12px; color: var(--muted); margin: 0 0 18px; }
    .skill-list { display: flex; flex-wrap: wrap; gap: 9px; }
    .skill { padding: 9px 12px; border: 1px solid rgba(255,255,255,.11); border-radius: 999px; color: #ddd7f4; background: rgba(255,255,255,.035); font-size: 11px; }
    .skill::before { content: "✦"; color: var(--cyan); margin-right: 7px; }

    .work-wrap { padding: 30px; }
    .work-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; }
    .work-card { min-width: 0; }
    .work-thumb {
      min-height: 190px; border-radius: 18px; border: 1px solid rgba(255,255,255,.13); overflow: hidden;
      display: flex; align-items: end; padding: 17px; position: relative;
      background: radial-gradient(circle at 80% 16%, rgba(69,216,255,.6), transparent 24%), radial-gradient(circle at 25% 85%, rgba(255,85,200,.65), transparent 34%), linear-gradient(135deg, #171431, #070711 70%);
    }
    .work-card:nth-child(2) .work-thumb { background: radial-gradient(circle at 60% 20%, rgba(255,85,200,.65), transparent 25%), radial-gradient(circle at 10% 90%, rgba(166,107,255,.6), transparent 34%), linear-gradient(135deg, #21123a, #080812 72%); }
    .work-card:nth-child(3) .work-thumb { background: radial-gradient(circle at 85% 20%, rgba(213,255,120,.44), transparent 26%), radial-gradient(circle at 20% 80%, rgba(69,216,255,.45), transparent 35%), linear-gradient(135deg, #102338, #090b17 70%); }
    .work-thumb::before { content: ""; position: absolute; inset: 12px; border: 1px solid rgba(255,255,255,.17); border-radius: 12px; }
    .work-number { position: absolute; top: 22px; left: 24px; color: rgba(255,255,255,.75); font-size: 10px; letter-spacing: .2em; }
    .work-placeholder { position: relative; z-index: 1; }
    .work-placeholder span { display: block; color: var(--lime); letter-spacing: .2em; text-transform: uppercase; font-size: 9px; margin-bottom: 5px; }
    .work-placeholder strong { font-size: 23px; letter-spacing: -.06em; display: block; }
    .work-meta { padding: 13px 3px 0; }
    .work-meta strong { display: block; font-size: 14px; }
    .work-meta p { margin: 3px 0 0; color: var(--muted); font-size: 11px; }
    .replace-note { margin: 20px 0 0; padding: 12px 14px; border-left: 2px solid var(--lime); background: rgba(213,255,120,.055); color: #c8c5d8; font-size: 11px; }

    .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 18px; }
    .vision, .join-card { padding: 28px; }
    .big-mark { font-size: 44px; line-height: 1; color: var(--violet); text-shadow: 0 0 30px rgba(166,107,255,.3); }
    .vision h3, .join-card h3 { font-size: 22px; margin: 12px 0 8px; letter-spacing: -.05em; }
    .vision p, .join-card p { color: var(--muted); font-size: 13px; margin: 0; }
    .checklist { display: grid; gap: 11px; padding: 0; margin: 17px 0 0; list-style: none; }
    .checklist li { display: flex; gap: 10px; align-items: start; color: #d9d5e9; font-size: 12px; }
    .checklist li::before { content: "↗"; color: var(--lime); font-weight: 900; }
    .contact { padding-bottom: 76px; }
    .contact-panel {
      padding: clamp(26px, 5vw, 48px); border-radius: 30px; position: relative; overflow: hidden;
      background: linear-gradient(115deg, rgba(166,107,255,.22), rgba(255,85,200,.12) 45%, rgba(69,216,255,.12)), #101021;
      border: 1px solid rgba(218,199,255,.28); box-shadow: var(--shadow);
    }
    .contact-panel::after { content: "LET'S MAKE IT MATTER"; position: absolute; right: -22px; bottom: -24px; font-size: clamp(34px, 7vw, 88px); font-weight: 900; letter-spacing: -.08em; color: rgba(255,255,255,.035); white-space: nowrap; pointer-events: none; }
    .contact-panel h2 { max-width: 650px; font-size: clamp(34px, 5vw, 58px); }
    .contact-panel p { color: #c5bfd8; max-width: 560px; font-size: 14px; }
    .contact-links { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 23px; position: relative; z-index: 1; }
    footer { border-top: 1px solid rgba(255,255,255,.08); padding: 25px 0 35px; color: #89869f; font-size: 10px; }
    .footer-row { display: flex; justify-content: space-between; gap: 20px; align-items: center; }
    .footer-row strong { color: #dcd7ed; font-size: 12px; }
    .tiny-links { display: flex; gap: 15px; }
    .tiny-links a:hover { color: white; }
    .edit-hint { color: #9d99b3; font-size: 10px; margin-top: 18px; }

    @media (max-width: 820px) {
      .links { gap: 16px; }
      .hero { min-height: 620px; }
      .hero::before { inset: 35px -18vw 25px 5%; opacity: .55; mask-image: linear-gradient(90deg, #000, #000); }
      .hero::after { inset: 35px -18vw 25px 5%; background: linear-gradient(90deg, rgba(8,8,18,.92), rgba(8,8,18,.58)), linear-gradient(0deg, var(--bg), transparent 24%, transparent 80%, var(--bg)); }
      .hero-content { max-width: 580px; }
      .grid-about { grid-template-columns: 1fr; }
      .work-grid { grid-template-columns: 1fr 1fr; }
      .work-card:last-child { grid-column: span 2; }
      .work-card:last-child .work-thumb { min-height: 160px; }
    }
    @media (max-width: 620px) {
      .shell { width: min(100% - 28px, var(--max)); }
      .nav { min-height: 68px; }
      .menu-toggle { display: inline-flex; }
      .nav-cta { display: none; }
      .links { display: none; position: absolute; top: 68px; left: 14px; right: 14px; padding: 16px; border: 1px solid var(--line); border-radius: 18px; background: rgba(13,12,29,.97); flex-direction: column; align-items: stretch; gap: 0; box-shadow: var(--shadow); }
      .links.open { display: flex; }
      .links a { padding: 12px 8px; }
      .hero { min-height: 610px; padding: 55px 0 60px; }
      .hero::before { inset: 20px -42vw 22px -4%; background-position: 58% center; opacity: .44; }
      .hero::after { inset: 20px -42vw 22px -4%; background: linear-gradient(90deg, rgba(8,8,18,.96), rgba(8,8,18,.55)), linear-gradient(0deg, var(--bg), transparent 35%, var(--bg)); }
      .hero-stamp { width: 82px; height: 82px; right: 2%; bottom: 20px; font-size: 7px; }
      .hero-stamp strong { font-size: 17px; }
      .scroll-cue { margin-top: 34px; }
      section { padding: 28px 0 36px; }
      .section-head { display: block; }
      .section-note { margin-top: 12px; }
      .about-card, .skills-card, .work-wrap, .vision, .join-card { padding: 22px; }
      .detail-row { grid-template-columns: 1fr 1fr; }
      .work-grid { grid-template-columns: 1fr; }
      .work-card:last-child { grid-column: auto; }
      .work-thumb, .work-card:last-child .work-thumb { min-height: 175px; }
      .two-col { grid-template-columns: 1fr; }
      .footer-row { align-items: flex-start; flex-direction: column; }
    }
    @media (prefers-reduced-motion: reduce) {
      html { scroll-behavior: auto; }
      *, *::before, *::after { transition-duration: .01ms !important; animation-duration: .01ms !important; }
    }
  </style>
</style>
</head>
<body>
  <div class="noise" aria-hidden="true"></div>
  <header class="topbar">
    <div class="shell nav">
      <a class="brand" href="#home" aria-label="Portfolio home">
        <span class="brand-mark">▶</span>
        <span>MEDIA / MIND<small>PARUL UNIVERSITY • APPLICANT PORTFOLIO</small></span>
      </a>
      <nav class="links" id="siteLinks" aria-label="Main navigation">
        <a href="#about">About</a><a href="#skills">Interests</a><a href="#work">Work</a><a href="#vision">Vision</a><a href="#contact">Contact</a>
      </nav>
      <a class="nav-cta" href="#contact">LET'S CONNECT <span>↗</span></a>
      <button class="menu-toggle" id="menuToggle" aria-expanded="false" aria-controls="siteLinks">MENU</button>
    </div>
  </header>

  <main>
    <div class="shell">
      <section class="hero" id="home" aria-labelledby="heroTitle">
        <div class="hero-content">
          <div class="eyebrow">Parul University • Media Crew Application</div>
          <h1 id="heroTitle">Ideas into<br><span class="gradient-text">impact.</span></h1>
          <p class="hero-sub">CAPTURE THE MOMENT. SHAPE THE STORY.</p>
          <p class="hero-copy">I’m <strong>Dev Karan Singh Chouhan</strong> — a curious creator interested in visual storytelling, campus culture and the energy behind every great university event. I’m ready to learn, contribute and create with the Parul University Media Crew.</p>
          <div class="hero-actions">
            <a class="button primary" href="#work">EXPLORE MY WORK <span>↗</span></a>
            <a class="button ghost" href="#about">GET TO KNOW ME</a>
          </div>
          <div class="scroll-cue"><span></span> SCROLL TO EXPLORE</div>
        </div>
        <div class="hero-stamp" aria-label="Create, capture, inspire"><div><strong>01—26</strong>CREATE<br>CAPTURE<br>INSPIRE</div></div>
      </section>

      <section id="about">
        <div class="section-head">
          <div><div class="kicker">01 / The person behind the frame</div><h2>A little about me.</h2></div>
          <p class="section-note">A quick introduction. Replace this draft with your own story, interests and the reason you want to join.</p>
        </div>
        <div class="grid-about">
          <article class="glass about-card">
            <div class="about-top">
              <div class="avatar" aria-hidden="true">YN</div>
              <div><h3>Dev Karan Singh Chohan</h3><p> B.Tech AIDS QC • 1<sup>st</sup> year / 1<sup>st</sup>Sem<br>Parul University, Vadodara</p></div>
            </div>
            <p style="margin-top:19px">I enjoy noticing the details that make a moment memorable — the people, atmosphere, emotion and story. I want to develop my creative skills, work with a team and help present the best of campus life through thoughtful media.</p>
            <div class="detail-row">
              <div class="detail"><small>Based at</small><strong>Parul University</strong></div>
              <div class="detail"><small>Interested in</small><strong>Content Creation</strong></div>
              <div class="detail"><small>Availability</small><strong>Whenever Required</strong></div>
            </div>
          </article>
          <article class="glass skills-card" id="skills">
            <div class="kicker">02 / Creative interests</div><h3>Where I want to contribute.</h3>
            <p>Keep only the areas that genuinely interest you or match your current abilities.</p>
            <div class="skill-list">
              <span class="skill">Photography</span><span class="skill">Videography</span><span class="skill">Video Editing</span><span class="skill">Social Media</span><span class="skill">Event Coverage</span><span class="skill">Content Writing</span><span class="skill">On-camera Hosting</span>
            </div>
            <p class="edit-hint">Tip: add tools you actually use, such as Canva, Photoshop, Premiere Pro, CapCut or DaVinci Resolve.</p>
          </article>
        </div>
      </section>

      <section id="work">
        <div class="section-head">
          <div><div class="kicker">03 / Selected work</div><h2>Show, don’t just tell.</h2></div>
          <p class="section-note">Use this space for real photos, short films, edits, posters, reels or class projects.</p>
        </div>
        <div class="glass work-wrap">
          <div class="work-grid">
            <article class="work-card">
              <a class="work-thumb" href="https://www.instagram.com/reel/Df9FRlgROJ_/?jplx=MXYwNnZldmhoZ2YxbQ%3D%3D&wa_status_inline=true" target="_blank" rel="noopener">
                <span class="work-number">PROJECT / 01</span><div class="work-placeholder"><span> REEL </span><strong>Struggle Of Man</strong></div>
              </a>
              <div class="work-meta"><strong>Shows little bit about struggle in life of an man</strong><p>Actor • VN Code • 2026</p></div>
            </article>
            <article class="work-card">
              <a class="work-thumb" href="https://www.instagram.com/reel/Deg9uz6uVlU/?cnvx=YjUyb3Z5ZXpjc3Q0" target="_blank" rel="noopener">
                <span class="work-number">PROJECT / 02</span><div class="work-placeholder"><span> REEL </span><strong>College Life</strong></div>
              </a>
              <div class="work-meta"><strong>Kicked Out of Class</strong><p>Actor • VN Code • 2026</p></div>
            </article>
            <article class="work-card">
              <a class="work-thumb" href="https://www.instagram.com/reel/Ddjm-jgBPau/?bqrl=MTk0bng0ZzY2ZGNrcA==" target="_blank" rel="noopener">
                <span class="work-number">PROJECT / 03</span><div class="work-placeholder"><span>REEL</span><strong>Sleeping in Class</strong></div>
              </a>
              <div class="work-meta"><strong>After sleeping in class whole day the energy you get</strong><p>Actor • VN Code • 2026</p></div>
            </article>
          </div>
          <p class="replace-note">IMPORTANT: Replace each project placeholder with your own work and a working link. Delete any card you cannot fill. Do not present sample graphics as work you created.</p>
        </div>
      </section>

      <section id="vision">
        <div class="section-head"><div><div class="kicker">04 / Intent & contribution</div><h2>Why Media Crew?</h2></div></div>
        <div class="two-col">
          <article class="glass vision">
            <div class="big-mark">✳</div><h3>My creative vision</h3>
            <p>I want to help tell authentic stories about student life — the excitement of events, the effort behind them, the talent across campus and the community that brings Parul University together.</p>
          </article>
          <article class="glass join-card">
            <div class="kicker">What I hope to bring</div><h3>Curiosity. Reliability. Team spirit.</h3>
            <ul class="checklist">
              <li>A willingness to learn, take feedback and improve.</li>
              <li>Respect for deadlines, people and team responsibilities.</li>
              <li>Creative ideas and a positive attitude during events.</li>
              <li>Careful, responsible use of photos, videos and social media.</li>
            </ul>
          </article>
        </div>
      </section>

      <section class="contact" id="contact">
        <div class="contact-panel">
          <div class="kicker">05 / Start a conversation</div>
          <h2>Let’s create something worth remembering.</h2>
          <p>Thank you for considering my application. I’d be excited to learn from the team, support campus coverage and contribute wherever my skills are most useful.</p>
          <div class="contact-links">
            <a class="button primary" href="mailto:Devkaranchouhan424@gmail.com">EMAIL ME ↗</a>
            <a class="button ghost" href="https://www.instagram.com/devv_is_enough?gwpx=amV1c2JvcDRsMGVr" target="_blank" rel="noopener">VIEW SOCIAL / MORE WORK ↗</a>
          </div>
          <p class="edit-hint">Email:Devkaranchouhan424@gmail.com &nbsp; • &nbsp; Phone:+91 94133 66256 &nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; • &nbsp; Instagram: Devv_is_enough</p>
        </div>
      </section>
    </div>
  </main>

  <footer>
    <div class="shell footer-row">
      <div><strong>[Your Name] / Media Crew Applicant</strong><br>PARUL UNIVERSITY • VADODARA</div>
      <div class="tiny-links"><a href="#home">BACK TO TOP ↑</a><span>© <span id="year">2026</span></span></div>
    </div>
  </footer>
  <script>
    const menuToggle = document.getElementById('menuToggle');
    const siteLinks = document.getElementById('siteLinks');
    menuToggle.addEventListener('click', () => {
      const isOpen = siteLinks.classList.toggle('open');
      menuToggle.setAttribute('aria-expanded', String(isOpen));
    });
    siteLinks.querySelectorAll('a').forEach(link => link.addEventListener('click', () => {
      siteLinks.classList.remove('open');
      menuToggle.setAttribute('aria-expanded', 'false');
    }));
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>

