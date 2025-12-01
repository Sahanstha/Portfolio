<script setup>
const currentYear = new Date().getFullYear()
</script>

<template>
  <footer class="bg-primary border-t border-white/10 py-8">
    <div class="container mx-auto px-6 text-center">
      <p class="text-gray-400 text-sm">
        &copy; {{ currentYear }} Creative Portfolio. All rights reserved.
      </p>
      <div class="mt-4 flex justify-center space-x-6">
        <a href="#" class="text-gray-400 hover:text-accent transition-colors">Twitter</a>
        <a href="#" class="text-gray-400 hover:text-accent transition-colors">GitHub</a>
        <a href="#" class="text-gray-400 hover:text-accent transition-colors">LinkedIn</a>
      </div>
    </div>
  </footer>
</template>
