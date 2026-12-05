<template>
  <aside class="profile-showcase" aria-label="Profil och snabbnavigering">
    <div class="profile-glow" aria-hidden="true"></div>
    <div class="profile-card surface-card">
      <div class="profile-card-header">
        <span class="profile-card-label">DEVELOPER PROFILE</span>
        <span class="profile-card-index">01 <span>/ 04</span></span>
      </div>

      <div class="portrait-frame">
        <img
          class="portrait-image"
          src="@/assets/profile.png"
          alt="Porträtt av Admir Muhić"
        />
        <div class="portrait-shade" aria-hidden="true"></div>
        <div class="portrait-caption">
          <span class="portrait-name">Admir Muhić</span>
          <span class="portrait-role">Systemutvecklare · .NET / Vue</span>
        </div>
        <span class="portrait-corner portrait-corner-top" aria-hidden="true"></span>
        <span class="portrait-corner portrait-corner-bottom" aria-hidden="true"></span>
      </div>

      <div class="profile-stack">
        <span>FOCUS</span>
        <div>
          <span class="tech-badge tech-badge--accent">.NET</span>
          <span class="tech-badge tech-badge--accent">Vue.js</span>
          <span class="tech-badge tech-badge--accent">SQL</span>
        </div>
      </div>

      <div class="profile-links">
        <router-link to="/projects" class="profile-link">
          <span class="profile-link-icon"><i class="bi bi-grid-1x2" aria-hidden="true"></i></span>
          <span>Projekt</span>
          <i class="bi bi-arrow-up-right profile-link-arrow" aria-hidden="true"></i>
        </router-link>
        <router-link to="/resume" class="profile-link">
          <span class="profile-link-icon"><i class="bi bi-file-earmark-person" aria-hidden="true"></i></span>
          <span>Curriculum vitae</span>
          <i class="bi bi-arrow-up-right profile-link-arrow" aria-hidden="true"></i>
        </router-link>
      </div>
    </div>
  </aside>
</template>

<style scoped lang="scss">
.profile-showcase {
  position: relative;
  width: min(100%, 440px);
  justify-self: end;
  isolation: isolate;
}

.profile-glow {
  position: absolute;
  z-index: -1;
  inset: 12% -8% 8% 8%;
  border-radius: var(--radius-glow);
  background: linear-gradient(
    140deg,
    rgba(var(--color-accent-rgb), 0.3),
    rgba(var(--color-indigo-rgb), 0.08)
  );
  filter: blur(44px);
}

.profile-card {
  --surface-card-background: linear-gradient(
    150deg,
    rgba(var(--color-surface-rgb), 0.92),
    rgba(var(--color-deep-rgb), 0.9)
  );
  --surface-card-border: rgba(var(--color-muted-rgb), 0.16);
  --surface-card-radius: var(--radius-feature);
  --surface-card-shadow: var(--shadow-card-profile);
  position: relative;
  padding: clamp(1rem, 3vw, 1.4rem);
  overflow: hidden;
  backdrop-filter: blur(18px);
}

.profile-card-header,
.profile-stack,
.profile-links {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.profile-card-header {
  padding: 0.25rem 0.15rem 1rem;
  color: var(--color-text-muted);
  font-family: "JetBrains Mono", monospace;
  font-size: 0.68rem;
  letter-spacing: 0.09em;
}

.profile-card-index {
  color: var(--color-text-secondary);
}

.profile-card-index span {
  color: var(--color-text-subtle);
}

.portrait-frame {
  position: relative;
  display: flex;
  min-height: 0;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  border: 1px solid rgba(var(--color-muted-rgb), 0.14);
  border-radius: var(--radius-card);
  background:
    radial-gradient(circle at 50% 20%, rgba(var(--color-accent-rgb), 0.16), transparent 52%),
    var(--color-deep);
}

.portrait-image {
  display: block;
  width: auto;
  height: auto;
  max-width: 100%;
  max-height: 487px;
  object-fit: contain;
}

.portrait-shade {
  position: absolute;
  inset: 68% 0 0;
  background: linear-gradient(180deg, transparent, rgba(var(--color-shadow-rgb), 0.88));
  pointer-events: none;
}

.portrait-caption {
  position: absolute;
  right: 1.25rem;
  bottom: 1.15rem;
  left: 1.25rem;
  display: grid;
  gap: 0.25rem;
}

.portrait-name {
  color: var(--color-text-primary);
  font-size: 1.35rem;
  font-weight: 650;
  letter-spacing: -0.04em;
}

.portrait-role {
  color: var(--color-text-secondary);
  font-family: "JetBrains Mono", monospace;
  font-size: 0.72rem;
}

.portrait-corner {
  position: absolute;
  width: 1.1rem;
  height: 1.1rem;
  border-color: var(--color-accent);
  border-style: solid;
  opacity: 0.8;
}

.portrait-corner-top {
  top: 0.8rem;
  left: 0.8rem;
  border-width: 1px 0 0 1px;
}

.portrait-corner-bottom {
  right: 0.8rem;
  bottom: 0.8rem;
  border-width: 0 1px 1px 0;
}

.profile-stack {
  gap: 0.75rem;
  padding: 1.1rem 0.15rem;
  border-bottom: 1px solid rgba(var(--color-muted-rgb), 0.12);
}

.profile-stack > span {
  color: var(--color-text-subtle);
  font-family: "JetBrains Mono", monospace;
  font-size: 0.65rem;
  letter-spacing: 0.12em;
}

.profile-stack > div {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: 0.45rem;
}

.profile-links {
  gap: 0.65rem;
  padding-top: 1rem;
}

.profile-link {
  display: flex;
  min-width: 0;
  align-items: center;
  gap: 0.55rem;
  color: var(--color-text-secondary);
  font-size: 0.78rem;
  font-weight: 550;
  text-decoration: none;
  transition: color 180ms ease;
}

.profile-link:hover,
.profile-link:focus-visible {
  color: var(--color-accent-soft);
}

.profile-link-icon {
  display: grid;
  width: 2rem;
  height: 2rem;
  flex: 0 0 auto;
  place-items: center;
  border: 1px solid rgba(var(--color-muted-rgb), 0.14);
  border-radius: var(--radius-sm);
  background: rgba(var(--color-deep-rgb), 0.55);
  color: var(--color-accent);
}

.profile-link-arrow {
  margin-left: auto;
  color: var(--color-text-subtle);
  font-size: 0.7rem;
}

@media (max-width: 900px) {
  .profile-showcase {
    justify-self: center;
  }
}

@media (max-width: 480px) {
  .profile-links {
    align-items: stretch;
    flex-direction: column;
  }

  .profile-link {
    min-height: 2.5rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  .profile-link {
    transition: none;
  }
}
</style>
