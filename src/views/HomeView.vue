<script setup lang="ts">
const projects = [
  {
    title: 'Portfolio Website',
    description: 'A clean, fast Vue 3 + Vite site to showcase work, writing, and contact info.',
    tech: ['Vue 3', 'TypeScript', 'Vite'],
    link: 'https://github.com/your-handle/portfolio',
  },
  {
    title: 'API Dashboard',
    description: 'Analytics dashboard with authenticated routes, charts, and API integrations.',
    tech: ['Vue Router', 'Pinia', 'REST APIs'],
    link: 'https://github.com/your-handle/api-dashboard',
  },
  {
    title: 'Automation Toolkit',
    description: 'CLI + scripts to speed up releases, generate changelogs, and deploy to cloud.',
    tech: ['Node.js', 'GitHub Actions', 'Playwright'],
    link: 'https://github.com/your-handle/automation-toolkit',
  },
]

const skills = [
  'Vue 3',
  'TypeScript',
  'Vite',
  'Pinia',
  'Vue Router',
  'Node.js',
  'REST/GraphQL',
  'CSS / SCSS',
  'Responsive design',
  'Testing (Vitest/Playwright)',
  'GitHub Actions',
  'CI/CD',
]
</script>

<template>
  <main class="home">
    <section id="home" class="hero">
      <p class="eyebrow">Developer / Problem Solver / Builder</p>
      <h1>Hi, I am Your Name. I build thoughtful, performant web experiences.</h1>
      <p class="lede">
        I focus on clear UX, reliable delivery, and modern tooling. Below is a snapshot of what I am
        working on and how I can help.
      </p>
      <div class="hero-actions">
        <a class="btn primary" href="#projects">View projects</a>
        <a class="btn ghost" href="#contact">Contact me</a>
      </div>
      <div class="stats">
        <div class="stat">
          <span class="stat-number">5+</span>
          <span class="stat-label">Years building web apps</span>
        </div>
        <div class="stat">
          <span class="stat-number">20+</span>
          <span class="stat-label">Projects shipped</span>
        </div>
        <div class="stat">
          <span class="stat-number">100%</span>
          <span class="stat-label">Remote-ready</span>
        </div>
      </div>
    </section>

    <section id="projects" class="section">
      <div class="section-head">
        <p class="eyebrow">Recent work</p>
        <h2>Projects that show how I work</h2>
        <p class="muted">
          Highlights of the builds I enjoy: performance, developer experience, and user-first design.
        </p>
      </div>
      <div class="project-grid">
        <article v-for="project in projects" :key="project.title" class="card">
          <div class="card-top">
            <h3>{{ project.title }}</h3>
            <a :href="project.link" target="_blank" rel="noreferrer">View ↗</a>
          </div>
          <p class="muted">{{ project.description }}</p>
          <div class="tags">
            <span v-for="tech in project.tech" :key="tech" class="tag">{{ tech }}</span>
          </div>
        </article>
      </div>
    </section>

    <section id="skills" class="section">
      <div class="section-head">
        <p class="eyebrow">Toolkit</p>
        <h2>Skills I rely on</h2>
        <p class="muted">
          Frontend first, but comfortable across the stack and in CI/CD to ship reliably.
        </p>
      </div>
      <div class="skills-grid">
        <span v-for="skill in skills" :key="skill" class="pill">{{ skill }}</span>
      </div>
    </section>

    <section id="about" class="section about">
      <div class="section-head">
        <p class="eyebrow">About</p>
        <h2>How I work</h2>
      </div>
      <div class="about-content">
        <p>
          I blend design sense with engineering discipline: fast prototypes to validate ideas, then
          clean, maintainable code to scale. I care about accessibility, sensible defaults, and
          pragmatic testing so that each release feels confident.
        </p>
        <p>
          When not coding, you will find me sketching UX flows, automating workflows, or learning new
          tools. I enjoy collaborating with designers, PMs, and fellow engineers to ship features that
          matter.
        </p>
      </div>
    </section>

    <section id="contact" class="section contact">
      <div class="contact-card">
        <div>
          <p class="eyebrow">Contact</p>
          <h2>Let us build something great</h2>
          <p class="muted">
            Reach out for freelance projects, collaborations, or just to talk shop.
          </p>
        </div>
        <div class="contact-actions">
          <a class="btn primary" href="mailto:you@example.com">Email me</a>
          <a class="btn ghost" href="https://github.com/your-handle" target="_blank" rel="noreferrer"
            >GitHub</a
          >
        </div>
      </div>
    </section>
  </main>
