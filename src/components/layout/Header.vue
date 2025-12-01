<script setup>
import { ref, onMounted } from 'vue'
import gsap from 'gsap'

const isMenuOpen = ref(false)
const navLinks = [
  { name: 'Home', href: '#hero' },
  { name: 'Projects', href: '#projects' },
  { name: 'About', href: '#about' },
  { name: 'Contact', href: '#contact' },
]

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

onMounted(() => {
  gsap.from('nav', {
    y: -100,
    opacity: 0,
    duration: 1,
    ease: 'power3.out',
    delay: 0.5
  })
})
</script>

<template>
  <header class="fixed top-0 left-0 w-full z-50 bg-primary/80 backdrop-blur-md border-b border-white/10">
    <nav class="container mx-auto px-6 py-4 flex justify-between items-center">
      <a href="#" class="text-2xl font-bold text-accent tracking-tighter">
        PORTFOLIO
      </a>

      <!-- Desktop Menu -->
      <ul class="hidden md:flex space-x-8">
        <li v-for="link in navLinks" :key="link.name">
          <a :href="link.href" class="text-gray-300 hover:text-accent transition-colors duration-300 text-sm uppercase tracking-widest">
            {{ link.name }}
          </a>
        </li>
      </ul>

      <!-- Mobile Menu Button -->
      <button @click="toggleMenu" class="md:hidden text-white focus:outline-none">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path v-if="!isMenuOpen" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
          <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
        </svg>
      </button>

      <!-- Mobile Menu -->
      <div v-if="isMenuOpen" class="absolute top-full left-0 w-full bg-primary border-b border-white/10 md:hidden">
        <ul class="flex flex-col py-4 px-6 space-y-4">
          <li v-for="link in navLinks" :key="link.name">
            <a :href="link.href" @click="isMenuOpen = false" class="block text-gray-300 hover:text-accent transition-colors duration-300">
              {{ link.name }}
            </a>
          </li>
        </ul>
      </div>
    </nav>
  </header>
</template>
