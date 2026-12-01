<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Sahil Mohurle — Entry-Level AWS Cloud & DevOps Engineer Portfolio" />
  <title>Sahil Mohurle | AWS Cloud & DevOps Engineer</title>
  <style>
    /* ==========================================================================
       CSS Variables & Theme Configuration
       ========================================================================== */
    :root {
      /* Backgrounds */
      --bg-primary: #0f1115;       /* Deep charcoal slate */
      --bg-secondary: #161920;     /* Elevated card surface */
      --bg-tertiary: #1e222b;      /* Hover & badge surface */

      /* Text Colors */
      --text-primary: #f1f3f5;     /* Crisp off-white */
      --text-secondary: #9ca3af;   /* Muted slate gray */
      --text-muted: #6b7280;       /* Subtle metadata */

      /* Accents */
      --accent-primary: #e5a93b;   /* Muted amber/gold */
      --accent-hover: #f3bc52;     /* Brighter gold on hover */
      --accent-subtle: rgba(229, 169, 59, 0.12);
      --status-green: #10b981;     /* Open to work indicator */

      /* Borders & Shadows */
      --border-color: #262b36;
      --border-hover: #3b4252;
      --shadow-card: 0 4px 20px rgba(0, 0, 0, 0.25);

      /* Typography */
      --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;

      /* Layout */
      --max-width: 960px;
      --radius-sm: 6px;
      --radius-md: 10px;
    }

    /* ==========================================================================
       Base & Reset
       ========================================================================== */
    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background-color: var(--bg-primary);
      color: var(--text-primary);
      font-family: var(--font-sans);
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
      padding: 0 1.25rem;
    }

    a {
      color: inherit;
      text-decoration: none;
      transition: color 0.2s ease, border-color 0.2s ease, background-color 0.2s ease;
    }

    /* ==========================================================================
       Layout Container
       ========================================================================== */
    .container {
      max-width: var(--max-width);
      margin: 0 auto;
    }

    section {
      padding: 3rem 0;
      border-bottom: 1px solid var(--border-color);
    }

    section:last-of-type {
      border-bottom: none;
    }

    .section-header {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      margin-bottom: 1.75rem;
    }

    .section-prefix {
      font-family: var(--font-mono);
      color: var(--accent-primary);
      font-size: 0.95rem;
      font-weight: 600;
    }

    h2 {
      font-size: 1.35rem;
      font-weight: 600;
      letter-spacing: -0.01em;
    }

    /* ==========================================================================
       Hero Header
       ========================================================================== */
    header {
      padding: 4.5rem 0 3.5rem;
      border-bottom: 1px solid var(--border-color);
    }

    .top-meta {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 1rem;
      margin-bottom: 1.25rem;
      font-family: var(--font-mono);
      font-size: 0.85rem;
      color: var(--text-secondary);
    }

    .status-badge {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      background-color: var(--bg-secondary);
      border: 1px solid var(--border-color);
      padding: 0.3rem 0.75rem;
      border-radius: 999px;
      color: var(--text-primary);
      font-size: 0.8rem;
    }

    .status-dot {
      width: 8px;
      height: 8px;
      background-color: var(--status-green);
      border-radius: 50%;
      box-shadow: 0 0 8px var(--status-green);
    }

    h1 {
      font-size: clamp(2.1rem, 5vw, 3rem);
      font-weight: 700;
      letter-spacing: -0.025em;
      line-height: 1.15;
      margin-bottom: 0.5rem;
    }

    .role-title {
      font-family: var(--font-mono);
      font-size: clamp(1rem, 2.5vw, 1.2rem);
      color: var(--accent-primary);
      font-weight: 500;
      margin-bottom: 1.25rem;
    }

    .bio {
      max-width: 680px;
      color: var(--text-secondary);
      font-size: 1.05rem;
      margin-bottom: 2rem;
    }

    .action-links {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      padding: 0.6rem 1.1rem;
      border-radius: var(--radius-sm);
      font-family: var(--font-mono);
      font-size: 0.875rem;
      font-weight: 500;
      cursor: pointer;
      border: 1px solid var(--border-color);
      background-color: var(--bg-secondary);
      color: var(--text-primary);
      transition: all 0.2s ease;
    }

    .btn:hover {
      border-color: var(--accent-primary);
      background-color: var(--bg-tertiary);
    }

    .btn-primary {
      background-color: var(--accent-primary);
      color: #0f1115;
      border-color: var(--accent-primary);
      font-weight: 600;
    }

    .btn-primary:hover {
      background-color: var(--accent-hover);
      border-color: var(--accent-hover);
    }

    .copy-wrapper {
      position: relative;
      display: inline-block;
    }

    .tooltip {
      position: absolute;
      bottom: calc(100% + 8px);
      left: 50%;
      transform: translateX(-50%) translateY(4px);
      background-color: var(--accent-primary);
      color: #0f1115;
      font-family: var(--font-mono);
      font-size: 0.75rem;
      font-weight: 600;
      padding: 0.25rem 0.6rem;
      border-radius: 4px;
      white-space: nowrap;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.2s ease, transform 0.2s ease;
    }

    .tooltip.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    /* ==========================================================================
       Core Technical Skills Grid
       ========================================================================== */
    .skills-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(215px, 1fr));
      gap: 1.25rem;
    }

    .skill-group {
      background-color: var(--bg-secondary);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-md);
      padding: 1.35rem;
    }

    .skill-group h3 {
      font-family: var(--font-mono);
      font-size: 0.9rem;
      color: var(--accent-primary);
      margin-bottom: 1rem;
      text-transform: uppercase;
      letter-spacing: 0.04em;
    }

    .skill-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .tag {
      font-family: var(--font-mono);
      font-size: 0.8rem;
      background-color: var(--bg-tertiary);
      color: var(--text-primary);
      padding: 0.3rem 0.6rem;
      border-radius: 4px;
      border: 1px solid var(--border-color);
    }

    /* ==========================================================================
       Featured Cloud & DevOps Projects
       ========================================================================== */
    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 1.5rem;
    }

    .project-card {
      background-color: var(--bg-secondary);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-md);
      padding: 1.5rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    .project-card:hover {
      transform: translateY(-3px);
      border-color: var(--border-hover);
      box-shadow: var(--shadow-card);
    }

    .project-title {
      font-size: 1.125rem;
      font-weight: 600;
      margin-bottom: 0.65rem;
      color: var(--text-primary);
    }

    .project-desc {
      font-size: 0.925rem;
      color: var(--text-secondary);
      margin-bottom: 1.25rem;
    }

    .project-stack {
      display: flex;
      flex-wrap: wrap;
      gap: 0.45rem;
      margin-bottom: 1.35rem;
    }

    .stack-pill {
      font-family: var(--font-mono);
      font-size: 0.75rem;
      color: var(--accent-primary);
      background-color: var(--accent-subtle);
      padding: 0.2rem 0.55rem;
      border-radius: 4px;
    }

    .project-links {
      display: flex;
      gap: 1.25rem;
      padding-top: 1rem;
      border-top: 1px solid var(--border-color);
      font-family: var(--font-mono);
      font-size: 0.825rem;
    }

    .project-link {
      color: var(--text-secondary);
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
    }

    .project-link:hover {
      color: var(--accent-primary);
    }

    /* ==========================================================================
       Hands-On Labs & Certifications
       ========================================================================== */
    .labs-list {
      display: flex;
      flex-direction: column;
      gap: 1rem;
    }

    .lab-item {
      background-color: var(--bg-secondary);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-md);
      padding: 1.15rem 1.4rem;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 0.75rem;
    }

    .lab-info h3 {
      font-size: 1rem;
      font-weight: 600;
      margin-bottom: 0.25rem;
    }

    .lab-info p {
      font-size: 0.88rem;
      color: var(--text-secondary);
    }

    .lab-badge {
      font-family: var(--font-mono);
      font-size: 0.78rem;
      color: var(--text-secondary);
      background-color: var(--bg-tertiary);
      border: 1px solid var(--border-color);
      padding: 0.3rem 0.7rem;
      border-radius: 4px;
      white-space: nowrap;
    }

    /* ==========================================================================
       Footer
       ========================================================================== */
    footer {
      padding: 2.5rem 0 3.5rem;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      font-family: var(--font-mono);
      font-size: 0.825rem;
      color: var(--text-muted);
    }

    footer a:hover {
      color: var(--accent-primary);
    }

    /* ==========================================================================
       Responsive Tweaks
       ========================================================================== */
    @media (max-width: 600px) {
      header {
        padding: 3rem 0 2.5rem;
      }

      section {
        padding: 2.25rem 0;
      }

      .lab-item {
        flex-direction: column;
        align-items: flex-start;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- ====================================================================
         Hero Header
         ==================================================================== -->
    <header>
      <div class="top-meta">
        <span>📍 Nagpur, India</span>
        <span class="status-badge">
          <span class="status-dot" aria-hidden="true"></span>
          Open to Cloud / DevOps Roles
        </span>
      </div>

      <h1>Sahil Mohurle</h1>
      <p class="role-title">&gt;_ Entry-Level AWS Cloud &amp; DevOps Engineer</p>

      <p class="bio">
        Hands-on cloud enthusiast experienced in designing resilient multi-tier AWS architectures, administering Linux servers, and automating deployment workflows. Focused on high availability, infrastructure security, and reliable web stack operations.
      </p>

      <nav class="action-links" aria-label="Primary profile links">
        <a href="https://github.com/sahilmohurle" target="_blank" rel="noopener noreferrer" class="btn btn-primary">
          GitHub
        </a>
        <a href="https://linkedin.com/in/sahilmohurle" target="_blank" rel="noopener noreferrer" class="btn">
          LinkedIn
        </a>
        <a href="./resume.pdf" target="_blank" rel="noopener noreferrer" class="btn">
          Resume (PDF)
        </a>
        <div class="copy-wrapper">
          <button type="button" id="copy-email-btn" class="btn" data-email="sahil.mohurle@example.com">
            Copy Email
          </button>
          <span id="copy-tooltip" class="tooltip" role="status" aria-live="polite">Copied!</span>
        </div>
      </nav>
    </header>

    <main>
      <!-- ==================================================================
           Core Technical Skills
           ================================================================== -->
      <section id="skills">
        <div class="section-header">
          <span class="section-prefix">01 //</span>
          <h2>Core Technical Skills</h2>
        </div>

        <div class="skills-grid">
          <div class="skill-group">
            <h3>Cloud (AWS)</h3>
            <div class="skill-tags">
              <span class="tag">EC2</span>
              <span class="tag">VPC</span>
              <span class="tag">IAM</span>
              <span class="tag">S3</span>
              <span class="tag">ALB</span>
              <span class="tag">Auto Scaling</span>
              <span class="tag">Route 53</span>
              <span class="tag">AWS CLI</span>
            </div>
          </div>

          <div class="skill-group">
            <h3>OS &amp; Web Servers</h3>
            <div class="skill-tags">
              <span class="tag">Linux (Ubuntu/RHEL)</span>
              <span class="tag">SSH</span>
              <span class="tag">LVM / Storage</span>
              <span class="tag">Nginx</span>
              <span class="tag">Apache</span>
              <span class="tag">PM2</span>
            </div>
          </div>

          <div class="skill-group">
            <h3>DevOps &amp; VCS</h3>
            <div class="skill-tags">
              <span class="tag">Git</span>
              <span class="tag">GitHub</span>
              <span class="tag">CI/CD Pipelines</span>
              <span class="tag">Docker</span>
              <span class="tag">Bash Scripting</span>
            </div>
          </div>

          <div class="skill-group">
            <h3>Databases &amp; Scripting</h3>
            <div class="skill-tags">
              <span class="tag">MariaDB</span>
              <span class="tag">MySQL</span>
              <span class="tag">PostgreSQL</span>
              <span class="tag">Python</span>
            </div>
          </div>
        </div>
      </section>

      <!-- ==================================================================
           Featured Cloud & DevOps Projects
           ================================================================== -->
      <section id="projects">
        <div class="section-header">
          <span class="section-prefix">02 //</span>
          <h2>Featured Cloud &amp; DevOps Projects</h2>
        </div>

        <div class="projects-grid">
          <!-- Project 1 -->
          <article class="project-card">
            <div>
              <h3 class="project-title">High-Availability 3-Tier Web App on AWS</h3>
              <p class="project-desc">
                Architected a fault-tolerant three-tier web deployment inside a custom VPC with public and private subnets. Configured an Application Load Balancer, Auto Scaling Group, isolated MariaDB backend, S3 static asset storage, and custom DNS routing via Route 53.
              </p>
              <div class="project-stack">
                <span class="stack-pill">VPC</span>
                <span class="stack-pill">ALB</span>
                <span class="stack-pill">ASG</span>
                <span class="stack-pill">EC2</span>
                <span class="stack-pill">MariaDB</span>
                <span class="stack-pill">Route 53</span>
              </div>
            </div>
            <div class="project-links">
              <a href="https://github.com/sahilmohurle/aws-3tier-architecture" target="_blank" rel="noopener noreferrer" class="project-link">
                GitHub Repo &rarr;
              </a>
              <a href="#" target="_blank" rel="noopener noreferrer" class="project-link">
                Architecture &rarr;
              </a>
            </div>
          </article>

          <!-- Project 2 -->
          <article class="project-card">
            <div>
              <h3 class="project-title">Automated Linux Server &amp; Web Stack Setup</h3>
              <p class="project-desc">
                Developed modular Bash provisioning scripts to bootstrap Ubuntu servers with automated Nginx reverse proxy configuration, PM2 process management, and UFW firewall rules. Applied SSH key-only authentication and privilege hardening to reduce attack surface.
              </p>
              <div class="project-stack">
                <span class="stack-pill">Bash</span>
                <span class="stack-pill">Ubuntu Linux</span>
                <span class="stack-pill">Nginx</span>
                <span class="stack-pill">PM2</span>
                <span class="stack-pill">SSH Hardening</span>
              </div>
            </div>
            <div class="project-links">
              <a href="https://github.com/sahilmohurle/linux-webstack-bootstrap" target="_blank" rel="noopener noreferrer" class="project-link">
                GitHub Repo &rarr;
              </a>
              <a href="#" target="_blank" rel="noopener noreferrer" class="project-link">
                Documentation &rarr;
              </a>
            </div>
          </article>

          <!-- Project 3 -->
          <article class="project-card">
            <div>
              <h3 class="project-title">Personal Cloud Portfolio Deployment on AWS</h3>
              <p class="project-desc">
                Deployed and hosted a responsive portfolio site using AWS S3 static hosting paired with Route 53 custom domain management and IAM least-privilege bucket policies. Automated deployment updates directly from GitHub repositories using AWS CLI workflows.
              </p>
              <div class="project-stack">
                <span class="stack-pill">AWS S3</span>
                <span class="stack-pill">Route 53</span>
                <span class="stack-pill">IAM</span>
                <span class="stack-pill">AWS CLI</span>
                <span class="stack-pill">Git</span>
              </div>
            </div>
            <div class="project-links">
              <a href="https://github.com/sahilmohurle/cloud-portfolio" target="_blank" rel="noopener noreferrer" class="project-link">
                GitHub Repo &rarr;
              </a>
              <a href="#" target="_blank" rel="noopener noreferrer" class="project-link">
                Live Demo &rarr;
              </a>
            </div>
          </article>
        </div>
      </section>

      <!-- ==================================================================
           Hands-On Labs & Training
           ================================================================== -->
      <section id="labs">
        <div class="section-header">
          <span class="section-prefix">03 //</span>
          <h2>Hands-On Labs &amp; Training</h2>
        </div>

        <div class="labs-list">
          <div class="lab-item">
            <div class="lab-info">
              <h3>AWS Network Isolation &amp; VPC Peering Lab</h3>
              <p>Configured multi-VPC peering connections, custom route tables, stateful Security Groups, and stateless NACLs to enforce strict tier-to-tier traffic boundaries.</p>
            </div>
            <span class="lab-badge">AWS VPC / Security</span>
          </div>

          <div class="lab-item">
            <div class="lab-info">
              <h3>Linux Storage (LVM), Permissions &amp; Service Troubleshooting</h3>
              <p>Managed logical volumes using <code>fdisk</code> and LVM, configured POSIX permissions and symbolic/hard links, and debugged systemd service &amp; SSH connectivity issues.</p>
            </div>
            <span class="lab-badge">Linux SysAdmin</span>
          </div>

          <div class="lab-item">
            <div class="lab-info">
              <h3>Cloud &amp; DevOps Engineering Program (CDEC-AI)</h3>
              <p>Intensive practical training covering AWS cloud infrastructure, Linux administration, containerization with Docker, version control, and CI/CD automation.</p>
            </div>
            <span class="lab-badge">Cloud &amp; DevOps Track</span>
          </div>
        </div>
      </section>
    </main>

    <!-- ====================================================================
         Footer
         ==================================================================== -->
    <footer>
      <div>
        &copy; <span id="current-year"></span> Sahil Mohurle &middot; Hosted on GitHub Pages
      </div>
      <div>
        <a href="https://github.com/sahilmohurle" target="_blank" rel="noopener noreferrer">github.com/sahilmohurle</a>
      </div>
    </footer>
  </div>

  <!-- Minimal Vanilla JS for Copy Email & Dynamic Year -->
  <script>
    (function () {
      // Set current year in footer
      const yearEl = document.getElementById("current-year");
      if (yearEl) {
        yearEl.textContent = new Date().getFullYear();
      }

      // Copy Email button with tooltip feedback
      const copyBtn = document.getElementById("copy-email-btn");
      const tooltip = document.getElementById("copy-tooltip");
      let tooltipTimeout;

      if (copyBtn && tooltip) {
        copyBtn.addEventListener("click", async () => {
          const email = copyBtn.getAttribute("data-email");
          try {
            await navigator.clipboard.writeText(email);
          } catch {
            // Fallback for older browsers or restricted contexts
            const tempInput = document.createElement("input");
            tempInput.value = email;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand("copy");
            document.body.removeChild(tempInput);
          }

          tooltip.classList.add("show");
          clearTimeout(tooltipTimeout);
          tooltipTimeout = setTimeout(() => {
            tooltip.classList.remove("show");
          }, 2000);
        });
      }
    })();
  </script>
</body>
</html>
