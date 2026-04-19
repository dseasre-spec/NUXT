<template>
  <section id="services" class="services">
    <div class="container">

      <!-- Section header -->
      <div class="section-header">
        <span class="label">What We Do</span>
        <h2 class="section-title">
          End-to-end<br>
          <em>capabilities.</em>
        </h2>
        <p class="section-desc">
          From early-stage strategy to launch and beyond — every discipline you need under one roof.
        </p>
      </div>

      <!-- Services grid -->
      <div class="services__grid">
        <article
          v-for="(service, i) in services"
          :key="service.id"
          class="service-card"
          :class="{ 'service-card--featured': service.featured }"
          :style="`--card-delay: ${i * 0.08}s`"
        >
          <div class="service-card__top">
            <span class="service-card__num">{{ String(i + 1).padStart(2, '0') }}</span>
            <div class="service-card__icon" v-html="service.icon"></div>
          </div>

          <h3 class="service-card__title">{{ service.title }}</h3>
          <p class="service-card__desc">{{ service.desc }}</p>

          <ul class="service-card__tags">
            <li v-for="tag in service.tags" :key="tag">{{ tag }}</li>
          </ul>

          <a :href="service.href" class="service-card__link">
            Learn more
            <svg width="14" height="14" viewBox="0 0 14 14" fill="none">
              <path d="M1 7h12M8 2l5 5-5 5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </a>
        </article>
      </div>
    </div>
  </section>
</template>

<script setup>
const services = [
  {
    id: 'strategy',
    title: 'Digital Strategy',
    desc: 'We map competitive landscapes, identify growth levers, and create actionable roadmaps that align your business model with market opportunity.',
    icon: `<svg width="28" height="28" viewBox="0 0 28 28" fill="none">
             <circle cx="14" cy="14" r="12" stroke="currentColor" stroke-width="1.2"/>
             <circle cx="14" cy="14" r="6" stroke="currentColor" stroke-width="1.2"/>
             <circle cx="14" cy="14" r="1.5" fill="currentColor"/>
             <line x1="14" y1="2" x2="14" y2="8" stroke="currentColor" stroke-width="1.2"/>
             <line x1="26" y1="14" x2="20" y2="14" stroke="currentColor" stroke-width="1.2"/>
           </svg>`,
    tags: ['Market Research', 'Product Strategy', 'OKRs', 'Roadmapping'],
    href: '#contact',
    featured: false
  },
  {
    id: 'brand',
    title: 'Brand & Identity',
    desc: 'Distinctive visual systems, naming, and messaging that give your company an unforgettable presence across every touchpoint.',
    icon: `<svg width="28" height="28" viewBox="0 0 28 28" fill="none">
             <rect x="3" y="3" width="10" height="10" stroke="currentColor" stroke-width="1.2"/>
             <rect x="15" y="3" width="10" height="10" rx="5" stroke="currentColor" stroke-width="1.2"/>
             <polygon points="3,25 8,15 13,25" stroke="currentColor" stroke-width="1.2" fill="none"/>
             <rect x="15" y="15" width="10" height="10" stroke="currentColor" stroke-width="1.2" transform="rotate(45 20 20)"/>
           </svg>`,
    tags: ['Logo', 'Typography', 'Brand Guidelines', 'Messaging'],
    href: '#contact',
    featured: true
  },
  {
    id: 'design',
    title: 'UX / Product Design',
    desc: 'Research-led interfaces that convert. We prototype, test, and refine until every flow feels inevitable.',
    icon: `<svg width="28" height="28" viewBox="0 0 28 28" fill="none">
             <rect x="4" y="4" width="20" height="15" rx="2" stroke="currentColor" stroke-width="1.2"/>
             <line x1="4" y1="10" x2="24" y2="10" stroke="currentColor" stroke-width="1.2"/>
             <circle cx="7" cy="7" r="1" fill="currentColor"/>
             <circle cx="11" cy="7" r="1" fill="currentColor"/>
             <line x1="9" y1="24" x2="19" y2="24" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
             <line x1="14" y1="19" x2="14" y2="24" stroke="currentColor" stroke-width="1.2"/>
           </svg>`,
    tags: ['User Research', 'Figma', 'Prototyping', 'Design Systems'],
    href: '#contact',
    featured: false
  },
  {
    id: 'engineering',
    title: 'Web Engineering',
    desc: 'Blazing-fast, accessible, scalable — we build frontend and full-stack applications that handle real-world load with elegance.',
    icon: `<svg width="28" height="28" viewBox="0 0 28 28" fill="none">
             <polyline points="8,10 3,14 8,18" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/>
             <polyline points="20,10 25,14 20,18" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/>
             <line x1="17" y1="6" x2="11" y2="22" stroke="currentColor" stroke-width="1.4" stroke-linecap="round"/>
           </svg>`,
    tags: ['Nuxt', 'Next.js', 'Node', 'PostgreSQL', 'TypeScript'],
    href: '#contact',
    featured: false
  },
  {
    id: 'mobile',
    title: 'Mobile Apps',
    desc: 'Native-feel cross-platform apps with smooth animations, offline support, and tight platform integration on iOS and Android.',
    icon: `<svg width="28" height="28" viewBox="0 0 28 28" fill="none">
             <rect x="8" y="2" width="12" height="24" rx="3" stroke="currentColor" stroke-width="1.2"/>
             <line x1="12" y1="22" x2="16" y2="22" stroke="currentColor" stroke-width="1.4" stroke-linecap="round"/>
           </svg>`,
    tags: ['React Native', 'Flutter', 'iOS', 'Android'],
    href: '#contact',
    featured: false
  },
  {
    id: 'growth',
    title: 'Growth & Analytics',
    desc: 'Data infrastructure, conversion optimisation, and performance marketing that turn traffic into measurable, repeatable revenue.',
    icon: `<svg width="28" height="28" viewBox="0 0 28 28" fill="none">
             <polyline points="3,22 9,14 15,18 24,6" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/>
             <circle cx="24" cy="6" r="2" stroke="currentColor" stroke-width="1.2"/>
           </svg>`,
    tags: ['Analytics', 'SEO', 'CRO', 'Paid Media'],
    href: '#contact',
    featured: false
  },
]
</script>

