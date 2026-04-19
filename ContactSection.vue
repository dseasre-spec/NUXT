<template>
  <section id="contact" class="contact">
    <div class="contact__orb"></div>
    <div class="container contact__inner">

      <div class="contact__left">
        <span class="label">Get in Touch</span>
        <h2 class="contact__title">
          Ready to build<br>
          <em>something great?</em>
        </h2>
        <p class="contact__desc">
          Tell us about your project. We'll respond within 24 hours with thoughts, questions, and a proposed next step.
        </p>

        <div class="contact__details">
          <a href="mailto:hello@apex.studio" class="contact__detail">
            <span class="contact__detail-label">Email</span>
            hello@apex.studio
          </a>
          <a href="tel:+12025550178" class="contact__detail">
            <span class="contact__detail-label">Phone</span>
            +1 (202) 555-0178
          </a>
          <div class="contact__detail">
            <span class="contact__detail-label">Office</span>
            Remote-first · Global
          </div>
        </div>
      </div>

      <!-- Form -->
      <div class="contact__right">
        <form class="contact__form" @submit.prevent="handleSubmit" novalidate>
          <div class="form-row">
            <div class="form-field">
              <label for="name">Name</label>
              <input id="name" v-model="form.name" type="text" placeholder="Jane Smith" required />
            </div>
            <div class="form-field">
              <label for="email">Email</label>
              <input id="email" v-model="form.email" type="email" placeholder="jane@company.com" required />
            </div>
          </div>

          <div class="form-field">
            <label for="company">Company</label>
            <input id="company" v-model="form.company" type="text" placeholder="Acme Inc." />
          </div>

          <div class="form-field">
            <label for="service">Service Interested In</label>
            <select id="service" v-model="form.service">
              <option value="">Select a service…</option>
              <option v-for="opt in serviceOpts" :key="opt" :value="opt">{{ opt }}</option>
            </select>
          </div>

          <div class="form-field">
            <label for="message">Message</label>
            <textarea id="message" v-model="form.message" rows="5" placeholder="Tell us about your project, timeline, and budget range…" required></textarea>
          </div>

          <button type="submit" class="contact__submit" :disabled="submitted">
            <span v-if="!submitted">Send Message →</span>
            <span v-else>✓ Message Sent</span>
          </button>
        </form>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const serviceOpts = [
  'Digital Strategy',
  'Brand & Identity',
  'UX / Product Design',
  'Web Engineering',
  'Mobile Apps',
  'Growth & Analytics',
  'Full Partnership',
]

const form = ref({ name: '', email: '', company: '', service: '', message: '' })
const submitted = ref(false)

function handleSubmit() {
  submitted.value = true
  setTimeout(() => { submitted.value = false }, 3000)
}
</script>

<style scoped>
.contact {
  padding: 8rem 0;
  position: relative;
  background: var(--surface);
  border-top: 1px solid var(--border);
  overflow: hidden;
}

.contact__orb {
  position: absolute;
  width: 800px; height: 800px;
  background: radial-gradient(circle, rgba(201,168,76,0.07) 0%, transparent 65%);
  top: 50%; left: 50%;
  transform: translate(-50%, -50%);
  pointer-events: none;
}

.contact__inner {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 6rem;
  align-items: start;
  position: relative;
  z-index: 1;
}

@media (max-width: 900px) {
  .contact__inner { grid-template-columns: 1fr; gap: 3rem; }
}

.contact__left .label { margin-bottom: 1.5rem; display: block; }

.contact__title {
  font-family: var(--font-display);
  font-size: clamp(2.2rem, 4vw, 3.8rem);
  font-weight: 300;
  line-height: 1.08;
  margin-bottom: 1.5rem;
}
.contact__title em {
  font-style: italic;
  color: var(--gold);
}

.contact__desc {
  color: var(--muted);
  line-height: 1.7;
  font-size: 0.95rem;
  margin-bottom: 3rem;
}

.contact__details {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.contact__detail {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  font-size: 0.95rem;
  color: var(--white);
  transition: color 0.2s;
}
a.contact__detail:hover { color: var(--gold); }

.contact__detail-label {
  font-family: var(--font-mono);
  font-size: 0.65rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--gold);
}

/* Form */
.contact__form {
  display: flex;
  flex-direction: column;
  gap: 1.2rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

@media (max-width: 600px) { .form-row { grid-template-columns: 1fr; } }

.form-field {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-field label {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--muted);
}

.form-field input,
.form-field select,
.form-field textarea {
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 2px;
  padding: 0.8rem 1rem;
  color: var(--white);
  font-family: var(--font-ui);
  font-size: 0.9rem;
  transition: border-color 0.2s, box-shadow 0.2s;
  width: 100%;
  resize: vertical;
  outline: none;
  appearance: none;
}

.form-field input::placeholder,
.form-field textarea::placeholder {
  color: var(--muted);
  opacity: 0.6;
}

.form-field input:focus,
.form-field select:focus,
.form-field textarea:focus {
  border-color: var(--gold-dim);
  box-shadow: 0 0 0 3px rgba(201,168,76,0.1);
}

.contact__submit {
  align-self: flex-start;
  background: var(--gold);
  color: var(--bg);
  border: none;
  padding: 0.9rem 2.2rem;
  border-radius: 2px;
  font-family: var(--font-ui);
  font-size: 0.88rem;
  font-weight: 700;
  letter-spacing: 0.05em;
  cursor: pointer;
  transition: background 0.2s, transform 0.2s, opacity 0.2s;
}
.contact__submit:hover:not(:disabled) {
  background: var(--accent);
  transform: translateY(-2px);
}
.contact__submit:disabled {
  opacity: 0.7;
  cursor: default;
  background: #4a7c59;
  color: #c8e6d3;
}
</style>
