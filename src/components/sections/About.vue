<script setup>
import { onMounted } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

const skills = [
  'Vue.js', 'React', 'JavaScript', 'TypeScript', 
  'Tailwind CSS', 'Node.js', 'GSAP', 'Three.js',
  'UI/UX Design', 'Git'
]

onMounted(() => {
  gsap.from('.skill-tag', {
    scrollTrigger: {
      trigger: '#about',
      start: 'top 70%',
    },
    y: 50,
    opacity: 0,
    duration: 0.6,
    stagger: 0.05,
    ease: 'back.out(1.7)'
  })
})
</script>

<template>
  <section id="about" class="py-20">
    <div class="container mx-auto px-6">
      <div class="flex flex-col md:flex-row items-center gap-12">
        <div class="md:w-1/2">
          <h2 class="text-4xl font-bold mb-6">
            <span class="border-b-4 border-accent pb-2">About Me</span>
          </h2>
          <p class="text-gray-300 text-lg leading-relaxed mb-6">
            I'm a passionate developer with a keen eye for design. I specialize in building interactive web experiences that are not only functional but also visually appealing.
          </p>
          <p class="text-gray-300 text-lg leading-relaxed">
            With a background in both design and engineering, I bridge the gap between aesthetics and technical implementation. I love experimenting with new technologies and pushing the boundaries of what's possible on the web.
          </p>
        </div>
        
        <div class="md:w-1/2">
          <h3 class="text-2xl font-bold mb-6 text-accent">Tech Stack</h3>
          <div class="flex flex-wrap gap-3">
            <span v-for="skill in skills" :key="skill" class="skill-tag px-4 py-2 bg-secondary/50 border border-white/10 rounded-full text-sm font-medium hover:bg-accent hover:text-primary transition-colors duration-300 cursor-default">
              {{ skill }}
            </span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