<style scoped>
.services {
  padding: 8rem 0;
  position: relative;
}

/* Section header */
.section-header {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
  align-items: start;
  margin-bottom: 5rem;
}

@media (max-width: 768px) {
  .section-header { grid-template-columns: 1fr; }
}

.section-header .label { align-self: center; }

.section-title {
  font-family: var(--font-display);
  font-size: clamp(2.4rem, 5vw, 4.5rem);
  font-weight: 300;
  line-height: 1.05;
  color: var(--white);
}
.section-title em {
  font-style: italic;
  color: var(--gold);
}

.section-desc {
  color: var(--muted);
  line-height: 1.7;
  font-size: 1rem;
  max-width: 380px;
  align-self: end;
}

/* Grid */
.services__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1px;
  background: var(--border);
  border: 1px solid var(--border);
}

@media (max-width: 1024px) { .services__grid { grid-template-columns: repeat(2, 1fr); } }
@media (max-width: 600px)  { .services__grid { grid-template-columns: 1fr; } }

/* Card */
.service-card {
  position: relative;
  background: var(--surface);
  padding: 2.5rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  transition: background 0.3s;
  animation: cardReveal 0.7s var(--ease-expo) both;
  animation-delay: var(--card-delay, 0s);
  overflow: hidden;
}

.service-card::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, var(--gold-glow) 0%, transparent 60%);
  opacity: 0;
  transition: opacity 0.4s;
}

.service-card:hover {
  background: var(--surface2);
}
.service-card:hover::after { opacity: 1; }

.service-card--featured {
  background: var(--surface2);
  border: 1px solid var(--gold-dim);
}
.service-card--featured::before {
  content: 'Popular';
  position: absolute;
  top: 1.5rem; right: 1.5rem;
  font-family: var(--font-mono);
  font-size: 0.65rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--gold);
  background: rgba(201,168,76,0.12);
  padding: 0.3rem 0.7rem;
  border-radius: 2px;
}

.service-card__top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 0.5rem;
}

.service-card__num {
  font-family: var(--font-mono);
  font-size: 0.7rem;
  color: var(--gold-dim);
  letter-spacing: 0.05em;
}

.service-card__icon {
  color: var(--gold);
  opacity: 0.8;
  transition: opacity 0.3s, transform 0.3s;
}
.service-card:hover .service-card__icon {
  opacity: 1;
  transform: scale(1.1) rotate(-3deg);
}

.service-card__title {
  font-family: var(--font-display);
  font-size: 1.5rem;
  font-weight: 600;
  color: var(--white);
  line-height: 1.2;
}

.service-card__desc {
  font-size: 0.9rem;
  color: var(--muted);
  line-height: 1.7;
  flex: 1;
}

.service-card__tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
  list-style: none;
}

.service-card__tags li {
  font-family: var(--font-mono);
  font-size: 0.65rem;
  letter-spacing: 0.08em;
  padding: 0.3rem 0.65rem;
  border: 1px solid var(--border);
  border-radius: 2px;
  color: var(--muted);
}

.service-card__link {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--gold);
  margin-top: 0.5rem;
  transition: gap 0.2s;
}
.service-card__link:hover { gap: 0.8rem; }

@keyframes cardReveal {
  from { opacity: 0; transform: translateY(24px); }
  to   { opacity: 1; transform: translateY(0); }
}
</style>
