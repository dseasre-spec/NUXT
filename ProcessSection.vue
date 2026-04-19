<template>
  <section id="process" class="process">
    <div class="container">
      <div class="process__header">
        <span class="label">How We Work</span>
        <h2 class="process__title">
          A disciplined<br>
          <em>process.</em>
        </h2>
      </div>

      <div class="process__steps">
        <div
          v-for="(step, i) in steps"
          :key="step.id"
          class="process__step"
          :style="`--step-delay: ${i * 0.12}s`"
        >
          <div class="process__step-num">{{ String(i + 1).padStart(2,'0') }}</div>
          <div class="process__step-body">
            <h3 class="process__step-title">{{ step.title }}</h3>
            <p class="process__step-desc">{{ step.desc }}</p>
            <span class="process__step-duration">{{ step.duration }}</span>
          </div>
          <div v-if="i < steps.length - 1" class="process__step-connector" aria-hidden="true"></div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const steps = [
  {
    id: 'discover',
    title: 'Discovery',
    desc: 'Deep-dive workshops to align stakeholders, surface constraints, and define measurable success criteria.',
    duration: 'Week 1–2'
  },
  {
    id: 'strategy',
    title: 'Strategy & Architecture',
    desc: 'Information architecture, technical specs, and a phased delivery plan — built for scale and iteration.',
    duration: 'Week 2–3'
  },
  {
    id: 'design',
    title: 'Design & Prototype',
    desc: 'High-fidelity prototypes tested with real users before a single line of production code is written.',
    duration: 'Week 3–6'
  },
  {
    id: 'build',
    title: 'Build & Iterate',
    desc: 'Two-week sprints with continuous deployment, live previews, and weekly stakeholder demos.',
    duration: 'Week 6–18'
  },
  {
    id: 'launch',
    title: 'Launch & Optimise',
    desc: 'Staged rollout with monitoring, A/B testing, and rapid iteration based on real-world data.',
    duration: 'Ongoing'
  },
]
</script>

<style scoped>
.process {
  padding: 8rem 0;
  background: var(--surface);
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
}

.process__header {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  margin-bottom: 5rem;
  gap: 2rem;
  flex-wrap: wrap;
}

.process__title {
  font-family: var(--font-display);
  font-size: clamp(2.4rem, 5vw, 4.5rem);
  font-weight: 300;
  line-height: 1.05;
}
.process__title em {
  font-style: italic;
  color: var(--gold);
}

.process__steps {
  display: flex;
  flex-direction: column;
  gap: 0;
  position: relative;
}

.process__step {
  display: grid;
  grid-template-columns: 80px 1fr;
  gap: 2rem;
  position: relative;
  padding: 2.5rem 0;
  border-top: 1px solid var(--border);
  animation: stepReveal 0.6s var(--ease-expo) both;
  animation-delay: var(--step-delay, 0s);
  transition: background 0.2s;
}
.process__step:hover { background: rgba(255,255,255,0.01); }

.process__step:last-child { border-bottom: 1px solid var(--border); }

.process__step-num {
  font-family: var(--font-mono);
  font-size: 0.75rem;
  color: var(--gold);
  letter-spacing: 0.08em;
  padding-top: 0.3rem;
  align-self: start;
}

.process__step-body {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.5rem 3rem;
  align-items: start;
}

@media (max-width: 700px) {
  .process__step-body { grid-template-columns: 1fr; }
}

.process__step-title {
  font-family: var(--font-display);
  font-size: 1.6rem;
  font-weight: 600;
  color: var(--white);
  grid-column: 1;
}

.process__step-duration {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--gold-dim);
  justify-self: end;
  align-self: start;
  padding-top: 0.3rem;
}

@media (max-width: 700px) {
  .process__step-duration { justify-self: start; }
}

.process__step-desc {
  color: var(--muted);
  font-size: 0.9rem;
  line-height: 1.7;
  grid-column: 1;
}

@keyframes stepReveal {
  from { opacity: 0; transform: translateX(-16px); }
  to   { opacity: 1; transform: translateX(0); }
}
</style>
