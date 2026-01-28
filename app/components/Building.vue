<template>
  <section class="relative w-full overflow-x-hidden">
    <div class="relative bg-teal-700 rounded-3xl mx-4 md:mx-6 lg:mx-8 my-8 overflow-hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 lg:gap-12 items-center min-h-[400px] md:min-h-[500px]">
          
          <!-- TEXT -->
          <div class="flex flex-col justify-center space-y-6 md:space-y-8 text-center lg:text-left">
            <h2 class="text-3xl sm:text-4xl md:text-5xl lg:text-6xl font-bold text-white leading-tight">
              We are building financial foundations
            </h2>

            <button
              class="w-fit mx-auto lg:mx-0 px-8 py-3 md:px-10 md:py-4 bg-lime-400 text-gray-900 font-semibold rounded-full hover:bg-lime-300 transition-colors text-sm md:text-base flex items-center gap-2"
            >
              Let's Talk
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
              </svg>
            </button>
          </div>

          <!-- DESKTOP PARALLAX -->
          <div class="hidden lg:flex items-center justify-end relative h-[400px] overflow-hidden">
            <div
              ref="parallaxElement"
              class="absolute inset-0 flex items-center justify-center"
              :style="{ transform: `translateY(${parallaxOffset}px)` }"
            >
              <svg class="w-full h-full max-w-sm" viewBox="0 0 300 400" fill="none" xmlns="http://www.w3.org/2000/svg">
                <rect x="20" y="20" width="260" height="360" rx="30" fill="#0D7377" />
                <rect x="80" y="280" width="30" height="60" fill="#6FD39F" opacity="0.8" />
                <rect x="125" y="240" width="30" height="100" fill="#6FD39F" opacity="0.9" />
                <rect x="170" y="200" width="30" height="140" fill="#6FD39F" />
                <path d="M 200 150 L 220 170 L 180 170 Z" fill="#6FD39F" />
                <line x1="200" y1="170" x2="200" y2="120" stroke="#6FD39F" stroke-width="3" stroke-linecap="round" />
              </svg>
            </div>
          </div>
        </div>
      </div>

      <!-- MOBILE SVG -->
      <div class="lg:hidden flex justify-center px-4">
        <svg class="w-64 h-80" viewBox="0 0 300 400" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="80" y="280" width="30" height="60" fill="#6FD39F" opacity="0.8" />
          <rect x="125" y="240" width="30" height="100" fill="#6FD39F" opacity="0.9" />
          <rect x="170" y="200" width="30" height="140" fill="#6FD39F" />
          <path d="M 200 150 L 220 170 L 180 170 Z" fill="#6FD39F" />
          <line x1="200" y1="170" x2="200" y2="120" stroke="#6FD39F" stroke-width="3" stroke-linecap="round" />
        </svg>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const parallaxElement = ref<HTMLDivElement | null>(null)
const parallaxOffset = ref(0)

const handleScroll = () => {
  if (!parallaxElement.value) return

  const rect = parallaxElement.value.getBoundingClientRect()
  const windowHeight = window.innerHeight
  const elementCenter = rect.top + rect.height / 2

  const offset = (elementCenter - windowHeight / 2) * 0.5
  parallaxOffset.value = offset
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll, { passive: true })
  handleScroll()
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>
