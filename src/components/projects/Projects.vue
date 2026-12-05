<template>
  <main class="projects-page portfolio-page">
    <section class="projects-section" aria-labelledby="projects-title">
      <div class="page-container">
        <header class="projects-header">
          <div>
            <p class="section-eyebrow projects-eyebrow">SELECTED WORK <span>/ 01</span></p>
            <h1 id="projects-title" class="page-title">Projekt<span class="page-title-accent">.</span></h1>
            <p class="section-description projects-intro">
              Ett urval av projekt och lösningar byggda med fokus på tydlig
              struktur, användbarhet och hållbar teknik.
            </p>
          </div>
          <div class="projects-header-mark" aria-hidden="true">
            <i class="bi bi-braces"></i>
            <span>BUILD / SHIP / IMPROVE</span>
          </div>
        </header>

        <div class="projects-loading" :aria-busy="projectsStore.loading">
          <ProjectsSkeletonLoader v-if="projectsStore.loading" />

          <div
            v-else-if="projectsStore.error"
            class="projects-error"
            role="alert"
          >
            <i class="bi bi-exclamation-circle" aria-hidden="true"></i>
            <div>
              <strong>Projekten kunde inte laddas.</strong>
              <p>{{ projectsStore.error.message || projectsStore.error }}</p>
            </div>
          </div>

          <div v-else-if="projectsStore.projects.length" class="project-grid">
            <article
              v-for="project in projectsStore.projects"
              :key="project.id"
              class="project-card surface-card surface-card--interactive"
            >
              <div class="project-image">
                <img
                  :src="project.image"
                  :alt="project.title + ' – projektbild'"
                  loading="lazy"
                />
                <span class="project-image-label">
                  <span class="project-image-dot" aria-hidden="true"></span>
                  PROJECT
                </span>
                <span class="project-image-arrow" aria-hidden="true">
                  <i class="bi bi-arrow-up-right"></i>
                </span>
              </div>

              <div class="project-content">
                <div class="project-heading">
                  <h2>{{ project.title }}</h2>
                  <i class="bi bi-arrow-up-right project-heading-arrow" aria-hidden="true"></i>
                </div>
                <p class="project-description">{{ project.description }}</p>

                <div class="project-footer">
                  <div class="project-tags tech-badges" aria-label="Tekniker">
                    <span
                      v-for="tag in project.tags"
                      :key="tag"
                      class="tech-badge tech-badge--compact"
                    >
                      {{ tag }}
                    </span>
                  </div>
                  <a
                    :href="project.link"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="ui-button-link"
                    :aria-label="`Öppna ${project.title}`"
                  >
                    Öppna projekt
                    <i class="bi bi-arrow-up-right" aria-hidden="true"></i>
                  </a>
                </div>
              </div>
            </article>
          </div>

          <div v-else class="projects-empty">
            <i class="bi bi-inboxes" aria-hidden="true"></i>
            <p>Inga projekt att visa just nu.</p>
          </div>
        </div>
      </div>
    </section>
  </main>
</template>

<script setup>
import { onMounted } from "vue";
import { useProjectsStore } from "../../stores/projects";
import ProjectsSkeletonLoader from "../helpers/ProjectsSkeletonLoader.vue";

const projectsStore = useProjectsStore();

onMounted(() => {
  projectsStore.fetchProjects();
});
</script>

<style lang="scss" scoped>
.projects-page {
  --portfolio-glow-size: 32rem;
}

.projects-section {
  padding-block: clamp(5rem, 9vw, 8rem);
}

.projects-header {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 2rem;
  margin-bottom: clamp(2.5rem, 5vw, 4.5rem);
}

.projects-eyebrow {
  margin-bottom: 1rem;
}

.projects-header .page-title {
  margin: 0;
}

.projects-eyebrow span {
  color: var(--color-text-subtle);
}

.projects-intro {
  max-width: 58ch;
  margin: 1.25rem 0 0;
  font-size: 1.05rem;
}

.projects-header-mark {
  display: grid;
  flex: 0 0 auto;
  justify-items: end;
  gap: 0.6rem;
  padding-bottom: 0.35rem;
  color: var(--color-text-subtle);
  font-family: "JetBrains Mono", monospace;
  font-size: 0.65rem;
  letter-spacing: 0.08em;
}

.projects-header-mark i {
  color: rgba(var(--color-accent-rgb), 0.65);
  font-size: 2.2rem;
}

.project-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(100%, 340px), 1fr));
  gap: 1.35rem;
}

