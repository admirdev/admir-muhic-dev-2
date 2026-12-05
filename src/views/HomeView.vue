<template>
  <main class="home-page portfolio-page">
    <section class="hero-section" aria-labelledby="hero-title">
      <div class="hero-glow hero-glow-primary" aria-hidden="true"></div>
      <div class="hero-glow hero-glow-secondary" aria-hidden="true"></div>

      <div class="hero-layout page-container">
        <div class="hero-copy">
          <div class="hero-status">
            <span class="status-indicator" aria-hidden="true"></span>
            Fullstack .NET &amp; Vue Developer
          </div>

          <p class="hero-eyebrow">Fullstackutvecklare · Sverige</p>
          <h1 id="hero-title">
            Jag bygger
            <span class="hero-title-accent">digitala lösningar</span>
            i .NET och Vue.
          </h1>

          <div class="hero-intro" aria-live="polite">
            <GeneralInfoSkeletonLoader v-if="homeStore.loading" :loading="homeStore.loading" />
            <p v-else-if="homeStore.generalInfo" class="hero-description">
              {{ homeStore.generalInfo.generalInfo }}
            </p>
          </div>

          <div v-if="homeStore.error" class="hero-error" role="alert">
            Kunde inte hämta introduktionen:
            {{ homeStore.error.message || homeStore.error }}
          </div>

          <div class="hero-actions">
            <router-link class="ui-button ui-button--primary" to="/projects">
              Utforska projekt
              <i class="bi bi-arrow-up-right" aria-hidden="true"></i>
            </router-link>
            <router-link class="ui-button ui-button--secondary" to="/resume">
              Se mitt CV
            </router-link>
          </div>

          <div class="hero-socials" aria-label="Sociala profiler">
            <a href="https://github.com/admirdev" target="_blank" rel="noopener noreferrer" aria-label="GitHub">
              <i class="bi bi-github" aria-hidden="true"></i>
              <span>GitHub</span>
            </a>
            <a href="https://linkedin.com/in/admir-muhi%C4%87-a17b11109" target="_blank" rel="noopener noreferrer"
              aria-label="LinkedIn">
              <i class="bi bi-linkedin" aria-hidden="true"></i>
              <span>LinkedIn</span>
            </a>
          </div>

          <div class="hero-footnote">
            <span class="hero-footnote-line" aria-hidden="true"></span>
            <span>C# · .NET · Vue.js · SQL Server · Optimizely CMS</span>
          </div>
        </div>

        <Profile />
      </div>
    </section>
  </main>
</template>

<script setup>
import { onMounted } from "vue";
import Profile from "../components/profile/Profile.vue";
import GeneralInfoSkeletonLoader from "../components/helpers/GeneralInfoSkeletonLoader.vue";
import { useHomeStore } from "../stores/home.js";

defineOptions({
  name: "HomeView",
});

const homeStore = useHomeStore();

onMounted(() => {
  if (!homeStore.generalInfo) {
    homeStore.fetchGeneralInfo();
  }
});
</script>

<style scoped lang="scss">
.home-page {
  overflow: hidden;
  background:
    radial-gradient(ellipse at 18% 0%, rgba(var(--color-accent-rgb), 0.06), transparent 34rem),
    var(--bs-body-bg);
}

.hero-section {
  position: relative;
  display: grid;
  min-height: min(840px, calc(100svh - 76px));
  align-items: center;
  padding-block: clamp(5rem, 10vw, 9rem);
  isolation: isolate;
}

.hero-glow {
  position: absolute;
  z-index: -1;
  width: 26rem;
  aspect-ratio: 1;
  border-radius: 50%;
  filter: blur(100px);
  opacity: 0.15;
  pointer-events: none;
}

.hero-glow-primary {
  top: 8%;
  left: -12rem;
  background: var(--color-glow-blue);
}

.hero-glow-secondary {
  right: -14rem;
  bottom: -7rem;
  background: var(--color-glow-indigo);
  opacity: 0.1;
}

.hero-layout {
  display: grid;
  grid-template-columns: minmax(0, 1.1fr) minmax(300px, 0.78fr);
  align-items: center;
  gap: clamp(3rem, 8vw, 7rem);
}

