<template>
  <main class="portfolio-page">
    <section class="page-section">
      <div class="page-container">
        <header class="page-header page-header--separated">
          <p class="section-eyebrow">TEKNIK &amp; STRUKTUR</p>
          <h1 class="page-title">Arkitektur<span class="page-title-accent">.</span></h1>
          <p class="section-description page-intro">
            En översikt av hur Vue-frontend, API-anrop och publicering är
            uppbyggda i det här projektet.
          </p>
        </header>

        <section class="architecture-overview" aria-labelledby="system-overview-title">
          <div class="architecture-overview-heading">
            <div>
              <p class="section-eyebrow">SYSTEMKARTA / REQUEST FLOW</p>
              <h2 id="system-overview-title" class="section-title">Systemöversikt</h2>
            </div>
          </div>

          <ol class="architecture-system-flow">
            <li class="architecture-flow-step">
              <div class="architecture-flow-icon">
                <i class="bi bi-window" aria-hidden="true"></i>
                <span>01</span>
              </div>
              <div class="architecture-flow-copy">
                <h3>Besökare</h3>
                <p>Browser</p>
              </div>
              <span class="architecture-flow-arrow" aria-hidden="true">
                <i class="bi bi-arrow-right"></i>
              </span>
            </li>

            <li class="architecture-flow-step">
              <div class="architecture-flow-icon">
                <i class="bi bi-layout-wtf" aria-hidden="true"></i>
                <span>02</span>
              </div>
              <div class="architecture-flow-copy">
                <h3>Vue 3 SPA</h3>
                <p>admirmuhic.se</p>
              </div>
              <span class="architecture-flow-arrow" aria-hidden="true">
                <i class="bi bi-arrow-right"></i>
              </span>
            </li>

            <li class="architecture-flow-step">
              <div class="architecture-flow-icon">
                <i class="bi bi-arrow-left-right" aria-hidden="true"></i>
                <span>03</span>
              </div>
              <div class="architecture-flow-copy">
                <h3>REST API</h3>
                <p>ASP.NET Core / IIS</p>
              </div>
              <span class="architecture-flow-arrow" aria-hidden="true">
                <i class="bi bi-arrow-right"></i>
              </span>
            </li>

            <li class="architecture-flow-step">
              <div class="architecture-flow-icon">
                <i class="bi bi-database" aria-hidden="true"></i>
                <span>04</span>
              </div>
              <div class="architecture-flow-copy">
                <h3>Data &amp; drift</h3>
                <p>SQL-databas &amp; drift</p>
              </div>
              <span class="architecture-flow-arrow" aria-hidden="true">
                <i class="bi bi-check2"></i>
              </span>
            </li>
          </ol>
        </section>

        <section class="architecture-grid" aria-label="Teknik och leverans">
          <article class="architecture-card surface-card surface-card--interactive surface-card--column">
            <header class="surface-card-heading surface-card-heading--roomy">
              <span class="surface-card-icon"><i class="bi bi-hdd-network" aria-hidden="true"></i></span>
              <div>
                <p class="architecture-card-index">01 / API</p>
                <h2 class="surface-card-title surface-card-title--large">Backend &amp; kommunikation</h2>
              </div>
            </header>

            <p class="architecture-card-description">
              Frontend kommunicerar med ett separat ASP.NET Core Web API,
              byggt i C#/.NET, via REST. Anropen går till <code>/home</code>,
              <code>/projects</code> och <code>/contact</code>. API:t driftas
              på MonsterASP.NET / IIS.
            </p>

            <div class="tech-badges tech-badges--pinned" aria-label="Backendrelaterade tekniker">
              <span class="tech-badge">ASP.NET Core</span>
              <span class="tech-badge">C#</span>
              <span class="tech-badge">REST API</span>
              <span class="tech-badge">Axios</span>
            </div>
          </article>

          <article class="architecture-card surface-card surface-card--interactive surface-card--column">
            <header class="surface-card-heading surface-card-heading--roomy">
              <span class="surface-card-icon"><i class="bi bi-window-stack" aria-hidden="true"></i></span>
              <div>
                <p class="architecture-card-index">02 / CLIENT</p>
                <h2 class="surface-card-title surface-card-title--large">Frontend</h2>
              </div>
            </header>

            <p class="architecture-card-description">
              Vue-applikationen startas med Pinia och Vue Router. Routern
              använder hash-historik. Hem- och projektdata hämtas via separata
              stores; formuläret skickas via en service.
            </p>

            <div class="tech-badges tech-badges--pinned" aria-label="Frontendpaket">
              <span class="tech-badge">Vue 3</span>
              <span class="tech-badge">Pinia</span>
              <span class="tech-badge">Vue Router</span>
              <span class="tech-badge">Bootstrap 5</span>
              <span class="tech-badge">Sass</span>
              <span class="tech-badge">Vite</span>
            </div>
          </article>

          <article class="architecture-card surface-card surface-card--interactive surface-card--column">
            <header class="surface-card-heading surface-card-heading--roomy">
              <span class="surface-card-icon"><i class="bi bi-cloud-arrow-up" aria-hidden="true"></i></span>
              <div>
                <p class="architecture-card-index">03 / DELIVERY</p>
                <h2 class="surface-card-title surface-card-title--large">Build &amp; publicering</h2>
              </div>
            </header>

            <p class="architecture-card-description">
              GitHub Actions-workflowen körs vid push till <code>main</code>.
              Den använder Node 20, installerar npm-paketen, bygger appen och
              publicerar <code>dist</code> till GitHub Pages.
            </p>

            <div class="architecture-deployment-list">
              <div class="architecture-deployment-row">
                <span>Runtime i workflow</span>
                <strong>Node 20</strong>
              </div>
              <div class="architecture-deployment-row">
                <span>Byggkommando</span>
                <strong>npm run build</strong>
              </div>
              <div class="architecture-deployment-row">
                <span>Publicering</span>
                <strong>GitHub Pages</strong>
              </div>
            </div>

            <div class="tech-badges tech-badges--pinned" aria-label="Build- och deploymentverktyg">
              <span class="tech-badge">GitHub Actions</span>
              <span class="tech-badge">npm</span>
              <span class="tech-badge">Vite</span>
            </div>
          </article>

          <article class="architecture-card surface-card surface-card--interactive surface-card--column">
            <header class="surface-card-heading surface-card-heading--roomy">
              <span class="surface-card-icon"><i class="bi bi-activity" aria-hidden="true"></i></span>
              <div>
                <p class="architecture-card-index">04 / OBSERVABILITY</p>
                <h2 class="surface-card-title surface-card-title--large">Övervakning &amp; analys</h2>
              </div>
            </header>

            <p class="architecture-card-description">
              Better Stack och Umami Cloud ger driftöversikt respektive
              webbanalys.
            </p>

            <div class="architecture-monitoring-list">
              <div class="architecture-monitoring-item">
                <span class="architecture-monitoring-icon"><i class="bi bi-heart-pulse" aria-hidden="true"></i></span>
                <div>
                  <h3>Better Stack (Better Uptime)</h3>
                  <p>
                    Extern övervakning av frontend och API med larm vid
                    driftstörningar.
                  </p>
                </div>
              </div>
              <div class="architecture-monitoring-item">
                <span class="architecture-monitoring-icon"><i class="bi bi-bar-chart-line" aria-hidden="true"></i></span>
                <div>
                  <h3>Umami Cloud</h3>
                  <p>
                    Integritetsvänlig webbanalys utan spårningskakor, laddad
                    via <code>index.html</code>.
                  </p>
                </div>
              </div>
            </div>

            <div class="tech-badges tech-badges--pinned" aria-label="Analys och kvalitet">
              <span class="tech-badge">Better Stack</span>
              <span class="tech-badge">Umami Cloud</span>
            </div>
          </article>
        </section>
      </div>
    </section>
  </main>
