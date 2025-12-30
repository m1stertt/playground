<template>
  <div class="about-page">
    <section class="section">
      <p class="eyebrow">About me</p>
      <h1>Behind the work</h1>
      <p class="lede">
        I enjoy shipping things that people actually use. That means thoughtful UX, maintainable
        code, and solid delivery practices. I am comfortable owning features end to end: refining the
        brief, prototyping, building, testing, and releasing.
      </p>
    </section>

    <section class="section highlights">
      <h2>Values</h2>
      <ul>
        <li><strong>Clarity first.</strong> Fewer surprises for users and collaborators.</li>
        <li><strong>Performance minded.</strong> Ship fast experiences with sensible budgets.</li>
        <li><strong>Reliable delivery.</strong> Testing, automation, and observability baked in.</li>
      </ul>
    </section>

    <section class="section">
      <h2>Recent focus areas</h2>
      <div class="grid">
        <div class="card">
          <h3>Design systems</h3>
          <p>Building reusable components with Vue 3, accessibility baked in, and Storybook-ready.</p>
        </div>
        <div class="card">
          <h3>Data-driven UI</h3>
          <p>Dashboards, filtering, and real-time updates powered by APIs and websockets.</p>
        </div>
        <div class="card">
          <h3>Automation</h3>
          <p>CI/CD pipelines, quality gates, and small tools that keep teams shipping with confidence.</p>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.about-page {
  display: flex;
  flex-direction: column;
  gap: 2rem;
  padding: 1rem 0 2rem;
}

.section {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.eyebrow {
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-size: 0.8rem;
  color: var(--accent);
  font-weight: 700;
}

h1 {
  font-size: 2rem;
  font-weight: 800;
  color: var(--color-heading);
}

h2 {
  font-size: 1.4rem;
  font-weight: 800;
  color: var(--color-heading);
}

h3 {
  font-size: 1.1rem;
  font-weight: 800;
  color: var(--color-heading);
}

.lede {
  font-size: 1.05rem;
  color: var(--color-muted);
  line-height: 1.7;
  max-width: 760px;
}

.highlights ul {
  list-style: none;
  padding: 0;
  margin: 0;
  display: grid;
  gap: 0.5rem;
  color: var(--color-text);
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
}

.card {
  padding: 1rem;
  border-radius: 12px;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.25);
  color: var(--color-text);
  line-height: 1.6;
}
</style>
