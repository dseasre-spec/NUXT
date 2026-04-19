<template>
  <div class="page">
    <AppNav />
    <main>
      <HeroSection />
      <ServicesSection />
      <ProcessSection />
      <TestimonialsSection />
      <ContactSection />
    </main>
    <AppFooter />
  </div>
</template>

<script setup>
useHead({
  title: 'APEX — Premium Digital Services',
  meta: [
    { name: 'description', content: 'APEX is a full-service digital studio: strategy, brand, design, and engineering for ambitious companies.' }
  ]
})
</script>

<style scoped>
.page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}
main { flex: 1; }
</style>
