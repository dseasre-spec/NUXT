<template>
  <section id="work" class="testimonials">
    <div class="container">
      <div class="testimonials__header">
        <span class="label">Client Stories</span>
        <h2 class="testimonials__title">
          Trusted by<br>
          <em>great companies.</em>
        </h2>
      </div>

      <!-- Marquee logos -->
      <div class="logos">
        <div class="logos__track">
          <span v-for="brand in [...brands, ...brands]" :key="Math.random()" class="logos__item">
            {{ brand }}
          </span>
        </div>
      </div>

      <!-- Testimonial cards -->
      <div class="testimonials__grid">
        <blockquote
          v-for="(t, i) in testimonials"
          :key="t.author"
          class="testimonial"
          :style="`--t-delay: ${i * 0.1}s`"
        >
          <div class="testimonial__stars">★★★★★</div>
          <p class="testimonial__quote">{{ t.quote }}</p>
          <footer class="testimonial__footer">
            <div class="testimonial__avatar">{{ t.author[0] }}</div>
            <div>
              <div class="testimonial__author">{{ t.author }}</div>
              <div class="testimonial__role">{{ t.role }}</div>
            </div>
          </footer>
        </blockquote>
      </div>
    </div>
  </section>
</template>

<script setup>
const brands = ['Latitude', 'Forma', 'Meridian', 'Crestline', 'Aurum', 'Solace', 'Verdant', 'Nexus']

const testimonials = [
  {
    quote: "APEX didn't just build our product — they interrogated our assumptions and made it dramatically better. The result exceeded every metric we set.",
    author: 'Sofia Andersson',
    role: 'CEO, Meridian Labs'
  },
  {
    quote: "The team's ability to translate complex technical requirements into an effortless user experience is genuinely rare. A game-changing partner.",
    author: 'James Okafor',
    role: 'CTO, Crestline Finance'
  },
  {
    quote: "From strategy through to launch in 12 weeks. The discipline of their process kept us on track and the quality was breathtaking.",
    author: 'Maria Carvalho',
    role: 'CPO, Verdant Health'
  },
]
</script>

<style scoped>
.testimonials {
  padding: 8rem 0;
}

.testimonials__header {
  margin-bottom: 4rem;
}

.testimonials__title {
  font-family: var(--font-display);
  font-size: clamp(2.4rem, 5vw, 4.5rem);
  font-weight: 300;
  line-height: 1.05;
  margin-top: 1rem;
}
.testimonials__title em {
  font-style: italic;
  color: var(--gold);
}

/* Logos marquee */
.logos {
  overflow: hidden;
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
  padding: 1.2rem 0;
  margin-bottom: 5rem;
}

.logos__track {
  display: flex;
  gap: 4rem;
  white-space: nowrap;
  animation: marquee 18s linear infinite;
}

.logos__item {
  font-family: var(--font-ui);
  font-weight: 700;
  font-size: 0.85rem;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: var(--muted);
  opacity: 0.5;
  flex-shrink: 0;
}

@keyframes marquee {
  from { transform: translateX(0); }
  to   { transform: translateX(-50%); }
}

/* Cards */
.testimonials__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
}

@media (max-width: 900px) { .testimonials__grid { grid-template-columns: 1fr; } }

.testimonial {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 4px;
  padding: 2.2rem;
  display: flex;
  flex-direction: column;
  gap: 1.2rem;
  animation: fadeUp 0.7s var(--ease-expo) both;
  animation-delay: var(--t-delay, 0s);
  transition: border-color 0.3s, transform 0.3s;
}
.testimonial:hover {
  border-color: var(--gold-dim);
  transform: translateY(-4px);
}

.testimonial__stars {
  font-size: 0.85rem;
  color: var(--gold);
  letter-spacing: 0.1em;
}

.testimonial__quote {
  font-family: var(--font-display);
  font-size: 1.1rem;
  font-style: italic;
  line-height: 1.6;
  color: var(--accent);
  flex: 1;
}

.testimonial__footer {
  display: flex;
  align-items: center;
  gap: 0.9rem;
  padding-top: 1rem;
  border-top: 1px solid var(--border);
}

.testimonial__avatar {
  width: 38px; height: 38px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--gold-dim), var(--gold));
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: var(--font-display);
  font-weight: 600;
  font-size: 1rem;
  color: var(--bg);
  flex-shrink: 0;
}

.testimonial__author {
  font-weight: 600;
  font-size: 0.85rem;
  color: var(--white);
}

.testimonial__role {
  font-size: 0.75rem;
  color: var(--muted);
  margin-top: 0.1rem;
}

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}
</style>
