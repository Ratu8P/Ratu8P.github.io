---
layout: home
title: about
permalink: /
description: Haobo (Louie) Zhang, software engineer working on SSD validation automation, RAG tooling, backend systems and computer vision.
---

{::nomarkdown}
<header class="hero reveal">
  <img class="hero-photo" src="{{ '/assets/img/user_pic.jpeg' | relative_url }}" alt="Haobo (Louie) Zhang">
  <div>
    <h1 class="hero-name">Haobo (Louie) Zhang</h1>
    <p class="hero-role">Senior Software Engineer · AI/ML</p>
    <p class="hero-lead">I build reliable software and AI-assisted tooling: test automation and RAG workflows for PCIe SSD validation, distributed backends, and computer vision.</p>
    <p class="hero-meta"><span>San Jose, CA</span><span>M.S. CS, Northeastern (3.9/4.0)</span><span>OPT (F-1) or TN, no sponsorship required</span></p>
    <div class="hero-actions">
      <a class="btn-home primary" href="{{ '/assets/pdf/Resume_Haobo_Zhang.pdf' | relative_url }}" target="_blank" rel="noopener"><i class="fa-solid fa-file-pdf"></i> Resume</a>
      <a class="btn-home" href="https://github.com/Ratu8P" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> GitHub</a>
      <a class="btn-home" href="https://www.linkedin.com/in/haobo-zhang/" target="_blank" rel="noopener"><i class="fa-brands fa-linkedin"></i> LinkedIn</a>
      <button class="btn-home" type="button" id="copy-email" data-email="hbxzhang@gmail.com"><i class="fa-solid fa-envelope"></i> <span>Copy email</span></button>
    </div>
  </div>
</header>

<nav class="home-nav" id="home-nav" aria-label="Page sections">
  <a href="#highlights">Highlights</a>
  <a href="#experience">Experience</a>
  <a href="#projects">Projects</a>
  <a href="#skills">Skills</a>
  <a href="#education">Education</a>
</nav>

<section id="highlights" class="reveal">
  <h2 class="home-h">Highlights</h2>
  <div class="stats">
    <div class="stat"><b>2.5s → 112ms</b><span>Order query latency after MySQL slow-log analysis and index tuning</span></div>
    <div class="stat"><b>1M → 5M records</b><span>Ski lift data system scaled on AWS with JVM tuning and Redis caching</span></div>
    <div class="stat"><b>+8%</b><span>Camera and LiDAR fusion over the vision-only perception baseline</span></div>
  </div>
</section>

<section id="experience" class="reveal">
  <h2 class="home-h">Experience</h2>
  <div class="timeline">
    <details class="job" open>
      <summary><span class="job-date">Oct 2025 - Present</span><div class="job-title">Senior Software Engineer <small>(from Apr 2026, previously Software Engineer Intern)</small></div><div class="job-org">SK Hynix Memory Solutions America · San Jose, CA</div></summary>
      <ul>
        <li>Supported enterprise <b>PCIe SSD</b> validation and debug, partnering with Application Engineering and system engineers to reproduce failures and isolate root causes</li>
        <li>Developed and maintained Python-based test automation: orchestration, log collection, and result reporting for system-level testing</li>
        <li>Built AI-assisted engineering utilities using <b>RAG</b> and related workflows to speed up troubleshooting, knowledge retrieval, and validation triage</li>
        <li>Applied ML techniques for log mining and anomaly detection to surface failure signatures and reduce manual log review</li>
      </ul>
    </details>
    <details class="job" open>
      <summary><span class="job-date">Apr - Aug 2024, Jun - Oct 2025</span><div class="job-title">Software Development Engineer Intern</div><div class="job-org">Healthy Claws · New York, NY</div></summary>
      <ul>
        <li>Developed an enterprise order management platform with <b>Spring Cloud</b>, including service discovery, inter-service communication, and Spring Data JPA persistence</li>
        <li>Cut order query latency from 2.5s to 112ms by analyzing <b>MySQL</b> slow logs with pt-query-digest and tuning composite and covering indexes</li>
        <li>Implemented RBAC with <b>Spring Security</b> and <b>JWT</b>; built logging with Logback and ELK, plus CI/CD with Docker, Jenkins, and AWS</li>
      </ul>
    </details>
    <details class="job">
      <summary><span class="job-date">Jan - Aug 2024</span><div class="job-title">Research Engineer Intern</div><div class="job-org">Changjia Fengxing Intelligent Technology Co., Ltd</div></summary>
      <ul>
        <li>Developed a <b>vehicle-infrastructure cooperative</b> 3D object detection model for communication latency and sensor asynchrony, about 2.5% better than the FFNet baseline (NeurIPS 2023) at 500ms latency on AIR-V2X-C</li>
        <li>Built a multi-modal collaborative perception system fusing camera and LiDAR, 8% better than the vision-only system</li>
      </ul>
    </details>
    <details class="job">
      <summary><span class="job-date">Nov 2020 - Jul 2022</span><div class="job-title">Management Information System Analyst</div><div class="job-org">Edith-Min International Inc. · Oakville, ON</div></summary>
      <ul>
        <li>Defined logical and physical service architecture for a large information system, with SLOs, capacity plan, and rollout timeline</li>
        <li>Established <b>SAP EDI</b> integrations with Amazon, Best Buy and Wayfair, with idempotent processing, retries and monitoring</li>
        <li>Built demand clustering and forecasting pipelines on 200k+ orders (K-Means, ARIMA) to guide warehouse placement and inventory</li>
      </ul>
    </details>
  </div>
