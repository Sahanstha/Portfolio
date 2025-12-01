<script setup>
import { onMounted } from 'vue'
import gsap from 'gsap'

onMounted(() => {
  const tl = gsap.timeline()
  
  tl.from('.hero-text', {
    y: 100,
    opacity: 0,
    duration: 1,
    stagger: 0.2,
    ease: 'power4.out'
  })
  .from('.hero-btn', {
    scale: 0,
    opacity: 0,
    duration: 0.5,
    ease: 'back.out(1.7)'
  }, '-=0.5')
})
</script>

<template>
  <section id="hero" class="min-h-screen flex items-center justify-center relative overflow-hidden pt-20">
    <!-- Background Elements -->
    <div class="absolute top-0 left-0 w-full h-full overflow-hidden -z-10">
      <div class="absolute top-1/4 left-1/4 w-96 h-96 bg-accent/10 rounded-full blur-3xl"></div>
      <div class="absolute bottom-1/4 right-1/4 w-96 h-96 bg-purple-500/10 rounded-full blur-3xl"></div>
    </div>

    <div class="container mx-auto px-6 text-center">
      <h1 class="text-5xl md:text-7xl lg:text-8xl font-bold mb-6 tracking-tighter">
        <span class="hero-text block text-transparent bg-clip-text bg-gradient-to-r from-white to-gray-500">
          Creative
        </span>
        <span class="hero-text block text-accent">
          Developer
        </span>
      </h1>
      
      <p class="hero-text text-xl md:text-2xl text-gray-400 max-w-2xl mx-auto mb-10">
        Crafting digital experiences with code and creativity.
      </p>
      
      <div class="hero-btn">
        <a href="#projects" class="inline-block px-8 py-4 bg-accent text-primary font-bold rounded-full hover:bg-white transition-colors duration-300 transform hover:scale-105">
          View My Work
        </a>
      </div>
    </div>
  </section>
</template>
