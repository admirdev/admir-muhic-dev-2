<template>
  <nav
    id="mainNav"
    class="navbar navbar-expand-lg sticky-top site-navbar"
    data-bs-theme="dark"
    aria-label="Huvudnavigation"
  >
    <div class="page-container navbar-container">
      <router-link class="navbar-brand fw-bold" to="/" aria-label="Admir Muhic - startsida">
        admirmuhic.se
      </router-link>

      <button
        class="navbar-toggler"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#navbarSupportedContent"
        aria-controls="navbarSupportedContent"
        aria-expanded="false"
        aria-label="Visa eller dölj navigering"
      >
        <span class="navbar-toggler-icon"></span>
      </button>

      <div class="collapse navbar-collapse" id="navbarSupportedContent">
        <ul class="navbar-nav ms-auto align-items-lg-center gap-lg-2 my-3 my-lg-0">
          <li v-for="item in navItems" :key="item.path" class="nav-item">
            <router-link class="nav-link site-nav-link" :to="`/${item.path}`">
              {{ item.label }}
            </router-link>
          </li>
          <li class="nav-item ms-lg-2">
            <router-link class="nav-link ui-button ui-button--nav" to="/contact">
              Kontakta mig
              <i class="bi bi-arrow-up-right ms-1" aria-hidden="true"></i>
            </router-link>
          </li>
        </ul>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { shallowRef } from "vue";

const navItems = shallowRef([
  { path: "about-me", label: "Om mig" },
  { path: "projects", label: "Projekt" },
  { path: "resume", label: "CV" },
  { path: "architecture", label: "Arkitektur" },
]);

defineOptions({
  name: "TheNavbar",
});
</script>

<style scoped lang="scss">
.site-navbar {
  padding-block: 0.9rem;
  border-bottom: 1px solid var(--bs-border-color);
  background-color: rgba(var(--color-page-rgb), 0.82);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
}

.navbar-container {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
}

.navbar-brand {
  color: var(--color-text-primary);
  letter-spacing: -0.03em;
}

.navbar-brand:hover,
.navbar-brand:focus {
  color: var(--color-accent);
}

.site-nav-link {
  padding: 0.6rem 0.85rem;
  border-radius: var(--radius-sm);
  color: var(--color-text-muted);
  transition:
    color 180ms ease,
    background-color 180ms ease;
}

.site-nav-link:hover,
.site-nav-link:focus-visible,
.site-nav-link.router-link-active {
  color: var(--color-text-primary);
  background-color: rgba(var(--color-accent-rgb), 0.1);
}

.navbar-toggler {
  padding: 0.45rem 0.6rem;
  border-color: var(--bs-border-color);
}

.navbar-toggler:focus {
  box-shadow: var(--shadow-focus-ring);
}

@media (max-width: 991.98px) {
  .navbar-collapse {
    margin-top: 0.85rem;
    padding: 0.75rem;
    border: 1px solid var(--bs-border-color);
    border-radius: var(--radius-menu);
    background-color: var(--color-surface);
  }

  .ui-button--nav {
    margin-top: 0.35rem;
    text-align: center;
  }
}

@media (prefers-reduced-motion: reduce) {
  .site-nav-link {
    transition: none;
  }
}
</style>
