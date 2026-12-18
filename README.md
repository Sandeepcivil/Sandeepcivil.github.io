<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sandeep Kumar | Civil Site Engineer</title>
  <style>
    :root {
      --navy: #0f2942;
      --navy-light: #1a3f63;
      --accent: #e67e22;
      --bg: #f4f6f9;
      --card: #ffffff;
      --text: #1f2937;
      --muted: #6b7280;
      --border: #e5e7eb;
    }

    html {
      scroll-behavior: smooth;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    /* Sticky Top Navigation Bar */
    nav {
      position: sticky;
      top: 0;
      z-index: 1000;
      background: #0a1d30;
      border-bottom: 2px solid var(--accent);
      padding: 0.7rem 1rem;
    }

    .nav-inner {
      max-width: 1040px;
      margin: 0 auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.6rem;
    }

    .nav-brand {
      color: #fff;
      font-weight: 700;
      font-size: 1rem;
      text-decoration: none;
      letter-spacing: 0.3px;
    }

    .nav-links {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
    }

    .nav-links a {
      color: #dbeafe;
      text-decoration: none;
      font-size: 0.84rem;
      font-weight: 500;
      padding: 0.3rem 0.65rem;
      border-radius: 5px;
      transition: background 0.15s ease, color 0.15s ease;
    }

    .nav-links a:hover {
      background: var(--accent);
      color: #fff;
    }

    /* Hero Header */
    header {
      background: linear-gradient(135deg, var(--navy) 0%, var(--navy-light) 100%);
      color: #fff;
      padding: 3rem 1.25rem 2.75rem;
      text-align: center;
      border-bottom: 4px solid var(--accent);
    }

    .container {
      max-width: 1040px;
      margin: 0 auto;
      padding: 0 1.25rem;
    }

    .profile-pic {
      width: 135px;
      height: 135px;
      border-radius: 50%;
      object-fit: cover;
      border: 4px solid #fff;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.28);
      margin-bottom: 1rem;
      background-color: #1a3f63;
    }

    header h1 {
      font-size: 2.2rem;
      letter-spacing: 0.4px;
      margin-bottom: 0.35rem;
    }

    header .subtitle {
      font-size: 1.05rem;
      color: #dbeafe;
      font-weight: 500;
      margin-bottom: 0.55rem;
    }

    header .tagline {
      font-size: 0.92rem;
      color: #cbd5e1;
      max-width: 680px;
      margin: 0 auto 1.3rem;
    }

    .badges {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 0.5rem;
      margin-bottom: 1.4rem;
    }

    .badge {
      background: rgba(255, 255, 255, 0.12);
      border: 1px solid rgba(255, 255, 255, 0.25);
      padding: 0.3rem 0.85rem;
      border-radius: 20px;
      font-size: 0.82rem;
      color: #f8fafc;
      text-decoration: none;
    }

    .badge:hover {
      background: rgba(230, 126, 34, 0.85);
    }

    .cta-group {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 0.75rem;
    }

    .btn {
      display: inline-block;
      padding: 0.6rem 1.3rem;
      border-radius: 6px;
      text-decoration: none;
      font-weight: 600;
      font-size: 0.9rem;
      transition: transform 0.15s ease, opacity 0.15s ease;
    }

    .btn:hover {
      transform: translateY(-1px);
      opacity: 0.92;
    }

    .btn-primary {
      background: var(--accent);
      color: #fff;
    }

    .btn-outline {
      border: 1.5px solid #fff;
      color: #fff;
    }

    main {
      padding: 2rem 0 3rem;
    }

    section {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 1.75rem;
      margin-bottom: 1.5rem;
      box-shadow: 0 2px 6px rgba(15, 41, 66, 0.04);
      scroll-margin-top: 70px;
    }

    h2 {
      color: var(--navy);
      font-size: 1.35rem;
      margin-bottom: 1rem;
      padding-bottom: 0.45rem;
      border-bottom: 2px solid var(--bg);
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    h2::before {
      content: "";
      display: inline-block;
      width: 5px;
      height: 20px;
      background: var(--accent);
      border-radius: 3px;
    }

    /* Clickable Stats Grid */
    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 1rem;
      margin-top: 1.25rem;
    }

    .stat-link {
      text-decoration: none;
      color: inherit;
      display: block;
    }

    .stat-box {
      background: var(--bg);
      padding: 1rem;
      border-radius: 8px;
      text-align: center;
      border-top: 3px solid var(--navy);
      transition: transform 0.15s ease, box-shadow 0.15s ease, border-color 0.15s ease;
    }

    .stat-link:hover .stat-box {
      transform: translateY(-3px);
      box-shadow: 0 6px 14px rgba(15, 41, 66, 0.12);
      border-top-color: var(--accent);
    }

    .stat-box strong {
      display: block;
      font-size: 1.15rem;
      color: var(--navy);
    }

    .stat-box span {
      font-size: 0.82rem;
      color: var(--muted);
    }

    .stat-pill {
      display: inline-block;
      margin-top: 6px;
      background: var(--accent);
      color: #fff;
      font-size: 0.72rem;
      font-weight: 600;
      padding: 2px 9px;
      border-radius: 12px;
    }

    /* Step-by-Step Workflow Strip */
    .steps-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 1rem;
      margin-top: 0.75rem;
    }

    .step-card {
      background: var(--bg);
      border: 1px solid var(--border);
      border-left: 4px solid var(--accent);
      border-radius: 8px;
      padding: 1rem;
      text-decoration: none;
      color: inherit;
      display: block;
      transition: transform 0.15s ease, background 0.15s ease;
    }

    .step-card:hover {
      transform: translateY(-2px);
      background: #fff;
    }

    .step-num {
      font-size: 0.76rem;
      font-weight: 700;
      color: var(--accent);
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    .step-card h3 {
      color: var(--navy);
      font-size: 1rem;
      margin: 0.2rem 0 0.3rem;
    }

    .step-card p {
      font-size: 0.85rem;
      color: var(--muted);
    }

    /* Project Gallery */
    .project-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.25rem;
    }

    .project-card {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 8px;
      overflow: hidden;
    }

    .project-card img {
      width: 100%;
      height: 195px;
      object-fit: cover;
      display: block;
      background-color: #dbeafe;
    }

    .project-body {
      padding: 1rem;
    }

    .project-body h3 {
      color: var(--navy);
      font-size: 1rem;
      margin-bottom: 0.35rem;
    }

    .project-body p {
      font-size: 0.88rem;
      color: var(--muted);
    }

    /* Experience Timeline */
    .item {
      margin-bottom: 1.4rem;
      padding-left: 1rem;
      border-left: 3px solid var(--navy-light);
    }

    .item:last-child {
      margin-bottom: 0;
    }

    .item-header {
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 0.25rem;
      margin-bottom: 0.25rem;
    }

    .item-title {
      font-weight: 700;
      font-size: 1.05rem;
      color: var(--navy);
    }

    .item-date {
      font-size: 0.85rem;
      color: var(--accent);
      font-weight: 600;
    }

    .item-sub {
      font-size: 0.9rem;
      color: var(--muted);
      margin-bottom: 0.5rem;
      font-weight: 500;
    }

    ul {
      padding-left: 1.2rem;
      font-size: 0.93rem;
    }

    li {
      margin-bottom: 0.35rem;
    }

    .two-col {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.25rem;
    }

    .card-lite {
      background: var(--bg);
      padding: 1.1rem;
      border-radius: 8px;
      border: 1px solid var(--border);
    }

    .card-lite h3 {
      color: var(--navy);
      font-size: 1rem;
      margin-bottom: 0.6rem;
    }

    .skill-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 0.45rem;
    }

    .tag {
      background: #fff;
      border: 1px solid #cbd5e1;
      color: var(--navy);
      padding: 0.28rem 0.65rem;
      border-radius: 5px;
      font-size: 0.82rem;
      font-weight: 500;
    }

    .section-nav-next {
      margin-top: 1.1rem;
      text-align: right;
    }

    .section-nav-next a {
      font-size: 0.85rem;
      font-weight: 600;
      color: var(--accent);
      text-decoration: none;
    }

    .section-nav-next a:hover {
      text-decoration: underline;
    }

    .contact-info {
      display: flex;
      flex-direction: column;
      gap: 0.65rem;
      font-size: 0.95rem;
    }

    .contact-info a {
      color: var(--navy-light);
      text-decoration: none;
      font-weight: 600;
    }

    .contact-info a:hover {
      text-decoration: underline;
    }

    footer {
      text-align: center;
      padding: 1.5rem 1rem 2rem;
      font-size: 0.84rem;
      color: var(--muted);
    }

    @media (max-width: 600px) {
      header h1 { font-size: 1.8rem; }
      section { padding: 1.25rem; }
      .nav-brand { width: 100%; text-align: center; }
      .nav-links { justify-content: center; }
    }
  </style>