</template>

<script setup>
defineOptions({
  name: "Architecture",
});
</script>

<style lang="scss" scoped>
.architecture-card-index {
  margin: 0 0 0.3rem;
  color: var(--color-accent-soft);
  font-family: "JetBrains Mono", monospace;
  font-size: 0.65rem;
  font-weight: 500;
  letter-spacing: 0.08em;
}

.architecture-card-description {
  color: var(--color-text-muted);
  line-height: 1.8;
}

.architecture-overview {
  margin-bottom: clamp(3.5rem, 7vw, 6rem);
}

.architecture-overview-heading {
  margin-bottom: 1.5rem;
}

.architecture-system-flow {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 1rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.architecture-flow-step {
  position: relative;
  display: flex;
  min-width: 0;
  min-height: 150px;
  flex-direction: column;
  justify-content: space-between;
  gap: 1.4rem;
  padding: 1.25rem;
  border: 1px solid var(--color-border-subtle);
  border-radius: var(--radius-card);
  background: rgba(var(--color-surface-rgb), 0.42);
}

.architecture-flow-icon {
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: var(--color-accent);
}

.architecture-flow-icon i {
  font-size: 1.2rem;
}

.architecture-flow-icon span {
  color: var(--color-text-subtle);
  font-family: "JetBrains Mono", monospace;
  font-size: 0.68rem;
}

.architecture-flow-copy h3 {
  margin: 0 0 0.25rem;
  color: var(--color-text-primary);
  font-size: 1rem;
  font-weight: 600;
}

.architecture-flow-copy p {
  margin: 0;
  color: var(--color-text-muted);
  font-family: "JetBrains Mono", monospace;
  font-size: 0.72rem;
}

.architecture-flow-arrow {
  position: absolute;
  z-index: 1;
  top: 50%;
  right: -1.5rem;
  display: grid;
  width: 2rem;
  height: 2rem;
  transform: translateY(-50%);
  place-items: center;
  border: 1px solid rgba(var(--color-accent-rgb), 0.18);
  border-radius: var(--radius-pill);
  background: var(--color-page);
  color: var(--color-accent-soft);
  font-size: 0.8rem;
}

.architecture-flow-step:last-child .architecture-flow-arrow {
  display: none;
}

.architecture-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1.25rem;
}