</template>

<style scoped>
.home {
  display: flex;
  flex-direction: column;
  gap: 3rem;
}

.section {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.hero {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  padding: 2rem;
  border: 1px solid var(--color-border);
  border-radius: 20px;
  background: linear-gradient(145deg, var(--color-surface), var(--color-surface-soft));
  box-shadow: 0 22px 50px rgba(0, 0, 0, 0.35);
}

.eyebrow {
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-size: 0.8rem;
  color: var(--accent);
  font-weight: 700;
}

h1 {
  font-size: clamp(2rem, 3vw, 2.6rem);
  line-height: 1.2;
  color: var(--color-heading);
  font-weight: 800;
}

h2 {
  font-size: 1.6rem;
  color: var(--color-heading);
  font-weight: 800;
}

h3 {
  font-size: 1.2rem;
  color: var(--color-heading);
  font-weight: 700;
}

.lede {
  font-size: 1.05rem;
  color: var(--color-muted);
  max-width: 720px;
}

.hero-actions {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.65rem 1.2rem;
  border-radius: 999px;
  border: 1px solid transparent;
  text-decoration: none;
  font-weight: 700;
  transition: transform 0.1s ease, box-shadow 0.2s ease, background 0.2s ease;
}

.btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 10px 30px rgba(0, 114, 255, 0.15);
}

.btn.primary {
  background: linear-gradient(135deg, #6ee7ff, #7c6bff);
  color: #0a0f1a;
  border-color: rgba(110, 231, 255, 0.5);
}

.btn.ghost {
  background: transparent;
  color: var(--color-heading);
  border-color: rgba(110, 231, 255, 0.25);
}

.stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 1rem;
  margin-top: 0.5rem;
}

.stat {
  padding: 1rem;
  border-radius: 12px;
  background: var(--color-surface-soft);
  border: 1px solid var(--color-border);
}

.stat-number {
  display: block;
  font-weight: 800;
  font-size: 1.4rem;
  color: var(--accent);
}

.stat-label {
  color: var(--color-muted);
}

.section-head {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  max-width: 720px;
}

.muted {
  color: var(--color-muted);
}

.project-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.2rem;
}

.card {
  padding: 1.25rem;
  border-radius: 14px;
  border: 1px solid var(--color-border);
  background: var(--color-surface);
  box-shadow: 0 18px 40px rgba(0, 0, 0, 0.3);
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
}

.card-top a {
  font-weight: 700;
  text-decoration: none;
  color: var(--accent);
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

.tag {
  padding: 0.35rem 0.6rem;
  border-radius: 999px;
  background: rgba(110, 231, 255, 0.12);
  color: var(--accent);
  font-weight: 700;
  font-size: 0.85rem;
}

.skills-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.pill {
  padding: 0.45rem 0.75rem;
  border-radius: 10px;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  font-weight: 700;
  color: var(--color-heading);
}

.about-content {
  display: grid;
  gap: 0.75rem;
  color: var(--color-text);
  line-height: 1.7;
}

.contact {
  margin-bottom: 2rem;
}

.contact-card {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem;
  border-radius: 16px;
  background: linear-gradient(120deg, #0f172a, #11192b);
  border: 1px solid var(--color-border-strong);
  color: var(--color-heading);
}

.contact-card .muted {
  color: var(--color-muted);
}

.contact-actions {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.contact .btn.ghost {
  background: transparent;
  color: var(--color-heading);
  border-color: rgba(255, 255, 255, 0.4);
}

@media (max-width: 640px) {
  .hero {
    padding: 1.5rem;
  }

  .card-top {
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>