</section>

<section id="projects" class="reveal">
  <h2 class="home-h">Projects</h2>
  <div class="filters" id="filters" role="group" aria-label="Filter projects">
    <button class="chip on" type="button" data-filter="all">All</button>
    <button class="chip" type="button" data-filter="ai">AI / CV</button>
    <button class="chip" type="button" data-filter="backend">Backend / Systems</button>
    <button class="chip" type="button" data-filter="tools">Tools</button>
  </div>
  <div class="cards" id="cards">
    <article class="card-p" data-tags="tools c# rhino">
      <h3>BIM Intelligent Toolbox</h3><div class="when">Jun 2025 - Dec 2025 · two-person project</div>
      <p>Rhino 8 plugin in C# that automates fabrication documentation: attribute filling, material lists, and drawing extraction. I ported attribute autofill from Python to C#, built material list generation with edge length and angle calculation, and the sidebar panel with progress tracking.</p>
      <div class="tags"><span class="chip">C#</span><span class="chip">Rhino 8</span></div>
    </article>
    <article class="card-p" data-tags="ai python opencv yolov8 firebase">
      <h3>YVR-Voyage-Watch</h3><div class="when">Hackathon · Apr 2024</div>
      <p>Real-time airport monitoring: people counting, fall and lost-item detection, and broken tile detection, with alerts pushed to Firebase. Fine-tuned YOLOv8 on a custom broken-tile dataset (100 epochs, GPU) to 0.84 mAP50-95 on validation.</p>
      <div class="tags"><span class="chip">YOLOv8</span><span class="chip">OpenCV</span><span class="chip">Python</span><span class="chip">Firebase</span></div>
    </article>
    <article class="card-p" data-tags="ai python mediapipe cnn">
      <h3>ASL Recognition</h3><div class="when">2024</div>
      <p>American Sign Language recognition using MediaPipe hand keypoints and a lightweight CNN, classifying 3D keypoints instead of raw images to reduce input size.</p>
      <div class="tags"><span class="chip">MediaPipe</span><span class="chip">CNN</span><span class="chip">Python</span></div>
      <div class="links"><a href="https://github.com/Ratu8P/ASL_Recognition" target="_blank" rel="noopener">Code on GitHub →</a></div>
    </article>
    <article class="card-p" data-tags="backend java aws redis jmeter">
      <h3>Scalable Distributed Ski Data System</h3><div class="when">May 2024 - Aug 2024</div>
      <p>Distributed Java system on AWS EC2 scaling from 1M to 5M lift records through JVM tuning, a stateless HTTP API, load balancing with auto scaling, and Redis caching (LRU plus expiry) that cut query latency from 200ms to 50ms. Stress tested with JMeter at 4,000 requests per second.</p>
      <div class="tags"><span class="chip">Java</span><span class="chip">AWS</span><span class="chip">Redis</span><span class="chip">JMeter</span></div>
      <div class="links"><a href="https://github.com/Ratu8P/Ski_Resort_API-3.0" target="_blank" rel="noopener">Code on GitHub →</a></div>
    </article>
  </div>
</section>

<section id="skills" class="reveal">
  <h2 class="home-h">Skills</h2>
  <p class="skills-hint">Highlighted skills are used in a project above. Click one to filter the projects.</p>
  <div class="skill-group"><h3>Languages</h3><div class="chips"><span class="chip">Java</span><span class="chip">Python</span><span class="chip">C/C++</span><span class="chip">C#</span><span class="chip">JavaScript</span><span class="chip">TypeScript</span><span class="chip">SQL</span></div></div>
  <div class="skill-group"><h3>Frameworks</h3><div class="chips"><span class="chip">React</span><span class="chip">React Native</span><span class="chip">Next.js</span><span class="chip">Node.js</span><span class="chip">Spring Boot</span><span class="chip">Spring Cloud</span><span class="chip">Flask</span><span class="chip">Django</span></div></div>
  <div class="skill-group"><h3>AI / ML</h3><div class="chips"><span class="chip">RAG</span><span class="chip">YOLOv8</span><span class="chip">OpenCV</span><span class="chip">MediaPipe</span><span class="chip">CNN</span></div></div>
  <div class="skill-group"><h3>Data and cloud</h3><div class="chips"><span class="chip">MySQL</span><span class="chip">PostgreSQL</span><span class="chip">MongoDB</span><span class="chip">DynamoDB</span><span class="chip">Redis</span><span class="chip">AWS</span><span class="chip">Google Cloud</span><span class="chip">Firebase</span></div></div>
  <div class="skill-group"><h3>Tools</h3><div class="chips"><span class="chip">Docker</span><span class="chip">Kafka</span><span class="chip">RabbitMQ</span><span class="chip">Nginx</span><span class="chip">Jenkins</span><span class="chip">JMeter</span><span class="chip">Git</span><span class="chip">Linux</span></div></div>
