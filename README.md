# APEX — Services Landing Page (Nuxt 3)

A full-service agency landing page built with **Nuxt 3** and **Vue 3**.

## ✦ Design
- **Aesthetic**: Luxury editorial dark — deep charcoal, gold accents, serif display type
- **Fonts**: Cormorant Garamond (display) · Syne (UI) · JetBrains Mono (labels)
- **Sections**: Hero · Services · Process · Testimonials · Contact · Footer

## 📁 Structure

```
nuxt-services-landing/
├── app.vue                         # Root app shell
├── nuxt.config.ts                  # Nuxt configuration
├── package.json
├── assets/
│   └── css/
│       └── main.css                # Design tokens + global styles
├── pages/
│   └── index.vue                   # Main landing page
└── components/
    ├── AppNav.vue                  # Sticky navigation with mobile menu
    ├── HeroSection.vue             # Hero with stats + animated orbs
    ├── ServicesSection.vue         # 6-service grid with icons
    ├── ProcessSection.vue          # 5-step process timeline
    ├── TestimonialsSection.vue     # Marquee logos + testimonial cards
    ├── ContactSection.vue          # Two-column contact form
    └── AppFooter.vue               # Full footer with nav columns
```

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Start dev server at http://localhost:3000
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 🎨 Customisation

All design tokens live in `assets/css/main.css` under `:root { }`.

Key tokens:
- `--gold` — primary accent colour
- `--bg` — page background
- `--font-display` — heading font
- `--font-ui` — body / UI font

To update services, edit the `services` array in `components/ServicesSection.vue`.
To update the contact form behaviour, modify `handleSubmit()` in `components/ContactSection.vue`.