.hero-copy {
  max-width: 680px;
}

.hero-status {
  display: inline-flex;
  align-items: center;
  gap: 0.65rem;
  padding: 0.55rem 0.9rem;
  border: 1px solid rgba(var(--color-accent-rgb), 0.2);
  border-radius: var(--radius-pill);
  background: rgba(var(--color-surface-rgb), 0.58);
  color: var(--color-text-secondary);
  font-family: "JetBrains Mono", monospace;
  font-size: 0.75rem;
  letter-spacing: 0.01em;
}

.status-indicator {
  width: 0.5rem;
  height: 0.5rem;
  border-radius: 50%;
  background: var(--color-success);
  box-shadow: 0 0 0 0.25rem rgba(var(--color-success-rgb), 0.12), 0 0 1rem rgba(var(--color-success-rgb), 0.55);
  animation: status-pulse 2.4s ease-in-out infinite;
}

@keyframes status-pulse {
  50% {
    box-shadow: 0 0 0 0.4rem rgba(var(--color-success-rgb), 0.04), 0 0 0.65rem rgba(var(--color-success-rgb), 0.35);
  }
}

.hero-eyebrow {
  margin: 2rem 0 0.75rem;
  color: var(--color-text-muted);
  font-size: 0.9rem;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.hero-copy h1 {
  max-width: 13ch;
  margin: 0;
  color: var(--color-text-primary);
  font-size: clamp(3.2rem, 6vw, 5.6rem);
  font-weight: 700;
  letter-spacing: -0.075em;
  line-height: 0.99;
}

.hero-title-accent {
  display: block;
  background: linear-gradient(110deg, var(--color-text-primary) 10%, var(--color-accent-soft) 55%, var(--color-accent) 100%);
  background-clip: text;
  color: transparent;
  -webkit-background-clip: text;
}

.hero-intro {
  min-height: 5rem;
  margin-top: 1.75rem;
}

.hero-description {
  max-width: 65ch;
  margin: 0;
  color: var(--color-text-muted);
  font-size: clamp(1.05rem, 1.6vw, 1.2rem);
  line-height: 1.85;
}

.hero-intro :deep(.border-start) {
  padding-left: 0 !important;
  border: 0 !important;
}

.hero-intro :deep(.placeholder) {
  background-color: rgba(var(--color-muted-rgb), 0.18);
}

.hero-error {
  margin-top: 1rem;
  padding: 0.85rem 1rem;
  border: 1px solid rgba(var(--color-danger-rgb), 0.24);
  border-radius: var(--radius-control);
  background: rgba(var(--color-danger-surface-rgb), 0.16);
  color: var(--color-danger);
  font-size: 0.9rem;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.9rem;
  margin-top: 2rem;
}

.hero-socials {
  display: flex;
  flex-wrap: wrap;
  gap: 1.25rem;
  margin-top: 1.6rem;
}

.hero-socials a {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  color: var(--color-text-muted);
  font-size: 0.82rem;
  text-decoration: none;
  transition: color 180ms ease;
}

.hero-socials a:hover,
.hero-socials a:focus-visible {
  color: var(--color-accent-soft);
}

.hero-socials i {
  font-size: 1rem;
}

.hero-footnote {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-top: 2.5rem;
  color: var(--color-text-subtle);
  font-size: 0.82rem;
}

.hero-footnote-line {
  width: 2rem;
  height: 1px;
  background: var(--color-accent);
  opacity: 0.75;
}

@media (max-width: 900px) {
  .hero-section {
    min-height: 0;
    padding-block: 5rem;
  }

  .hero-layout {
    grid-template-columns: minmax(0, 1fr);
    gap: 3.5rem;
  }

  .hero-copy {
    max-width: 720px;
  }
}

@media (max-width: 575.98px) {
  .hero-status {
    font-size: 0.68rem;
  }

  .hero-copy h1 {
    font-size: clamp(3rem, 14vw, 4.3rem);
  }

  .hero-footnote {
    align-items: flex-start;
    font-size: 0.76rem;
  }
}

@media (prefers-reduced-motion: reduce) {

  .hero-socials a {
    transition: none;
  }

  .status-indicator {
    animation: none;
  }
}
</style>