.architecture-card {
  --surface-card-hover-shadow: var(--shadow-card-architecture-hover);
  padding: clamp(1.35rem, 2.5vw, 2rem);
}

.architecture-monitoring-icon {
  display: grid;
  width: 2.25rem;
  height: 2.25rem;
  flex: 0 0 auto;
  place-items: center;
  border: 1px solid rgba(var(--color-accent-rgb), 0.17);
  border-radius: var(--radius-sm);
  background: rgba(var(--color-accent-rgb), 0.08);
  color: var(--color-accent);
  font-size: 0.95rem;
}

.architecture-card-description {
  margin: 0 0 1.35rem;
  font-size: 0.9rem;
}

.architecture-card-description code,
.architecture-monitoring-item code {
  color: var(--color-accent-soft);
  font-family: "JetBrains Mono", monospace;
  font-size: 0.86em;
}

.architecture-deployment-list {
  margin: 0 0 1.2rem;
  border-top: 1px solid rgba(var(--color-muted-rgb), 0.13);
}

.architecture-deployment-row {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 1rem;
  padding: 0.7rem 0;
  border-bottom: 1px solid rgba(var(--color-muted-rgb), 0.13);
  font-size: 0.8rem;
}

.architecture-deployment-row span {
  color: var(--color-text-muted);
}

.architecture-deployment-row strong {
  color: var(--color-text-primary);
  font-weight: 600;
  text-align: right;
}

.architecture-monitoring-list {
  display: grid;
  gap: 1rem;
  margin-bottom: 1.25rem;
}

.architecture-monitoring-item {
  display: flex;
  align-items: flex-start;
  gap: 0.8rem;
}

.architecture-monitoring-item h3 {
  margin: 0 0 0.2rem;
  color: var(--color-text-secondary);
  font-size: 0.9rem;
  font-weight: 600;
}

.architecture-monitoring-item p {
  margin: 0;
  color: var(--color-text-muted);
  font-size: 0.8rem;
  line-height: 1.6;
}

@media (max-width: 900px) {
  .architecture-system-flow {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .architecture-flow-arrow {
    display: none;
  }

  .architecture-grid {
    gap: 1rem;
  }
}

@media (max-width: 640px) {
  .architecture-grid,
  .architecture-system-flow {
    grid-template-columns: minmax(0, 1fr);
  }

  .architecture-flow-step {
    display: grid;
    min-height: 0;
    grid-template-columns: 2.75rem minmax(0, 1fr);
    align-items: center;
    gap: 0.85rem;
    padding: 1rem;
  }

  .architecture-flow-icon {
    grid-column: 1;
    grid-row: 1;
  }

  .architecture-flow-icon span {
    display: none;
  }

  .architecture-flow-copy {
    grid-column: 2;
    grid-row: 1;
  }

  .architecture-flow-arrow,
  .architecture-flow-step:last-child .architecture-flow-arrow {
    position: static;
    display: grid;
    width: 1.65rem;
    height: 1.65rem;
    grid-column: 1 / -1;
    justify-self: center;
    transform: rotate(90deg);
  }
}

</style>
