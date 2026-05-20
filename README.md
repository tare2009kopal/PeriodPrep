# PeriodPrep
A web initiative bridging the menstrual health absenteeism gap through science-backed education, nutrition guides, and community storytelling; aligned with UN SDGs 3, 4, and 5.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PeriodPrep — Bridging the Absenteeism Gap</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@2.44.0/tabler-icons.min.css" />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --rose: #C2476A;
      --rose-light: #F7E8EE;
      --rose-mid: #E8A0B8;
      --teal: #2A7D6F;
      --teal-light: #E1F2EE;
      --amber: #D4873A;
      --amber-light: #FBF0E3;
      --text: #1a1a1a;
      --muted: #6b6b6b;
      --bg: #ffffff;
      --bg2: #f8f6f4;
      --border: rgba(0,0,0,0.1);
      --ff-display: 'Playfair Display', Georgia, serif;
      --ff-body: 'DM Sans', sans-serif;
    }

    body { font-family: var(--ff-body); background: var(--bg); color: var(--text); line-height: 1.6; }

    .site { max-width: 900px; margin: 0 auto; padding: 0 1.5rem 4rem; }

    /* NAV */
    nav {
      display: flex; align-items: center; justify-content: space-between;
      padding: 1.25rem 0; border-bottom: 0.5px solid var(--border);
    }
    .logo {
      font-family: var(--ff-display); font-size: 20px; font-weight: 600;
      color: var(--rose); display: flex; align-items: center; gap: 8px;
      text-decoration: none;
    }
    .logo-dot { width: 10px; height: 10px; border-radius: 50%; background: var(--rose); display: inline-block; }
    nav ul { list-style: none; display: flex; gap: 1.5rem; }
    nav ul li a {
      font-size: 13.5px; color: var(--muted); text-decoration: none;
      transition: color 0.2s; cursor: pointer;
    }
    nav ul li a:hover { color: var(--rose); }

    /* HERO */
    .hero {
      padding: 4.5rem 0 3rem;
      display: grid; grid-template-columns: 1fr 1fr; gap: 3rem; align-items: center;
    }
    .hero-badge {
      display: inline-flex; align-items: center; gap: 8px;
      font-size: 11.5px; font-weight: 500; letter-spacing: 0.08em; text-transform: uppercase;
      color: var(--rose); background: var(--rose-light);
      padding: 6px 14px; border-radius: 20px; margin-bottom: 1.25rem;
    }
    .hero h1 {
      font-family: var(--ff-display); font-size: 40px; font-weight: 600;
      line-height: 1.2; color: var(--text); margin-bottom: 1.25rem;
    }
    .hero h1 em { font-style: italic; color: var(--rose); }
    .hero-sub { font-size: 15.5px; line-height: 1.75; color: var(--muted); margin-bottom: 2rem; }
    .btn-row { display: flex; gap: 12px; flex-wrap: wrap; }
    .btn-primary {
      background: var(--rose); color: #fff; border: none;
      padding: 11px 24px; border-radius: 8px; font-size: 14px; font-weight: 500;
      cursor: pointer; font-family: var(--ff-body); transition: opacity 0.2s;
    }
    .btn-primary:hover { opacity: 0.88; }
    .btn-secondary {
      background: transparent; color: var(--text);
      border: 0.5px solid #aaa;
      padding: 11px 24px; border-radius: 8px; font-size: 14px;
      cursor: pointer; font-family: var(--ff-body); transition: background 0.2s;
    }
    .btn-secondary:hover { background: var(--bg2); }

    /* HERO VISUAL */
    .hero-visual {
      background: var(--rose-light); border-radius: 20px;
      padding: 2rem; display: flex; flex-direction: column; gap: 12px;
    }
    .sdg-card {
      background: var(--bg); border-radius: 12px;
      padding: 14px 16px; display: flex; align-items: flex-start; gap: 12px;
      border: 0.5px solid var(--border);
    }
    .sdg-icon {
      width: 36px; height: 36px; border-radius: 8px;
      display: flex; align-items: center; justify-content: center;
      font-size: 16px; flex-shrink: 0;
    }
    .sdg-icon.pink { background: var(--rose-light); }
    .sdg-icon.teal { background: var(--teal-light); }
    .sdg-icon.amber { background: var(--amber-light); }
    .sdg-title { font-size: 12px; font-weight: 500; color: var(--text); margin-bottom: 2px; }
    .sdg-sub { font-size: 11.5px; color: var(--muted); line-height: 1.4; }

    /* SECTIONS */
    .section { padding: 3.5rem 0; border-top: 0.5px solid var(--border); }
    .section-label {
      font-size: 11px; font-weight: 500; letter-spacing: 0.1em; text-transform: uppercase;
      color: var(--rose); margin-bottom: 0.75rem;
    }
    .section-title {
      font-family: var(--ff-display); font-size: 28px; font-weight: 600;
      color: var(--text); margin-bottom: 0.75rem; line-height: 1.25;
    }
    .section-intro { font-size: 15px; color: var(--muted); line-height: 1.7; max-width: 600px; }

    /* MISSION */
    .mission-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin-top: 2rem; }
    .mission-card { background: var(--bg2); border-radius: 14px; padding: 1.25rem; border: 0.5px solid var(--border); }
    .mc-label { font-size: 11px; text-transform: uppercase; letter-spacing: 0.08em; font-weight: 500; margin-bottom: 8px; }
    .mc-label.rose { color: var(--rose); }
    .mc-label.teal { color: var(--teal); }
    .mc-label.amber { color: var(--amber); }
    .mission-card h3 { font-size: 15px; font-weight: 500; color: var(--text); margin-bottom: 6px; }
    .mission-card p { font-size: 13px; color: var(--muted); line-height: 1.6; }

    /* FOUNDER */
    .founder-band {
      background: var(--rose-light); border-radius: 16px;
      padding: 2rem; display: flex; gap: 1.5rem; align-items: flex-start; margin-top: 2rem;
    }
    .founder-avatar {
      width: 56px; height: 56px; border-radius: 50%; flex-shrink: 0;
      background: var(--rose-mid); display: flex; align-items: center;
      justify-content: center; font-family: var(--ff-display); font-size: 20px;
      font-weight: 600; color: #fff;
    }
    .founder-text h3 { font-size: 16px; font-weight: 500; color: var(--text); margin-bottom: 4px; }
    .founder-role { font-size: 12px; color: var(--rose); margin-bottom: 10px; font-weight: 500; letter-spacing: 0.04em; display: block; }
    .founder-text p { font-size: 14px; color: var(--muted); line-height: 1.75; }

    /* CYCLE EXPLORER */
    .phase-tabs { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 1.5rem; margin-top: 2rem; }
    .phase-tab {
      padding: 8px 18px; border-radius: 24px; font-size: 13px; font-weight: 500;
      cursor: pointer; border: 1.5px solid var(--border);
      background: var(--bg); color: var(--muted); font-family: var(--ff-body); transition: all 0.2s;
    }
    .phase-tab.active { border-color: var(--rose); color: var(--rose); background: var(--rose-light); }
    .phase-visual {
      display: grid; grid-template-columns: 200px 1fr; gap: 1.5rem; align-items: start;
      background: var(--bg2); border-radius: 16px; padding: 1.5rem; border: 0.5px solid var(--border);
    }
    .phase-days-ring { display: flex; flex-direction: column; align-items: center; text-align: center; }
    .phase-ring-wrap { position: relative; width: 120px; height: 120px; }
    .phase-ring-svg { width: 120px; height: 120px; transform: rotate(-90deg); }
    .phase-ring-label {
      position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); text-align: center;
    }
    .phase-ring-days { font-size: 22px; font-weight: 500; color: var(--text); line-height: 1; }
    .phase-ring-sub { font-size: 11px; color: var(--muted); margin-top: 2px; }
    .phase-name-label { font-size: 12px; font-weight: 500; color: var(--muted); margin-top: 10px; }
    .phase-info h3 { font-family: var(--ff-display); font-size: 20px; font-weight: 600; color: var(--text); margin-bottom: 0.5rem; }
    .phase-range {
      display: inline-block; font-size: 12px; color: var(--muted);
      background: var(--bg); border: 0.5px solid var(--border);
      padding: 3px 10px; border-radius: 12px; margin-bottom: 1rem;
    }
    .phase-desc { font-size: 14px; color: var(--muted); line-height: 1.7; margin-bottom: 1rem; }
    .hormone-pills { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 1rem; }
    .hormone-pill { font-size: 12px; font-weight: 500; padding: 4px 12px; border-radius: 16px; border: 0.5px solid; }
    .tip-box {
      background: var(--bg); border-left: 3px solid var(--rose);
      border-radius: 0 8px 8px 0; padding: 12px 14px;
      font-size: 13px; color: var(--muted); line-height: 1.6;
    }
    .tip-box strong { color: var(--text); font-weight: 500; }

    /* QUIZ */
    .quiz-section-label { margin: 1.5rem 0 0.75rem; font-size: 12px; font-weight: 500; color: var(--rose); letter-spacing: 0.06em; text-transform: uppercase; }
    .quiz-card { background: var(--bg2); border-radius: 16px; padding: 1.5rem; border: 0.5px solid var(--border); }
    .quiz-q { font-size: 15px; font-weight: 500; color: var(--text); margin-bottom: 1rem; }
    .quiz-options { display: flex; flex-direction: column; gap: 8px; }
    .quiz-option {
      background: var(--bg); border: 0.5px solid var(--border);
      border-radius: 10px; padding: 11px 16px;
      font-size: 14px; color: var(--muted); cursor: pointer;
      font-family: var(--ff-body); text-align: left; transition: all 0.2s;
    }
    .quiz-option:hover:not(:disabled) { border-color: var(--rose); color: var(--text); background: var(--rose-light); }
    .quiz-option.correct { background: var(--teal-light); border-color: var(--teal); color: var(--teal); }
    .quiz-option.wrong { background: #fef0f0; border-color: #e05050; color: #c03030; }
    .quiz-feedback { margin-top: 1rem; padding: 12px 14px; border-radius: 10px; font-size: 13.5px; line-height: 1.6; display: none; }
    .quiz-feedback.show { display: block; }
    .quiz-feedback.correct { background: var(--teal-light); color: var(--teal); }
    .quiz-feedback.wrong { background: #fef0f0; color: #c03030; }
    .quiz-next { margin-top: 1rem; display: none; justify-content: space-between; align-items: center; }
    .quiz-next.show { display: flex; }
    .quiz-progress { font-size: 12px; color: var(--muted); }

    /* NUTRITION */
    .nutrition-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; margin-top: 2rem; }
    .nutri-card { background: var(--bg2); border-radius: 14px; padding: 1.25rem 1.5rem; border: 0.5px solid var(--border); }
    .nutri-card h3 { font-size: 14px; font-weight: 500; color: var(--text); margin-bottom: 10px; display: flex; align-items: center; gap: 8px; }
    .nutri-card ul { list-style: none; }
    .nutri-card ul li {
      font-size: 13.5px; color: var(--muted); padding: 5px 0;
      border-bottom: 0.5px solid var(--border); line-height: 1.5;
      display: flex; align-items: flex-start; gap: 8px;
    }
    .nutri-card ul li:last-child { border-bottom: none; }
    .nutri-card ul li::before { content: '→'; color: var(--rose); font-size: 12px; margin-top: 2px; flex-shrink: 0; }
    .vitamin-callout {
      background: var(--amber-light); border-radius: 14px; padding: 1.25rem 1.5rem;
      border: 0.5px solid var(--border); grid-column: span 2;
    }
    .vitamin-callout h3 { font-size: 14px; font-weight: 500; color: var(--amber); margin-bottom: 8px; }
    .vitamin-callout p { font-size: 13.5px; color: var(--muted); line-height: 1.7; }
    .vitamin-callout strong { color: var(--amber); }

    /* COMMUNITY */
    .stories-grid { display: flex; flex-direction: column; gap: 16px; margin-top: 2rem; }
    .story-card { background: var(--bg2); border-radius: 14px; padding: 1.25rem 1.5rem; border: 0.5px solid var(--border); }
    .story-header { display: flex; align-items: center; gap: 12px; margin-bottom: 10px; }
    .story-avatar {
      width: 36px; height: 36px; border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      font-size: 12px; font-weight: 500; flex-shrink: 0;
    }
    .story-meta-name { font-size: 13.5px; font-weight: 500; color: var(--text); }
    .story-meta-tag { font-size: 11.5px; color: var(--muted); }
    .story-body { font-size: 14px; color: var(--muted); line-height: 1.75; }
    .anon-form { background: var(--rose-light); border-radius: 14px; padding: 1.5rem; margin-top: 1rem; border: 0.5px solid var(--border); }
    .anon-form h3 { font-size: 15px; font-weight: 500; color: var(--text); margin-bottom: 8px; }
    .anon-form p { font-size: 13px; color: var(--muted); margin-bottom: 1rem; line-height: 1.6; }
    .anon-form textarea {
      width: 100%; border-radius: 10px; padding: 12px 14px;
      font-size: 13.5px; font-family: var(--ff-body); resize: vertical;
      min-height: 80px; color: var(--text); background: var(--bg);
      border: 0.5px solid var(--border);
    }
    .anon-form-footer { display: flex; justify-content: space-between; align-items: center; margin-top: 10px; }
    .anon-note { font-size: 11.5px; color: var(--muted); }
    .share-confirm {
      display: none; background: var(--teal-light); border-radius: 10px;
      padding: 12px 16px; font-size: 13.5px; color: var(--teal);
      margin-top: 10px; text-align: center;
    }
    .share-confirm.show { display: block; }

    /* FOOTER */
    footer {
      border-top: 0.5px solid var(--border); padding: 2rem 0 1rem;
      display: flex; justify-content: space-between; align-items: center;
      flex-wrap: wrap; gap: 12px; margin-top: 2rem;
    }
    footer .footer-logo { font-family: var(--ff-display); font-size: 16px; color: var(--rose); }
    footer p { font-size: 12px; color: var(--muted); }

    @media (max-width: 640px) {
      .hero { grid-template-columns: 1fr; }
      .mission-grid { grid-template-columns: 1fr; }
      .nutrition-grid { grid-template-columns: 1fr; }
      .vitamin-callout { grid-column: span 1; }
      .phase-visual { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
<div class="site">

  <!-- NAV -->
  <nav>
    <a class="logo" href="#top"><span class="logo-dot"></span>PeriodPrep</a>
    <ul>
      <li><a onclick="scrollToId('mission')">Mission</a></li>
      <li><a onclick="scrollToId('learn')">Learn</a></li>
      <li><a onclick="scrollToId('nutrition')">Nutrition</a></li>
      <li><a onclick="scrollToId('community')">Community</a></li>
    </ul>
  </nav>

  <!-- HERO -->
  <section class="hero" id="top">
    <div class="hero-text">
      <div class="hero-badge">
        <i class="ti ti-leaf" aria-hidden="true"></i>
        UN Youth Initiative
      </div>
      <h1>No student should miss class because of a <em>period.</em></h1>
      <p class="hero-sub">Closing the absenteeism gap by dismantling stigma, delivering evidence-based menstrual health education, and supporting students when they need it most.</p>
      <div class="btn-row">
        <button class="btn-primary" onclick="scrollToId('learn')">Explore the guides</button>
        <button class="btn-secondary" onclick="scrollToId('community')">Join the conversation</button>
      </div>
    </div>
    <div class="hero-visual">
      <div class="sdg-card">
        <div class="sdg-icon pink"><i class="ti ti-gender-female" style="color:#C2476A" aria-hidden="true"></i></div>
        <div>
          <div class="sdg-title">SDG 5 — Gender Equality</div>
          <div class="sdg-sub">Menstrual equity as a foundation for equal access to learning.</div>
        </div>
      </div>
      <div class="sdg-card">
        <div class="sdg-icon teal"><i class="ti ti-book" style="color:#2A7D6F" aria-hidden="true"></i></div>
        <div>
          <div class="sdg-title">SDG 4 — Quality Education</div>
          <div class="sdg-sub">Science-backed education to reduce cycle-related absences.</div>
        </div>
      </div>
      <div class="sdg-card">
        <div class="sdg-icon amber"><i class="ti ti-heart-rate" style="color:#D4873A" aria-hidden="true"></i></div>
        <div>
          <div class="sdg-title">SDG 3 — Good Health &amp; Wellbeing</div>
          <div class="sdg-sub">Targeted nutrition support for iron-deficiency and anemia.</div>
        </div>
      </div>
    </div>
  </section>

  <!-- MISSION -->
  <section class="section" id="mission">
    <div class="section-label">Our foundation</div>
    <h2 class="section-title">Why PeriodPrep exists</h2>
    <p class="section-intro">Founded by Kopal Tare, a UN Youth Delegate working with programs affiliated with ECOSOC, PeriodPrep was born from a global realization: menstrual health is a fundamental, yet addressable, barrier to equal education.</p>
    <div class="mission-grid">
      <div class="mission-card">
        <div class="mc-label rose">Menstrual Equity</div>
        <h3>Break the stigma</h3>
        <p>A destigmatizing community blog and shared student stories to normalize the conversation in every classroom.</p>
      </div>
      <div class="mission-card">
        <div class="mc-label teal">Educational Access</div>
        <h3>Understand your cycle</h3>
        <p>A scientific breakdown of the menstrual cycle to help students proactively plan their academic lives.</p>
      </div>
      <div class="mission-card">
        <div class="mc-label amber">Holistic Wellness</div>
        <h3>Fuel your body</h3>
        <p>Targeted nutritional guides addressing iron-deficiency and anemia — the hidden drivers of fatigue and absences.</p>
      </div>
    </div>
    <div class="founder-band">
      <div class="founder-avatar">K</div>
      <div class="founder-text">
        <h3>Kopal Tare</h3>
        <span class="founder-role">Founder · UN Youth Delegate · ECOSOC-affiliated</span>
        <p>"Every day a student misses school because of a period is a day the education gap widens. PeriodPrep is the resource I wished existed — built on science, community, and the belief that knowledge is the most powerful tool we have."</p>
      </div>
    </div>
  </section>

  <!-- CYCLE EDUCATION HUB -->
  <section class="section" id="learn">
    <div class="section-label">Health Education Hub</div>
    <h2 class="section-title">Understand your 28-day cycle</h2>
    <p class="section-intro">Knowing what's happening biologically empowers you to track symptoms and map your academic schedule proactively. Select a phase to explore.</p>

    <div class="phase-tabs">
      <button class="phase-tab active" onclick="showPhase(0)">Menstrual</button>
      <button class="phase-tab" onclick="showPhase(1)">Follicular</button>
      <button class="phase-tab" onclick="showPhase(2)">Ovulatory</button>
      <button class="phase-tab" onclick="showPhase(3)">Luteal</button>
    </div>

    <div class="phase-visual">
      <div class="phase-days-ring">
        <div class="phase-ring-wrap">
          <svg class="phase-ring-svg" viewBox="0 0 120 120">
            <circle cx="60" cy="60" r="50" fill="none" stroke="#e5e5e5" stroke-width="10"/>
            <circle id="ringArc" cx="60" cy="60" r="50" fill="none" stroke="#C2476A" stroke-width="10"
              stroke-dasharray="314" stroke-dashoffset="251" stroke-linecap="round"/>
          </svg>
          <div class="phase-ring-label">
            <div class="phase-ring-days" id="ringDays">1–5</div>
            <div class="phase-ring-sub">days</div>
          </div>
        </div>
        <div class="phase-name-label" id="ringName">Menstrual</div>
      </div>
      <div class="phase-info">
        <h3 id="phaseTitle">Menstrual Phase</h3>
        <span class="phase-range" id="phaseRange">Days 1–5</span>
        <p class="phase-desc" id="phaseDesc">Estrogen and progesterone drop, triggering the uterine lining to shed. This is often the phase most associated with cramping, fatigue, and school absences. It's a time to prioritize rest, hydration, and iron replenishment.</p>
        <div class="hormone-pills" id="hormonePills">
          <span class="hormone-pill" style="background:#F7E8EE;border-color:#E8A0B8;color:#C2476A">↓ Estrogen</span>
          <span class="hormone-pill" style="background:#F7E8EE;border-color:#E8A0B8;color:#C2476A">↓ Progesterone</span>
        </div>
        <div class="tip-box" id="phaseTip"><strong>Academic tip:</strong> Use this phase for low-stakes review, note-reading, or recorded lectures. Avoid scheduling big exams or presentations if you can.</div>
      </div>
    </div>

    <div class="quiz-section-label">Knowledge check</div>
    <div class="quiz-card">
      <div class="quiz-q" id="quizQ"></div>
      <div class="quiz-options" id="quizOpts"></div>
      <div class="quiz-feedback" id="quizFeedback"></div>
      <div class="quiz-next" id="quizNext">
        <span class="quiz-progress" id="quizProg"></span>
        <button class="btn-primary" onclick="nextQ()" style="padding:8px 20px;font-size:13px;">Next question →</button>
      </div>
    </div>
  </section>

  <!-- NUTRITION -->
  <section class="section" id="nutrition">
    <div class="section-label">Nutritional Guide</div>
    <h2 class="section-title">Iron &amp; energy: fuel to stay in class</h2>
    <p class="section-intro">Heavy menstrual bleeding is a leading cause of iron-deficiency anemia in young students, driving fatigue, poor focus, and increased absences. Here's how to fight back with food.</p>
    <div class="nutrition-grid">
      <div class="nutri-card">
        <h3><i class="ti ti-meat" style="color:#C2476A;font-size:16px" aria-hidden="true"></i> Heme iron — highest absorption</h3>
        <ul>
          <li>Lean beef and lamb (most bioavailable iron source)</li>
          <li>Chicken thighs and turkey (dark meat has more iron)</li>
          <li>Canned tuna and sardines (affordable &amp; iron-rich)</li>
          <li>Oysters and clams (exceptionally high in iron)</li>
        </ul>
      </div>
      <div class="nutri-card">
        <h3><i class="ti ti-plant" style="color:#2A7D6F;font-size:16px" aria-hidden="true"></i> Non-heme iron — plant-based</h3>
        <ul>
          <li>Red lentils and black beans (versatile and cheap)</li>
          <li>Chickpeas — add to salads or roast as a snack</li>
          <li>Spinach and dark leafy greens (cook to increase uptake)</li>
          <li>Pumpkin seeds and fortified cereals</li>
        </ul>
      </div>
      <div class="vitamin-callout">
        <h3><i class="ti ti-bolt" style="color:#D4873A;font-size:15px" aria-hidden="true"></i> The Vitamin C catalyst — up to 300% more absorption</h3>
        <p>Pairing non-heme (plant-based) iron with Vitamin C can increase absorption by <strong>up to 300%</strong>. Try squeezing lemon juice over spinach, adding bell peppers to your lentil soup, or eating strawberries alongside your fortified cereal. Conversely, avoid drinking black tea, coffee, or consuming high-calcium foods at the same time as iron-rich meals — they can significantly block uptake.</p>
      </div>
    </div>
  </section>

  <!-- COMMUNITY -->
  <section class="section" id="community">
    <div class="section-label">Community Space</div>
    <h2 class="section-title">You are not alone</h2>
    <p class="section-intro">A safe space for students to share experiences and ask questions anonymously. Normalizing these conversations is the fastest path to dissolving the stigma keeping students out of school.</p>
    <div class="stories-grid">
      <div class="story-card">
        <div class="story-header">
          <div class="story-avatar" style="background:#F7E8EE;color:#C2476A">A</div>
          <div>
            <div class="story-meta-name">Anonymous, 16</div>
            <div class="story-meta-tag">Grade 11 · submitted anonymously</div>
          </div>
        </div>
        <p class="story-body">"I used to fake being sick on the first day of my period every month. I didn't know it was normal to feel that way, and I definitely didn't know how to explain it to my teacher. Finding out about the luteal phase and tracking my cycle changed everything — I can actually prepare now."</p>
      </div>
      <div class="story-card">
        <div class="story-header">
          <div class="story-avatar" style="background:#E1F2EE;color:#2A7D6F">P</div>
          <div>
            <div class="story-meta-name">Priya S., 17</div>
            <div class="story-meta-tag">Grade 12 · shared publicly</div>
          </div>
        </div>
        <p class="story-body">"The nutrition guide here is the first time anyone actually explained the iron connection. I'd been exhausted for two years and just thought I was lazy. Starting iron-rich meals with lemon juice — such a small change — made a huge difference in how I show up to school."</p>
      </div>
    </div>
    <div class="anon-form">
      <h3>Share your story or ask a question</h3>
      <p>Your submission is anonymous by default. Real stories break stigma — one post at a time.</p>
      <textarea id="storyInput" placeholder="Share what's on your mind…"></textarea>
      <div class="anon-form-footer">
        <span class="anon-note"><i class="ti ti-shield-lock" aria-hidden="true"></i> Anonymous · Never judged</span>
        <button class="btn-primary" onclick="submitStory()" style="padding:9px 20px;font-size:13px;">Share anonymously</button>
      </div>
      <div class="share-confirm" id="shareConfirm">
        <i class="ti ti-circle-check" aria-hidden="true"></i> Thank you for sharing. Your voice helps normalize this conversation for every student who reads it.
      </div>
    </div>
  </section>

  <footer>
    <div class="footer-logo">PeriodPrep</div>
    <p>Founded by Kopal Tare · UN Youth Delegate · ECOSOC-affiliated · SDGs 3, 4, 5</p>
  </footer>
</div>

<script>
  function scrollToId(id) {
    document.getElementById(id).scrollIntoView({ behavior: 'smooth' });
  }

  const phases = [
    {
      name: 'Menstrual', range: 'Days 1–5', days: '1–5', arc: 0.18, color: '#C2476A',
      title: 'Menstrual Phase',
      desc: "Estrogen and progesterone drop, triggering the uterine lining to shed. This is often the phase most associated with cramping, fatigue, and school absences. It's a time to prioritize rest, hydration, and iron replenishment.",
      hormones: [
        { label: '↓ Estrogen', bg: '#F7E8EE', border: '#E8A0B8', color: '#C2476A' },
        { label: '↓ Progesterone', bg: '#F7E8EE', border: '#E8A0B8', color: '#C2476A' }
      ],
      tip: '<strong>Academic tip:</strong> Use this phase for low-stakes review, note-reading, or recorded lectures. Avoid scheduling big exams or presentations if you can.'
    },
    {
      name: 'Follicular', range: 'Days 1–13', days: '1–13', arc: 0.46, color: '#2A7D6F',
      title: 'Follicular Phase',
      desc: "The pituitary gland releases FSH (Follicle Stimulating Hormone), prompting follicles in the ovary to mature. Estrogen begins rising steadily — boosting energy levels and sharpening cognitive focus. This is often when students feel most 'like themselves.'",
      hormones: [
        { label: '↑ FSH', bg: '#E1F2EE', border: '#5DCAA5', color: '#2A7D6F' },
        { label: '↑ Estrogen', bg: '#E1F2EE', border: '#5DCAA5', color: '#2A7D6F' }
      ],
      tip: '<strong>Academic tip:</strong> This is a great window for starting new projects, studying challenging material, and attending lectures. Cognitive clarity tends to be high.'
    },
    {
      name: 'Ovulatory', range: 'Day ~14', days: '~14', arc: 0.5, color: '#D4873A',
      title: 'Ovulatory Phase',
      desc: "A sharp spike in LH (Luteinizing Hormone) triggers the release of a mature egg. Energy and communication skills typically peak during this phase — estrogen is at its highest and many people report feeling most social and confident.",
      hormones: [
        { label: '↑↑ LH spike', bg: '#FBF0E3', border: '#EF9F27', color: '#D4873A' },
        { label: '↑ Estrogen peak', bg: '#FBF0E3', border: '#EF9F27', color: '#D4873A' }
      ],
      tip: '<strong>Academic tip:</strong> Schedule presentations, collaborative group work, or key assessments during or just before ovulation for peak performance.'
    },
    {
      name: 'Luteal', range: 'Days 15–28', days: '15–28', arc: 1.0, color: '#7A5CBA',
      title: 'Luteal Phase',
      desc: "Progesterone peaks to prepare the uterine lining. If fertilization doesn't occur, hormone levels plunge toward the end of this phase — sometimes triggering PMS symptoms like cramps, mood shifts, bloating, and fatigue. This hormonal drop is directly linked to increased school absences.",
      hormones: [
        { label: '↑ Progesterone', bg: '#EEEDFE', border: '#AFA9EC', color: '#534AB7' },
        { label: '↓ Estrogen (end)', bg: '#EEEDFE', border: '#AFA9EC', color: '#534AB7' },
        { label: 'PMS window', bg: '#EEEDFE', border: '#AFA9EC', color: '#534AB7' }
      ],
      tip: '<strong>Academic tip:</strong> Plan lighter commitments toward the end of this phase. Track your PMS window so you can communicate proactively with teachers when needed.'
    }
  ];

  const quizBank = [
    {
      q: 'Which hormone spikes sharply to trigger ovulation around day 14?',
      opts: ['FSH (Follicle Stimulating Hormone)', 'LH (Luteinizing Hormone)', 'Progesterone', 'Cortisol'],
      correct: 1,
      feedback: 'A sharp LH (Luteinizing Hormone) surge is what triggers the release of the mature egg during the ovulatory phase. This is also why many at-home ovulation tests detect LH in urine.'
    },
    {
      q: 'Heavy menstrual bleeding most commonly causes which nutritional deficiency?',
      opts: ['Vitamin D deficiency', 'Calcium deficiency', 'Iron-deficiency anemia', 'B12 deficiency'],
      correct: 2,
      feedback: 'Iron lost through heavy menstrual bleeding is a leading cause of iron-deficiency anemia in young students — contributing to fatigue and school absences.'
    },
    {
      q: 'Which phase is typically associated with the highest energy and cognitive focus?',
      opts: ['Menstrual phase (Days 1–5)', 'Follicular phase (Days 1–13)', 'Luteal phase (Days 15–28)', 'None — energy stays the same'],
      correct: 1,
      feedback: 'The follicular phase features rising estrogen, linked to improved mood, energy, and mental clarity. Many people find this the best window for challenging academic work.'
    },
    {
      q: 'Pairing non-heme (plant-based) iron with Vitamin C can increase iron absorption by how much?',
      opts: ['Up to 50%', 'Up to 100%', 'Up to 200%', 'Up to 300%'],
      correct: 3,
      feedback: 'Studies show Vitamin C can increase non-heme iron absorption by up to 300%. Try squeezing lemon on spinach or eating bell peppers alongside lentils.'
    },
    {
      q: 'During which phase do hormone levels plunge and PMS symptoms most commonly appear?',
      opts: ['Follicular phase', 'Ovulatory phase', 'End of the luteal phase', 'Beginning of the menstrual phase'],
      correct: 2,
      feedback: "Toward the end of the luteal phase, estrogen and progesterone drop sharply when fertilization doesn't occur — this hormonal plunge drives PMS symptoms and increased absenteeism."
    }
  ];

  let currentQ = 0;
  let answered = false;

  function showPhase(i) {
    const p = phases[i];
    document.querySelectorAll('.phase-tab').forEach((t, idx) => t.classList.toggle('active', idx === i));
    document.getElementById('ringDays').textContent = p.days;
    document.getElementById('ringName').textContent = p.name;
    document.getElementById('phaseTitle').textContent = p.title;
    document.getElementById('phaseRange').textContent = p.range;
    document.getElementById('phaseDesc').textContent = p.desc;
    document.getElementById('phaseTip').innerHTML = p.tip;
    const arc = document.getElementById('ringArc');
    const circumference = 2 * Math.PI * 50;
    arc.setAttribute('stroke', p.color);
    arc.setAttribute('stroke-dashoffset', (circumference * (1 - p.arc)).toFixed(1));
    document.getElementById('hormonePills').innerHTML = p.hormones.map(h =>
      `<span class="hormone-pill" style="background:${h.bg};border-color:${h.border};color:${h.color}">${h.label}</span>`
    ).join('');
  }

  function loadQ(qi) {
    answered = false;
    const q = quizBank[qi];
    document.getElementById('quizQ').textContent = q.q;
    document.getElementById('quizFeedback').className = 'quiz-feedback';
    document.getElementById('quizFeedback').textContent = '';
    document.getElementById('quizNext').className = 'quiz-next';
    document.getElementById('quizProg').textContent = `Question ${qi + 1} of ${quizBank.length}`;
    const optsEl = document.getElementById('quizOpts');
    optsEl.innerHTML = '';
    q.opts.forEach((opt, oi) => {
      const btn = document.createElement('button');
      btn.className = 'quiz-option';
      btn.textContent = opt;
      btn.onclick = () => answerQ(oi, qi);
      optsEl.appendChild(btn);
    });
  }

  function answerQ(selected, qi) {
    if (answered) return;
    answered = true;
    const q = quizBank[qi];
    document.querySelectorAll('.quiz-option').forEach((btn, i) => {
      btn.disabled = true;
      if (i === q.correct) btn.classList.add('correct');
      else if (i === selected) btn.classList.add('wrong');
    });
    const fb = document.getElementById('quizFeedback');
    const isRight = selected === q.correct;
    fb.textContent = (isRight ? '✓ Correct! ' : '✗ Incorrect — ') + q.feedback;
    fb.className = 'quiz-feedback show ' + (isRight ? 'correct' : 'wrong');
    document.getElementById('quizNext').className = 'quiz-next show';
  }

  function nextQ() {
    currentQ = (currentQ + 1) % quizBank.length;
    loadQ(currentQ);
  }

  function submitStory() {
    const val = document.getElementById('storyInput').value.trim();
    if (!val) return;
    document.getElementById('storyInput').value = '';
    const confirm = document.getElementById('shareConfirm');
    confirm.className = 'share-confirm show';
    setTimeout(() => { confirm.className = 'share-confirm'; }, 5000);
  }

  loadQ(0);
</script>
</body>
</html>