</head>
<body id="top">

  <!-- Sticky Navigation Bar -->
  <nav>
    <div class="nav-inner">
      <a href="#top" class="nav-brand">Sandeep Kumar | Civil</a>
      <div class="nav-links">
        <a href="#about">About</a>
        <a href="#workflow">Step Guide</a>
        <a href="#metro-rail">Metro Rail</a>
        <a href="#slab-bbs">Slab & BBS</a>
        <a href="#experience">Experience</a>
        <a href="#skills">Skills</a>
        <a href="#education">Education</a>
        <a href="#contact">Contact</a>
      </div>
    </div>
  </nav>

  <!-- Hero Section -->
  <header>
    <div class="container">
      <img src="profile.jpg" alt="Sandeep Kumar" class="profile-pic" />
      <h1>Sandeep Kumar</h1>
      <div class="subtitle">Civil Site Engineer | Junior Engineer</div>
      <p class="tagline">
        Metro Rail Stations • High-Rise Buildings • Infrastructure Execution & Billing
      </p>
      <div class="badges">
        <a href="#metro-rail" class="badge">Maha Metro Phase 2</a>
        <a href="#slab-bbs" class="badge">BBS & Estimation</a>
        <a href="#skills" class="badge">AutoCAD (A+)</a>
        <a href="#skills" class="badge">MS Project (A)</a>
      </div>
      <div class="cta-group">
        <a href="#workflow" class="btn btn-primary">Explore Step-by-Step</a>
        <a href="#experience" class="btn btn-outline">Experience</a>
        <a href="#contact" class="btn btn-outline">Contact Me</a>
      </div>
    </div>
  </header>

  <main class="container">

    <!-- Step 1: About & Clickable Summary Boxes -->
    <section id="about">
      <h2>1. About Me</h2>
      <p>
        Dedicated and detail-oriented <strong>Civil Site Engineer</strong> with hands-on experience in metro rail station execution, residential construction, site supervision, Bar Bending Schedules (BBS), documentation, and contractor billing. Currently contributing to the <strong>Nagpur Metro Rail Project – Phase 2</strong> with a strong focus on quality execution, accurate quantity control, and structured engineering reporting.
      </p>
      <div class="stats-grid">
        <a href="#metro-rail" class="stat-link">
          <div class="stat-box">
            <strong>Metro Rail</strong>
            <span>Current Domain</span>
            <br /><span class="stat-pill">View Work →</span>
          </div>
        </a>
        <a href="#experience" class="stat-link">
          <div class="stat-box">
            <strong>Nagpur</strong>
            <span>Project Location</span>
            <br /><span class="stat-pill">Experience →</span>
          </div>
        </a>
        <a href="#slab-bbs" class="stat-link">
          <div class="stat-box">
            <strong>BBS & DPR</strong>
            <span>Core Specialization</span>
            <br /><span class="stat-pill">See Details →</span>
          </div>
        </a>
        <a href="#education" class="stat-link">
          <div class="stat-box">
            <strong>B.Tech (2027)</strong>
            <span>Civil Engineering</span>
            <br /><span class="stat-pill">Education →</span>
          </div>
        </a>
      </div>
      <div class="section-nav-next"><a href="#workflow">Next: Step-by-Step Navigation →</a></div>
    </section>

    <!-- Step-by-Step Portfolio Roadmap -->
    <section id="workflow">
      <h2>2. Step-by-Step Portfolio Guide</h2>
      <p style="font-size:0.92rem; color:var(--muted);">Kisi bhi step box par click karke seedhe us section par jayein:</p>
      <div class="steps-grid">
        <a href="#metro-rail" class="step-card">
          <div class="step-num">Step 01</div>
          <h3>Metro Rail Execution</h3>
          <p>Maha Metro Phase 2 station site supervision & photos.</p>
        </a>
        <a href="#slab-bbs" class="step-card">
          <div class="step-num">Step 02</div>
          <h3>Slab Concreting & BBS</h3>
          <p>Full-night concreting, rebar check, and BBS sheets.</p>
        </a>
        <a href="#experience" class="step-card">
          <div class="step-num">Step 03</div>
          <h3>Work Experience</h3>
          <p>BBG Infrastructure Pvt. Ltd. & prior residential project.</p>
        </a>
        <a href="#skills" class="step-card">
          <div class="step-num">Step 04</div>
          <h3>Skills & Contact</h3>
          <p>AutoCAD, MS Project, Education & direct email link.</p>
        </a>
      </div>
    </section>

    <!-- Metro Rail Section -->
    <section id="metro-rail">
      <h2>3. Metro Rail Project – Phase 2 (Nagpur)</h2>
      <p style="margin-bottom:1rem;">
        Hands-on site execution for elevated station works under <strong>Maharashtra Metro Rail Corporation Limited (Maha-Metro)</strong> with BBG Infrastructure Pvt. Ltd.
      </p>
      <div class="project-grid">
        <div class="project-card">
          <img src="metro-site.jpg" alt="Nagpur Metro Rail Project Phase 2" />
          <div class="project-body">
            <h3>Station Structure Execution</h3>
            <p>Daily site supervision, reinforcement placement checking, formwork alignment, and safety coordination.</p>
          </div>
        </div>
        <div class="project-card">
          <img src="metro-site-2.jpg" alt="Maha Metro Site Work" />
          <div class="project-body">
            <h3>DPR / DLR & Quality Coordination</h3>
            <p>Maintaining structured daily progress reports, manpower deployment logs, and pre-pour checklists.</p>
          </div>
        </div>
      </div>
      <div class="section-nav-next"><a href="#slab-bbs">Next: Slab Concreting & BBS →</a></div>
    </section>

    <!-- Slab Concreting & BBS Section -->
    <section id="slab-bbs">
      <h2>4. Slab Concreting & BBS Control</h2>
      <p style="margin-bottom:1rem;">
        Quantity estimation, formula-driven <strong>Bar Bending Schedules (BBS)</strong>, and concreting supervision including full-night pours.
      </p>
      <div class="project-grid">
        <div class="project-card">
          <img src="slab-concreting.jpg" alt="Interchange Slab Concreting" />
          <div class="project-body">
            <h3>Interchange Slab Concreting</h3>
            <p>Full-night concreting supervision, pump line coordination, concrete volume calculation, and finish checks.</p>
          </div>
        </div>
        <div class="project-card">
          <img src="bbs-sheet.jpg" alt="Bar Bending Schedule BBS" />
          <div class="project-body">
            <h3>BBS & Material Reconciliation</h3>
            <p>Automated MS Excel sheets for steel cutting length, weight calculation, and contractor billing verification.</p>
          </div>
        </div>
      </div>
      <div class="section-nav-next"><a href="#experience">Next: Work Experience →</a></div>
    </section>

    <!-- Experience Section -->
    <section id="experience">
      <h2>5. Work Experience</h2>

      <div class="item">
        <div class="item-header">
          <div class="item-title">Site Engineer (Civil) / Junior Engineer</div>
          <div class="item-date">Jan 2026 – Present</div>
        </div>
        <div class="item-sub">BBG Infrastructure Pvt. Ltd. • Nagpur, Maharashtra</div>
        <ul>
          <li>Site execution and supervision of <strong>Nagpur Metro Rail Project – Phase 2 (Maha Metro)</strong> station works.</li>
          <li>Preparation and checking of <strong>Bar Bending Schedules (BBS)</strong>, reinforcement steel checks, and concrete volume calculations.</li>
          <li>Maintaining structured Daily Progress Reports (DPR), Daily Labour Reports (DLR), and site execution records.</li>
          <li>Coordinating contractor billing, pouring schedules (including full-night slab concreting), and site quality compliance.</li>
        </ul>
      </div>

      <div class="item">
        <div class="item-header">
          <div class="item-title">Junior Engineer</div>
          <div class="item-date">Feb 2025 – Jan 2026</div>
        </div>
        <div class="item-sub">Residential Construction Project</div>
        <ul>
          <li>Supervised day-to-day civil site activities including shuttering/formwork, reinforcement placement, and concreting works.</li>
          <li>Ensured adherence to structural drawings, safety standards, and project timelines.</li>
          <li>Assisted senior engineers with material reconciliation and daily manpower deployment.</li>
        </ul>
      </div>
      <div class="section-nav-next"><a href="#skills">Next: Skills & Certifications →</a></div>
    </section>

    <!-- Skills & Certifications -->
    <section id="skills">
      <h2>6. Core Skills & Certifications</h2>
      <div class="two-col">
        <div class="card-lite">
          <h3>Site & Engineering Skills</h3>
          <div class="skill-tags">
            <span class="tag">Station Execution</span>
            <span class="tag">Bar Bending Schedule (BBS)</span>
            <span class="tag">Slab Concreting</span>
            <span class="tag">Formwork & Rebar Check</span>
            <span class="tag">Concrete Volume Estimation</span>
            <span class="tag">DPR / DLR Reporting</span>
            <span class="tag">Contractor Billing</span>
            <span class="tag">Site Documentation</span>
          </div>
        </div>
        <div class="card-lite">
          <h3>Software & Certifications</h3>
          <ul>
            <li><strong>AutoCAD:</strong> Grade A+ (2024)</li>
            <li><strong>MS Project:</strong> Grade A (2025)</li>
            <li><strong>MS Excel:</strong> Formula-driven BBS, DPR & Billing Workbooks</li>
            <li><strong>DOAP:</strong> Grade A (2019)</li>
            <li><strong>English Typewriting:</strong> 35 WPM, 88% Accuracy (2024)</li>
          </ul>
        </div>
      </div>
      <div class="section-nav-next"><a href="#education">Next: Education →</a></div>
    </section>

    <!-- Education -->
    <section id="education">
      <h2>7. Education</h2>
      <div class="two-col">
        <div class="card-lite">
          <h3>B.Tech in Civil Engineering</h3>
          <p>Dr. A.P.J. Abdul Kalam Technical University (AKTU)</p>
          <p style="font-size:0.85rem; color:var(--muted);">Shambhunath Institute of Engineering & Technology • Expected 2027</p>
        </div>
        <div class="card-lite">
          <h3>Diploma in Civil Engineering</h3>
          <p>Board of Technical Education, U.P. (BTEUP)</p>
          <p style="font-size:0.85rem; color:var(--muted);">Completed 2024 • 67.22%</p>
        </div>
      </div>
      <div class="section-nav-next"><a href="#contact">Next: Contact →</a></div>
    </section>

    <!-- Contact -->
    <section id="contact">
      <h2>8. Contact</h2>
      <div class="contact-info">
        <div><strong>Location:</strong> Nagpur, Maharashtra, India</div>
        <div><strong>Email:</strong> <a href="mailto:Sandeepvi2004@gmail.com">Sandeepvi2004@gmail.com</a></div>
        <div><strong>GitHub:</strong> <a href="https://github.com/Sandeepcivil" target="_blank" rel="noopener">github.com/Sandeepcivil</a></div>
      </div>
      <div class="section-nav-next"><a href="#top">↑ Back to Top</a></div>
    </section>

  </main>

  <footer>
    <p>© 2026 Sandeep Kumar • Civil Engineering Portfolio • Hosted on GitHub Pages (No Trackers)</p>
  </footer>

</body>
</html>
