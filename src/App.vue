<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <div class="page">
    <header class="site-header">
      <RouterLink to="/" class="brand">
        <span class="brand-dot"></span>
        <span class="brand-text">Your Name</span>
      </RouterLink>

      <nav class="nav-links">
        <a href="#projects">Projects</a>
        <a href="#skills">Skills</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
        <RouterLink class="about-link" to="/about">More</RouterLink>
      </nav>
    </header>

    <main>
      <RouterView />
    </main>

    <footer class="footer">
      <p>© 2025 Your Name — Built with Vue + Vite.</p>
      <div class="socials">
        <a href="https://github.com/your-handle" target="_blank" rel="noreferrer">GitHub</a>
        <a href="https://www.linkedin.com/in/your-handle" target="_blank" rel="noreferrer">LinkedIn</a>
      </div>
    </footer>
  </div>
</template>

<style scoped>
.page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.site-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 0;
  position: sticky;
  top: 0;
  backdrop-filter: blur(8px);
  z-index: 10;
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  font-weight: 700;
  font-size: 1.1rem;
  color: var(--color-heading);
}

.brand-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: linear-gradient(135deg, #6ee7ff, #7c6bff);
  box-shadow: 0 0 0 6px rgba(108, 92, 231, 0.22);
}

.nav-links {
  display: flex;
  gap: 0.75rem;
  align-items: center;
  font-weight: 600;
}

.nav-links a,
.nav-links .about-link {
  color: var(--color-muted);
  text-decoration: none;
  padding: 0.4rem 0.75rem;
  border-radius: 999px;
  border: 1px solid transparent;
  transition: all 0.2s ease;
}

.nav-links a:hover,
.nav-links .about-link:hover {
  border-color: rgba(110, 231, 255, 0.25);
  background: rgba(110, 231, 255, 0.08);
  color: var(--color-heading);
}

.about-link {
  border: 1px solid rgba(124, 107, 255, 0.6);
  color: var(--color-heading);
}

main {
  flex: 1;
}

.footer {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  padding: 1.5rem 0 2rem;
  gap: 1rem;
  color: var(--color-muted);
  font-size: 0.95rem;
  border-top: 1px solid var(--color-border);
}

.socials {
  display: flex;
  gap: 1rem;
}

.socials a {
  text-decoration: none;
  color: var(--accent);
  font-weight: 600;
}

@media (max-width: 768px) {
  .nav-links {
    flex-wrap: wrap;
    justify-content: flex-end;
  }
}
</style>