</section>

<section id="education" class="reveal">
  <h2 class="home-h">Education</h2>
  <div class="edu">
    <div class="row"><div><b>Northeastern University</b><br><small>M.S. in Computer Science, 3.9/4.0</small></div><small>Seattle, WA · Sept 2022 - May 2025</small></div>
    <div class="row"><div><b>Brock University</b><br><small>Master of Professional Accounting</small></div><small>St. Catharines, ON · Aug 2019 - Oct 2020</small></div>
    <div class="row"><div><b>Roanoke College</b><br><small>Bachelor of Business Administration</small></div><small>Salem, VA · Aug 2015 - May 2019</small></div>
  </div>
</section>

<script>
(function () {
  var root = document.querySelector('.home'); if (!root) return;
  root.classList.add('js-on');
  var reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  // Reveal on scroll
  var io = 'IntersectionObserver' in window ? new IntersectionObserver(function (es) {
    es.forEach(function (e) { if (e.isIntersecting) { e.target.classList.add('in'); io.unobserve(e.target); } });
  }, { threshold: 0.08 }) : null;
  root.querySelectorAll('.reveal').forEach(function (el) { io ? io.observe(el) : el.classList.add('in'); });

  // Scrollspy for the section nav
  var links = [].slice.call(document.querySelectorAll('#home-nav a'));
  var secs = links.map(function (a) { return document.querySelector(a.getAttribute('href')); });
  function spy() {
    var y = window.scrollY + 170, cur = 0;
    secs.forEach(function (s, i) { if (s && s.offsetTop <= y) cur = i; });
    links.forEach(function (a, i) { a.classList.toggle('active', i === cur && window.scrollY > 200); });
  }
  window.addEventListener('scroll', spy, { passive: true }); spy();
  links.forEach(function (a) { a.addEventListener('click', function (ev) {
    var t = document.querySelector(a.getAttribute('href')); if (!t) return; ev.preventDefault();
    t.scrollIntoView({ behavior: reduce ? 'auto' : 'smooth', block: 'start' }); history.replaceState(null, '', a.getAttribute('href'));
  }); });

  // Project filter, driven by the filter buttons and by skill chips
  var cards = [].slice.call(document.querySelectorAll('#cards .card-p'));
  var btns = [].slice.call(document.querySelectorAll('#filters .chip'));
  function norm(s) { return s.toLowerCase().replace(/[^a-z0-9#]/g, ''); }
  function apply(tag) {
    cards.forEach(function (c) { c.classList.toggle('hide', tag !== 'all' && (' ' + c.dataset.tags + ' ').indexOf(' ' + tag + ' ') < 0); });
    btns.forEach(function (b) { b.classList.toggle('on', b.dataset.filter === tag); });
    document.querySelectorAll('#skills .chip.clickable').forEach(function (c) { c.classList.toggle('on', norm(c.textContent) === tag); });
  }
  btns.forEach(function (b) { b.addEventListener('click', function () { apply(b.dataset.filter); }); });
  var known = {};
  cards.forEach(function (c) { c.dataset.tags.split(' ').forEach(function (t) { known[t] = 1; }); });
  document.querySelectorAll('#skills .chip').forEach(function (c) {
    var k = norm(c.textContent); if (!known[k]) return;
    c.classList.add('clickable'); c.setAttribute('role', 'button'); c.tabIndex = 0;
    function go() { apply(k); document.getElementById('projects').scrollIntoView({ behavior: reduce ? 'auto' : 'smooth' }); }
    c.addEventListener('click', go); c.addEventListener('keydown', function (e) { if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); go(); } });
  });

  // Copy email
  var cb = document.getElementById('copy-email');
  if (cb) cb.addEventListener('click', function () {
    var label = cb.querySelector('span'), done = function () { label.textContent = 'Copied'; setTimeout(function () { label.textContent = 'Copy email'; }, 1800); };
    if (navigator.clipboard) navigator.clipboard.writeText(cb.dataset.email).then(done, function () { location.href = 'mailto:' + cb.dataset.email; });
    else location.href = 'mailto:' + cb.dataset.email;
  });
})();
</script>
{:/nomarkdown}
