<template>
  <nav class="nav" :class="{ scrolled: isScrolled }">
    <div class="nav__inner container">
      <!-- Logo -->
      <a href="/" class="nav__logo">
        <span class="nav__logo-mark">▲</span>
        <span class="nav__logo-text">APEX</span>
      </a>

      <!-- Desktop Links -->
      <ul class="nav__links">
        <li v-for="link in links" :key="link.label">
          <a :href="link.href" class="nav__link">{{ link.label }}</a>
        </li>
      </ul>

      <!-- CTA -->
      <a href="#contact" class="nav__cta">
        Start a Project
        <span class="nav__cta-arrow">→</span>
      </a>

      <!-- Mobile burger -->
      <button class="nav__burger" @click="menuOpen = !menuOpen" :aria-expanded="menuOpen">
        <span></span><span></span><span></span>
      </button>
    </div>

    <!-- Mobile menu -->
    <Transition name="mobile-menu">
      <div v-if="menuOpen" class="nav__mobile">
        <ul>
          <li v-for="link in links" :key="link.label">
            <a :href="link.href" class="nav__mobile-link" @click="menuOpen = false">
              {{ link.label }}
            </a>
          </li>
        </ul>
        <a href="#contact" class="nav__mobile-cta" @click="menuOpen = false">Start a Project →</a>
      </div>
    </Transition>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const menuOpen = ref(false)

const links = [
  { label: 'Services', href: '#services' },
  { label: 'Work',     href: '#work' },
  { label: 'Process',  href: '#process' },
  { label: 'About',    href: '#about' },
]

function onScroll() {
  isScrolled.value = window.scrollY > 60
}

onMounted(() => window.addEventListener('scroll', onScroll, { passive: true }))
onUnmounted(() => window.removeEventListener('scroll', onScroll))
</script>

<style scoped>
.nav {
  position: fixed;
  top: 0; left: 0; right: 0;
  z-index: 100;
  padding: 1.5rem 0;
  transition: padding 0.4s ease, background 0.4s ease, backdrop-filter 0.4s ease;
}

.nav.scrolled {
  padding: 0.9rem 0;
  background: rgba(10,10,11,0.88);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--border);
}

.nav__inner {
  display: flex;
  align-items: center;
  gap: 2rem;
}

.nav__logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-family: var(--font-ui);
  font-weight: 800;
  font-size: 1.1rem;
  letter-spacing: 0.15em;
  color: var(--white);
}

.nav__logo-mark {
  color: var(--gold);
  font-size: 0.8rem;
  line-height: 1;
}

.nav__links {
  display: flex;
  list-style: none;
  gap: 2.5rem;
  margin-left: auto;
}

@media (max-width: 768px) {
  .nav__links { display: none; }
}

.nav__link {
  font-family: var(--font-ui);
  font-size: 0.82rem;
  font-weight: 500;
  letter-spacing: 0.08em;
  color: var(--muted);
  transition: color 0.2s;
}
.nav__link:hover { color: var(--white); }

.nav__cta {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-family: var(--font-ui);
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  color: var(--bg);
  background: var(--gold);
  padding: 0.6rem 1.3rem;
  border-radius: 2px;
  transition: background 0.2s, transform 0.2s;
  white-space: nowrap;
}
.nav__cta:hover {
  background: var(--accent);
  transform: translateY(-1px);
}

@media (max-width: 600px) { .nav__cta { display: none; } }

.nav__burger {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
  margin-left: auto;
}
@media (max-width: 768px) { .nav__burger { display: flex; } }

.nav__burger span {
  display: block;
  width: 22px;
  height: 1.5px;
  background: var(--white);
  transition: 0.3s;
}

.nav__mobile {
  background: var(--surface);
  border-top: 1px solid var(--border);
  padding: 1.5rem 2rem 2rem;
}

.nav__mobile ul { list-style: none; }

.nav__mobile-link {
  display: block;
  font-size: 1.1rem;
  font-weight: 500;
  padding: 0.8rem 0;
  border-bottom: 1px solid var(--border);
  color: var(--muted);
  transition: color 0.2s;
}
.nav__mobile-link:hover { color: var(--white); }

.nav__mobile-cta {
  display: inline-block;
  margin-top: 1.5rem;
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--gold);
}

.mobile-menu-enter-active,
.mobile-menu-leave-active { transition: opacity 0.25s, transform 0.25s; }
.mobile-menu-enter-from, .mobile-menu-leave-to { opacity: 0; transform: translateY(-8px); }
</style>