.project-card {
  --surface-card-background: linear-gradient(
    145deg,
    rgba(var(--color-surface-rgb), 0.88),
    rgba(var(--color-page-rgb), 0.92)
  );
  --surface-card-hover-background: var(--surface-card-background);
  --surface-card-border: rgba(var(--color-muted-rgb), 0.13);
  --surface-card-hover-border: rgba(var(--color-accent-rgb), 0.4);
  --surface-card-radius: var(--radius-project);
  --surface-card-shadow: var(--shadow-card-project);
  --surface-card-hover-shadow: var(--shadow-card-project-hover);
  --surface-card-hover-transform: translateY(-5px);
  min-width: 0;
  overflow: hidden;
}

.project-image {
  position: relative;
  height: clamp(190px, 24vw, 250px);
  overflow: hidden;
  background:
    radial-gradient(circle at 50% 50%, rgba(var(--color-accent-rgb), 0.14), transparent 55%),
    var(--color-surface-deep);
}

.project-image::after {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    180deg,
    rgba(var(--color-shadow-rgb), 0.12),
    transparent 40%,
    rgba(var(--color-shadow-rgb), 0.34)
  );
  content: "";
  pointer-events: none;
}

.project-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 450ms cubic-bezier(0.2, 0.7, 0.2, 1);
}

.project-card:hover .project-image img {
  transform: scale(1.045);
}

.project-image-label,
.project-image-arrow {
  position: absolute;
  z-index: 1;
  top: 1rem;
  display: inline-flex;
  align-items: center;
  border: 1px solid var(--color-panel-border);
  background: rgba(var(--color-page-rgb), 0.72);
  color: var(--color-text-secondary);
  backdrop-filter: blur(12px);
}

.project-image-label {
  left: 1rem;
  gap: 0.45rem;
  padding: 0.4rem 0.65rem;
  border-radius: var(--radius-pill);
  font-family: "JetBrains Mono", monospace;
  font-size: 0.62rem;
  letter-spacing: 0.08em;
}

.project-image-dot {
  width: 0.4rem;
  height: 0.4rem;
  border-radius: var(--radius-pill);
  background: var(--color-accent);
  box-shadow: var(--shadow-accent-dot);
}

.project-image-arrow {
  right: 1rem;
  width: 2rem;
  height: 2rem;
  justify-content: center;
  border-radius: var(--radius-pill);
  color: var(--color-accent-soft);
}

.project-content {
  padding: clamp(1.15rem, 2.5vw, 1.5rem);
}

.project-heading {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 1rem;
}

.project-heading h2 {
  margin: 0;
  color: var(--color-text-primary);
  font-size: 1.25rem;
  font-weight: 650;
  letter-spacing: -0.035em;
}

.project-heading-arrow {
  color: var(--color-text-subtle);
  transition: color 180ms ease, transform 180ms ease;
}

.project-card:hover .project-heading-arrow {
  transform: translate(2px, -2px);
  color: var(--color-accent);
}

.project-description {
  min-height: 3.5rem;
  margin: 0.8rem 0 1.25rem;
  color: var(--color-text-muted);
  font-size: 0.9rem;
  line-height: 1.7;
}

.project-footer {
  display: grid;
  gap: 1.1rem;
  padding-top: 1rem;
  border-top: 1px solid rgba(var(--color-muted-rgb), 0.12);
}

.project-tags {
  gap: 0.45rem;
}

.projects-error,
.projects-empty {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1.5rem;
  border: 1px solid rgba(var(--color-danger-rgb), 0.22);
  border-radius: var(--radius-card);
  background: rgba(var(--color-danger-surface-rgb), 0.12);
  color: var(--color-danger);
}

.projects-error > i,
.projects-empty > i {
  font-size: 1.35rem;
}

.projects-error strong {
  color: var(--color-danger-light);
}

.projects-error p,
.projects-empty p {
  margin: 0.25rem 0 0;
  color: var(--color-danger-soft);
  font-size: 0.9rem;
}

.projects-empty {
  border-color: var(--color-border-subtle);
  background: rgba(var(--color-surface-rgb), 0.5);
  color: var(--color-accent-soft);
}

.projects-empty p {
  margin: 0;
  color: var(--color-text-muted);
}

@media (max-width: 650px) {
  .projects-header-mark {
    display: none;
  }
}

@media (prefers-reduced-motion: reduce) {
  .project-card,
  .project-image img,
  .project-heading-arrow {
    transition: none;
  }
}
</style>
