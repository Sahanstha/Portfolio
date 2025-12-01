<script setup>
import { onMounted } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

onMounted(() => {
  gsap.from('.contact-content', {
    scrollTrigger: {
      trigger: '#contact',
      start: 'top 75%',
    },
    y: 50,
    opacity: 0,
    duration: 0.8,
    ease: 'power3.out'
  })
})
</script>

<template>
  <section id="contact" class="py-32 bg-secondary/20">
    <div class="container mx-auto px-6 text-center contact-content">
      <h2 class="text-4xl md:text-5xl font-bold mb-8">
        Let's Work Together
      </h2>
      <p class="text-xl text-gray-400 mb-12 max-w-2xl mx-auto">
        Have a project in mind or just want to say hi? I'm always open to discussing new opportunities and creative ideas.
      </p>
      
      <a href="mailto:hello@example.com" class="inline-block px-10 py-5 bg-white text-primary text-lg font-bold rounded-full hover:bg-accent transition-colors duration-300 transform hover:scale-105">
        Get In Touch
      </a>
    </div>
  </section>
</template>
