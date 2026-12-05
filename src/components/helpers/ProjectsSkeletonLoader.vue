<template>
  <div class="row g-4">
    <div v-for="i in 2" :key="i" class="col-md-6">
      <div
        class="card h-100 surface-card project-skeleton-card overflow-hidden"
        aria-hidden="true"
      >
        <div class="project-image-placeholder placeholder-glow">
          <div class="placeholder w-100 h-100"></div>
        </div>
        <div class="card-body p-4">
          <h5 class="card-title placeholder-glow">
            <span class="placeholder col-6"></span>
          </h5>
          <p class="card-text placeholder-glow">
            <span class="placeholder col-7"></span>
            <span class="placeholder col-4"></span>
            <span class="placeholder col-4"></span>
            <span class="placeholder col-6"></span>
          </p>
          <div class="d-flex justify-content-between align-items-center mt-3">
            <div class="placeholder-glow w-50">
              <span class="placeholder col-4 me-1"></span>
              <span class="placeholder col-4"></span>
            </div>
            <span class="placeholder col-3"></span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.project-skeleton-card {
  --surface-card-border: rgba(var(--color-muted-rgb), 0.13);
  --surface-card-background: var(--color-surface);
  --surface-card-shadow: none;
}

.project-image-placeholder {
  height: 180px;
  background-color: var(--color-surface-deep);
}

.placeholder {
  background-color: rgba(var(--color-muted-rgb), 0.18);
}
</style>
