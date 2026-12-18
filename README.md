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

    /* Header / Hero Section */
    header {
      background: linear-gradient(135deg, var(--navy) 0%, var(--navy-light) 100%);
      color: #fff;
      padding: 3.5rem 1.25rem 3rem;
      text-align: center;
      border-bottom: 4px solid var(--accent);
    }

    .container {
      max-width: 960px;
      margin: 0 auto;
      padding: 0 1.25rem;
    }

    header h1 {
      font-size: 2.2rem;
      letter-spacing: 0.5px;
      margin-bottom: 0.4rem;
    }

    header .subtitle {
      font-size: 1.05rem;
      color: #dbeafe;
      font-weight: 500;
      margin-bottom: 0.75rem;
    }

    header .tagline {
      font-size: 0.92rem;
      color: #cbd5e1;
      max-width: 650px;
      margin: 0 auto 1.5rem;
    }

    .badges {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 0.5rem;
      margin-bottom: 1.5rem;
    }

    .badge {
      background: rgba(255, 255, 255, 0.12);
      border: 1px solid rgba(255, 255, 255, 0.25);
      padding: 0.3rem 0.85rem;
      border-radius: 20px;
      font-size: 0.82rem;
      color: #f8fafc;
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

    /* Sections */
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

    /* Highlights Row */
    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
      gap: 1rem;
      margin-top: 1.25rem;
    }

    .stat-box {
      background: var(--bg);
      padding: 1rem;
      border-radius: 8px;
      text-align: center;
      border-top: 3px solid var(--navy);
    }

    .stat-box strong {
      display: block;
      font-size: 1.25rem;
      color: var(--navy);
    }

    .stat-box span {
      font-size: 0.82rem;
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

    /* Grid for Skills & Education */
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

    /* Contact */
    .contact-info {
      display: flex;
      flex-wrap: wrap;
      gap: 1.25rem;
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
    }
  </style>
</head>
<body>

  <header>
    <div class="container">
      <h1>Sandeep Kumar</h1>
      <div class="subtitle">Civil Site Engineer | Junior Engineer</div>
      <p class="tagline">
        Metro Rail Stations • High-Rise Buildings • Infrastructure Execution & Billing
      </p>
      <div class="badges">
        <span class="badge">Maha Metro Phase 2</span>
        <span class="badge">BBS & Estimation</span>
        <span class="badge">AutoCAD (A+)</span>
        <span class="badge">MS Project (A)</span>
      </div>
      <div class="cta-group">
        <a href="#experience" class="btn btn-primary">View Experience</a>
        <a href="#contact" class="btn btn-outline">Contact Me</a>
      </div>
    </div>
  </header>

  <main class="container">

    <!-- About Section -->
    <section id="about">
      <h2>About Me</h2>
      <p>
        Dedicated and detail-oriented <strong>Civil Site Engineer</strong> with hands-on experience in metro rail station execution, residential construction, site supervision, Bar Bending Schedules (BBS), documentation, and contractor billing. Currently contributing to the <strong>Nagpur Metro Rail Project – Phase 2</strong> with a strong focus on quality execution, accurate quantity control, and structured engineering reporting.
      </p>
      <a href="https://themetrorailguy.com/metro-rail-projects-in-india/" target="_blank" rel="noopener" style="text-decoration: none; color: inherit; display: block;">
  <div class="stat-box">
    <strong>Metro Rail</strong>
    <span>Current Domain</span>
  </div>
</a>

        <div class="stat-box">
          <strong>Nagpur</strong>
          <span>Project Location</span>
        </div>
        <div class="stat-box">
          <strong>BBS & DPR</strong>
          <span>Core Specialization</span>
        </div>
        <div class="stat-box">
          <strong>B.Tech (2027)</strong>
          <span>Civil Engineering</span>
        </div>
      </div>
    </section>

    <!-- Experience Section -->
    <section id="experience">
      <h2>Work Experience</h2>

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
    </section>

    <!-- Skills & Certifications -->
    <section id="skills">
      <h2>Core Skills & Certifications</h2>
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
    </section>

    <!-- Education -->
    <section id="education">
      <h2>Education</h2>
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
    </section>

    <!-- Contact -->
    <section id="contact">
      <h2>Contact</h2>
      <div class="contact-info">
        <div><strong>Location:</strong> Nagpur, Maharashtra, India</div>
        <div><strong>GitHub:</strong> <a href="https://github.com/Sandeepcivil" target="_blank" rel="noopener">github.com/Sandeepcivil</a></div>
      </div>
    </section>

  </main>

  <footer>
    <p>© 2026 Sandeep Kumar • Civil Engineering Portfolio • Hosted on GitHub Pages (No Trackers)</p>
  </footer>

</body>
</html>
