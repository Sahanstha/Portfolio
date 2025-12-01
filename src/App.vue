<script setup>
import Header from './components/layout/Header.vue'
import Footer from './components/layout/Footer.vue'
import Hero from './components/sections/Hero.vue'
import Projects from './components/sections/Projects.vue'
import About from './components/sections/About.vue'
import Contact from './components/sections/Contact.vue'
</script>

<template>
  <div class="bg-primary min-h-screen text-white selection:bg-accent selection:text-primary">
    <Header />
    
    <main>
      <Hero />
      <Projects />
      <About />
      <Contact />
    </main>
    
    <Footer />
  </div>
</template>
