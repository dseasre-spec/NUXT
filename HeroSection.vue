<template>
  <section class="hero">
    <!-- Decorative orbs -->
    <div class="hero__orb hero__orb--1"></div>
    <div class="hero__orb hero__orb--2"></div>

    <!-- Grid lines -->
    <div class="hero__grid" aria-hidden="true">
      <span v-for="n in 6" :key="n" class="hero__grid-line"></span>
    </div>

    <div class="container hero__inner">
      <!-- Badge -->
      <div class="hero__badge reveal" style="--delay:.1s">
        <span class="label">Est. 2019 · Remote-First Studio</span>
      </div>

      <!-- Headline -->
      <h1 class="hero__headline reveal" style="--delay:.22s">
        We build things<br>
        that <em>matter.</em>
      </h1>

      <!-- Sub -->
      <p class="hero__sub reveal" style="--delay:.38s">
        APEX is a full-service digital studio specialising in strategy,<br class="hide-mobile">
        brand design, and high-performance engineering for ambitious companies.
      </p>

      <!-- Actions -->
      <div class="hero__actions reveal" style="--delay:.5s">
        <a href="#services" class="btn btn--primary">Explore Services</a>
        <a href="#work" class="btn btn--ghost">See Our Work</a>
      </div>

      <!-- Stats -->
      <div class="hero__stats reveal" style="--delay:.65s">
        <div v-for="stat in stats" :key="stat.label" class="hero__stat">
          <span class="hero__stat-num">{{ stat.value }}</span>
          <span class="hero__stat-label">{{ stat.label }}</span>
        </div>
      </div>
    </div>

    <!-- Scroll indicator -->
    <div class="hero__scroll">
      <span class="label">Scroll</span>
      <div class="hero__scroll-line"></div>
    </div>
  </section>
</template>

<script setup>
const stats = [
  { value: '120+', label: 'Projects Delivered' },
  { value: '98%',  label: 'Client Retention' },
  { value: '40+',  label: 'Team Members' },
  { value: '18',   label: 'Countries Served' },
]
</script>

<style scoped>
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  overflow: hidden;
  padding-top: 7rem;
  padding-bottom: 4rem;
}

/* Orbs */
.hero__orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(120px);
  pointer-events: none;
}
.hero__orb--1 {
  width: 700px; height: 700px;
  background: radial-gradient(circle, rgba(201,168,76,0.12) 0%, transparent 70%);
  top: -200px; right: -200px;
}
.hero__orb--2 {
  width: 500px; height: 500px;
  background: radial-gradient(circle, rgba(201,168,76,0.07) 0%, transparent 70%);
  bottom: 0; left: -150px;
}

/* Grid lines */
.hero__grid {
  position: absolute;
  inset: 0;
  display: flex;
  justify-content: space-between;
  padding: 0 2rem;
  pointer-events: none;
}
.hero__grid-line {
  width: 1px;
  height: 100%;
  background: linear-gradient(to bottom, transparent, var(--border) 20%, var(--border) 80%, transparent);
}

/* Content */
.hero__inner {
  position: relative;
  z-index: 2;
}

.hero__badge {
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  border: 1px solid var(--gold-dim);
  padding: 0.45rem 1rem;
  border-radius: 2px;
  margin-bottom: 2.5rem;
}
.hero__badge::before {
  content: '';
  width: 6px; height: 6px;
  border-radius: 50%;
  background: var(--gold);
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; transform: scale(1); }
  50% { opacity: 0.4; transform: scale(0.8); }
}

.hero__headline {
  font-family: var(--font-display);
  font-size: clamp(3.5rem, 8vw, 8rem);
  font-weight: 300;
  line-height: 1.02;
  letter-spacing: -0.02em;
  color: var(--white);
  margin-bottom: 1.75rem;
}
.hero__headline em {
  font-style: italic;
  color: var(--gold);
}

.hero__sub {
  font-size: clamp(1rem, 1.6vw, 1.15rem);
  color: var(--muted);
  line-height: 1.75;
  max-width: 560px;
  margin-bottom: 2.5rem;
  font-weight: 400;
}

/* Buttons */
.hero__actions {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  margin-bottom: 4rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  font-family: var(--font-ui);
  font-size: 0.85rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  padding: 0.85rem 2rem;
  border-radius: 2px;
  transition: all 0.25s var(--ease-expo);
  cursor: pointer;
}
.btn--primary {
  background: var(--gold);
  color: var(--bg);
}
.btn--primary:hover {
  background: var(--accent);
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(201,168,76,0.25);
}
.btn--ghost {
  border: 1px solid var(--border);
  color: var(--muted);
  background: transparent;
}
.btn--ghost:hover {
  border-color: var(--gold-dim);
  color: var(--white);
  transform: translateY(-2px);
}

/* Stats */
.hero__stats {
  display: flex;
  gap: 3rem;
  flex-wrap: wrap;
  padding-top: 2.5rem;
  border-top: 1px solid var(--border);
}

.hero__stat {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.hero__stat-num {
  font-family: var(--font-display);
  font-size: 2.2rem;
  font-weight: 600;
  color: var(--white);
  line-height: 1;
}

.hero__stat-label {
  font-size: 0.72rem;
  font-weight: 500;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--muted);
}

/* Scroll */
.hero__scroll {
  position: absolute;
  bottom: 2.5rem;
  right: 2.5rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.75rem;
  z-index: 2;
}

.hero__scroll-line {
  width: 1px;
  height: 60px;
  background: linear-gradient(to bottom, var(--gold), transparent);
  animation: scrollLine 2s ease-in-out infinite;
}

@keyframes scrollLine {
  0%, 100% { opacity: 0.3; transform: scaleY(1); }
  50% { opacity: 1; transform: scaleY(1.2); }
}

/* Reveal animation */
.reveal {
  opacity: 0;
  transform: translateY(20px);
  animation: reveal 0.8s var(--ease-expo) forwards;
  animation-delay: var(--delay, 0s);
}
@keyframes reveal {
  to { opacity: 1; transform: translateY(0); }
}

@media (max-width: 768px) {
  .hide-mobile { display: none; }
  .hero__scroll { display: none; }
  .hero__stats { gap: 1.5rem; }
}
</style>
