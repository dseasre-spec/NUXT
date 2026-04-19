<template>
  <footer class="footer">
    <div class="container">
      <div class="footer__top">
        <div class="footer__brand">
          <a href="/" class="footer__logo">
            <span class="footer__logo-mark">▲</span> APEX
          </a>
          <p class="footer__tagline">
            Crafting digital experiences that<br>
            stand the test of time.
          </p>
          <div class="footer__socials">
            <a v-for="s in socials" :key="s.label" :href="s.href" class="footer__social" :aria-label="s.label">
              <span v-html="s.icon"></span>
            </a>
          </div>
        </div>

        <nav v-for="col in nav" :key="col.label" class="footer__col">
          <h4 class="footer__col-title">{{ col.label }}</h4>
          <ul>
            <li v-for="link in col.links" :key="link.label">
              <a :href="link.href" class="footer__link">{{ link.label }}</a>
            </li>
          </ul>
        </nav>
      </div>

      <div class="footer__bottom">
        <p class="footer__copy">© {{ year }} APEX Studio. All rights reserved.</p>
        <div class="footer__legal">
          <a href="#">Privacy Policy</a>
          <a href="#">Terms of Service</a>
          <a href="#">Cookie Settings</a>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
const year = new Date().getFullYear()

const socials = [
  {
    label: 'Twitter',
    href: '#',
    icon: `<svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg>`
  },
  {
    label: 'LinkedIn',
    href: '#',
    icon: `<svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 0 1-2.063-2.065 2.064 2.064 0 1 1 2.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>`
  },
  {
    label: 'Dribbble',
    href: '#',
    icon: `<svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M12 24C5.385 24 0 18.615 0 12S5.385 0 12 0s12 5.385 12 12-5.385 12-12 12zm10.12-10.358c-.35-.11-3.17-.953-6.384-.438 1.34 3.684 1.887 6.684 1.992 7.308 2.3-1.555 3.936-4.02 4.395-6.87zm-6.115 7.808c-.153-.9-.75-4.032-2.19-7.77l-.066.02c-5.79 2.015-7.86 6.025-8.04 6.4 1.73 1.358 3.92 2.166 6.29 2.166 1.42 0 2.77-.29 4.01-.814zm-9.98-2.836c.24-.43 3.174-5.382 8.395-7.027.13-.04.275-.08.41-.12-.26-.585-.54-1.167-.832-1.74C8.566 11.774 3.14 11.86 2.95 11.86c-.017 0 0 0 0 0v.18c0 2.506.968 4.799 2.544 6.514zm-2.538-8.12c.185 0 4.993-.063 9.348-1.46-.336-.6-.67-1.186-1.02-1.752-3.94 1.177-7.765 1.115-8.188 1.108-.02 0-.04 0-.06-.001v.15c0 .687.09 1.353.24 1.995l-.32-.04zM8.47 2.704c1.67.97 3.12 2.372 4.16 4.072 3.34-1.255 5.84-3.075 6.184-3.313A10.016 10.016 0 0 0 12 1.895c-1.28 0-2.502.25-3.622.695zm8.756 1.554c-.38.27-2.93 2.04-6.39 3.298a22.898 22.898 0 0 1 .876 2.232l.157-.04c3.48-1.067 6.795-.13 7.18-.027-.41-2.092-1.43-3.953-2.824-5.463z"/></svg>`
  },
]

const nav = [
  {
    label: 'Services',
    links: [
      { label: 'Digital Strategy', href: '#services' },
      { label: 'Brand & Identity', href: '#services' },
      { label: 'UX / Product Design', href: '#services' },
      { label: 'Web Engineering', href: '#services' },
      { label: 'Mobile Apps', href: '#services' },
    ]
  },
  {
    label: 'Company',
    links: [
      { label: 'About', href: '#about' },
      { label: 'Process', href: '#process' },
      { label: 'Work', href: '#work' },
      { label: 'Careers', href: '#' },
      { label: 'Blog', href: '#' },
    ]
  },
  {
    label: 'Contact',
    links: [
      { label: 'Start a Project', href: '#contact' },
      { label: 'hello@apex.studio', href: 'mailto:hello@apex.studio' },
      { label: '+1 (202) 555-0178', href: 'tel:+12025550178' },
    ]
  },
]
</script>

<style scoped>
.footer {
  background: var(--surface);
  border-top: 1px solid var(--border);
  padding: 5rem 0 2.5rem;
}

.footer__top {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  gap: 3rem;
  margin-bottom: 4rem;
}

@media (max-width: 900px) {
  .footer__top { grid-template-columns: 1fr 1fr; }
}
@media (max-width: 500px) {
  .footer__top { grid-template-columns: 1fr; }
}

.footer__logo {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  font-family: var(--font-ui);
  font-weight: 800;
  font-size: 1.1rem;
  letter-spacing: 0.15em;
  color: var(--white);
  margin-bottom: 1.25rem;
}

.footer__logo-mark { color: var(--gold); font-size: 0.8rem; }

.footer__tagline {
  color: var(--muted);
  font-size: 0.88rem;
  line-height: 1.7;
  margin-bottom: 1.5rem;
}

.footer__socials {
  display: flex;
  gap: 0.8rem;
}

.footer__social {
  width: 36px; height: 36px;
  border: 1px solid var(--border);
  border-radius: 4px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--muted);
  transition: border-color 0.2s, color 0.2s;
}
.footer__social:hover {
  border-color: var(--gold-dim);
  color: var(--gold);
}

.footer__col h4, .footer__col-title {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--white);
  margin-bottom: 1.25rem;
}

.footer__col ul { list-style: none; display: flex; flex-direction: column; gap: 0.7rem; }

.footer__link {
  font-size: 0.85rem;
  color: var(--muted);
  transition: color 0.2s;
}
.footer__link:hover { color: var(--gold); }

.footer__bottom {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: 2rem;
  border-top: 1px solid var(--border);
  flex-wrap: wrap;
  gap: 1rem;
}

.footer__copy {
  font-size: 0.78rem;
  color: var(--muted);
}

.footer__legal {
  display: flex;
  gap: 1.5rem;
}

.footer__legal a {
  font-size: 0.78rem;
  color: var(--muted);
  transition: color 0.2s;
}
.footer__legal a:hover { color: var(--white); }
</style>
