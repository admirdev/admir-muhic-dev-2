<template>
  <main class="portfolio-page">
    <section class="page-section" aria-labelledby="about-title">
      <div class="page-container">
        <header class="page-header">
          <p class="section-eyebrow">PROFIL · BAKGRUND</p>
          <h1 id="about-title" class="page-title">Om mig</h1>
          <p class="section-description page-intro">
            Systemutvecklare med drygt tio års erfarenhet av webbutveckling för
            både offentlig sektor och näringsliv.
          </p>
        </header>

        <div class="about-grid bento-grid">
          <article class="surface-card surface-card--interactive surface-card--column surface-card--padded">
            <header class="surface-card-heading">
              <span class="surface-card-icon">
                <i class="bi bi-person" aria-hidden="true"></i>
              </span>
              <div>
                <p class="section-eyebrow">01 / BAKGRUND</p>
                <h2 class="surface-card-title">Vem jag är</h2>
              </div>
            </header>

            <div class="about-card-copy">
              <p>
                Hej, jag heter Admir och arbetar som systemutvecklare med fokus
                på webbapplikationer. Jag trivs bäst när jag får vara med i hela
                kedjan – från databas och backend-logik till ett tydligt
                användargränssnitt.
              </p>
            </div>

            <div class="about-actions">
              <router-link to="/projects" class="ui-button ui-button--primary">
                Se mina projekt
              </router-link>
              <router-link to="/contact" class="ui-button ui-button--secondary">
                Kontakta mig
              </router-link>
            </div>
          </article>

          <article class="surface-card surface-card--interactive surface-card--column surface-card--padded">
            <header class="surface-card-heading">
              <span class="surface-card-icon">
                <i class="bi bi-briefcase" aria-hidden="true"></i>
              </span>
              <div>
                <p class="section-eyebrow">02 / ARBETSSÄTT</p>
                <h2 class="surface-card-title">I arbetet</h2>
              </div>
            </header>

            <div class="about-card-copy">
              <p>
                Jag föredrar enkel, lättläst kod som är smidig att
                vidareutveckla och förvalta över tid. På itm8 arbetar jag främst
                med utveckling och förvaltning av webb och intranät i .NET/C# och
                Vue.js.
              </p>
            </div>
          </article>

          <article class="surface-card surface-card--interactive surface-card--column surface-card--padded">
            <header class="surface-card-heading">
              <span class="surface-card-icon">
                <i class="bi bi-code-slash" aria-hidden="true"></i>
              </span>
              <div>
                <p class="section-eyebrow">03 / TEKNIK &amp; FOKUS</p>
                <h2 class="surface-card-title">Primär stack</h2>
              </div>
            </header>

            <p class="about-card-copy">
              Tekniker jag främst arbetar med i min vardag.
            </p>
            <div class="tech-badges" aria-label="Primär teknikstack">
              <span class="tech-badge">.NET</span>
              <span class="tech-badge">Vue.js</span>
              <span class="tech-badge">Optimizely CMS</span>
              <span class="tech-badge">SQL</span>
            </div>
          </article>

          <article class="surface-card surface-card--interactive surface-card--column surface-card--padded">
            <header class="surface-card-heading">
              <span class="surface-card-icon">
                <i class="bi bi-mortarboard" aria-hidden="true"></i>
              </span>
              <div>
                <p class="section-eyebrow">04 / SNABBFAKTA</p>
                <h2 class="surface-card-title">Bakgrund &amp; fakta</h2>
              </div>
            </header>

            <div class="about-facts">
              <div class="about-fact">
                <i class="bi bi-mortarboard" aria-hidden="true"></i>
                <div>
                  <h3>Utbildning</h3>
                  <p>Kandidatexamen i datavetenskap</p>
                </div>
              </div>
              <div class="about-fact">
                <i class="bi bi-geo-alt" aria-hidden="true"></i>
                <div>
                  <h3>Plats</h3>
                  <p>Sverige</p>
                </div>
              </div>
              <div class="about-fact">
                <i class="bi bi-briefcase" aria-hidden="true"></i>
                <div>
                  <h3>Nuvarande roll</h3>
                  <p>Systemutvecklare på itm8</p>
                </div>
              </div>
            </div>
          </article>
        </div>
      </div>
    </section>
  </main>
</template>

<script setup>
defineOptions({
  name: "AboutMe",
});
</script>

<style lang="scss" scoped>
.about-grid {
  margin-top: var(--space-section-heading-top);
}

.about-card-copy {
  color: var(--color-text-muted);
  font-size: 0.9rem;
  line-height: 1.75;
}

.about-card-copy p {
  margin: 0;
}

.about-card-copy p + p {
  margin-top: 0.75rem;
}

.about-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-top: auto;
  padding-top: 1.5rem;
}

.about-facts {
  display: grid;
  gap: 1rem;
}

.about-fact {
  display: flex;
  align-items: flex-start;
  gap: 0.8rem;
}

.about-fact > i {
  margin-top: 0.15rem;
  color: var(--color-accent);
}

.about-fact h3 {
  margin: 0;
  color: var(--color-text-secondary);
  font-size: 0.82rem;
  font-weight: 600;
}

.about-fact p {
  margin: 0.25rem 0 0;
  color: var(--color-text-muted);
  font-size: 0.84rem;
  line-height: 1.6;
}

@media (max-width: 480px) {
  .about-actions {
    align-items: stretch;
    flex-direction: column;
  }
}
</style>
