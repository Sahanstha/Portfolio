<script setup>
import { onMounted, ref } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

const projects = [
  {
    title: 'E-Commerce Platform',
    category: 'Web Application',
    image: 'https://placehold.co/600x400/1e293b/38bdf8?text=E-Commerce',
    description: 'A full-featured online store built with Vue.js and Node.js.'
  },
  {
    title: 'Task Manager',
    category: 'Productivity Tool',
    image: 'https://placehold.co/600x400/1e293b/38bdf8?text=Task+App',
    description: 'A drag-and-drop task management application.'
  },
  {
    title: 'Portfolio v1',
    category: 'Website',
    image: 'https://placehold.co/600x400/1e293b/38bdf8?text=Portfolio',
    description: 'My previous portfolio site showcasing early work.'
  }
]

const selectedProject = ref(null)

const openProject = (project) => {
  selectedProject.value = project
  document.body.style.overflow = 'hidden'
}

const closeProject = () => {
  selectedProject.value = null
  document.body.style.overflow = ''
}

onMounted(() => {
  gsap.from('.project-card', {
    scrollTrigger: {
      trigger: '#projects',
      start: 'top 80%',
    },
    y: 100,
    opacity: 0,
    duration: 0.8,
    stagger: 0.2,
    ease: 'power3.out',
    clearProps: 'all'
  })
})
</script>

<template>
  <section id="projects" class="py-20 bg-secondary/20 relative overflow-hidden">
    <!-- Background Elements -->
    <div class="absolute top-0 left-0 w-full h-full overflow-hidden pointer-events-none">
      <div class="absolute top-20 left-10 w-64 h-64 bg-accent/10 rounded-full blur-3xl animate-pulse"></div>
      <div class="absolute bottom-20 right-10 w-96 h-96 bg-purple-500/10 rounded-full blur-3xl animate-pulse" style="animation-delay: 1s;"></div>
    </div>

    <div class="container mx-auto px-6 relative z-10">
      <h2 class="text-4xl font-bold mb-16 text-center">
        <span class="border-b-4 border-accent pb-2 inline-block hover:scale-105 transition-transform duration-300">Selected Works</span>
      </h2>

      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div 
          v-for="(project, index) in projects" 
          :key="index" 
          class="project-card group relative overflow-hidden rounded-xl bg-white/5 backdrop-blur-sm border border-white/10 hover:border-accent/50 transition-all duration-500 hover:shadow-[0_0_30px_rgba(56,189,248,0.2)] cursor-pointer hover:-translate-y-2"
          @click="openProject(project)"
        >
          <div class="aspect-video overflow-hidden relative">
            <div class="absolute inset-0 bg-gradient-to-t from-primary/80 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 z-10 flex items-end p-4">
              <span class="text-white font-medium transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">View Details</span>
            </div>
            <img :src="project.image" :alt="project.title" class="w-full h-full object-cover transform group-hover:scale-110 transition-transform duration-700">
          </div>
          
          <div class="p-6 relative">
            <div class="absolute -inset-1 bg-gradient-to-r from-accent/0 via-accent/10 to-accent/0 opacity-0 group-hover:opacity-100 blur transition-opacity duration-500"></div>
            <span class="text-accent text-sm font-medium tracking-wider uppercase relative z-10">{{ project.category }}</span>
            <h3 class="text-2xl font-bold mt-2 mb-3 group-hover:text-accent transition-colors relative z-10">{{ project.title }}</h3>
            <p class="text-gray-400 line-clamp-2 relative z-10">{{ project.description }}</p>
          </div>
        </div>
      </div>
    </div>

    <!-- Project Details Modal -->
    <Transition name="modal">
      <div v-if="selectedProject" class="fixed inset-0 z-50 flex items-center justify-center p-4" @click.self="closeProject">
        <div class="absolute inset-0 bg-black/80 backdrop-blur-md" @click="closeProject"></div>
        
        <div class="relative bg-secondary/90 border border-white/10 rounded-2xl w-full max-w-4xl max-h-[90vh] overflow-y-auto shadow-2xl transform transition-all">
          <button @click="closeProject" class="absolute top-4 right-4 p-2 rounded-full bg-black/20 hover:bg-white/10 text-white transition-colors z-10">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>

          <div class="grid md:grid-cols-2 gap-0">
            <div class="h-64 md:h-auto relative">
              <img :src="selectedProject.image" :alt="selectedProject.title" class="w-full h-full object-cover">
              <div class="absolute inset-0 bg-gradient-to-t from-secondary via-transparent to-transparent md:bg-gradient-to-r"></div>
            </div>
            
            <div class="p-8 md:p-10 flex flex-col justify-center">
              <span class="text-accent font-medium tracking-wider uppercase mb-2">{{ selectedProject.category }}</span>
              <h3 class="text-3xl md:text-4xl font-bold text-white mb-6">{{ selectedProject.title }}</h3>
              
              <div class="space-y-4 text-gray-300 leading-relaxed mb-8">
                <p>{{ selectedProject.description }}</p>
                <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.</p>
              </div>

              <div class="flex flex-wrap gap-3 mb-8">
                <span v-for="tech in ['Vue.js', 'Tailwind', 'GSAP']" :key="tech" class="px-3 py-1 rounded-full bg-white/5 border border-white/10 text-sm text-gray-300">
                  {{ tech }}
                </span>
              </div>

              <div class="flex gap-4">
                <button class="flex-1 bg-accent text-primary font-bold py-3 px-6 rounded-lg hover:bg-accent/90 transition-colors transform hover:-translate-y-1">
                  Live Demo
                </button>
                <button class="flex-1 border border-white/20 text-white font-bold py-3 px-6 rounded-lg hover:bg-white/10 transition-colors transform hover:-translate-y-1">
                  View Code
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </section>
</template>
