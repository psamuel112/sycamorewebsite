<template>
  <section
    ref="statsSection"
    class="relative w-full bg-gray-50 py-16 md:py-24 lg:py-32 overflow-hidden"
  >
    <div class="absolute inset-0 opacity-5">
      <svg class="w-full h-full" viewBox="0 0 1200 400">
        <defs>
          <pattern id="dots" x="20" y="20" width="40" height="40" patternUnits="userSpaceOnUse">
            <circle cx="20" cy="20" r="2" fill="currentColor" />
          </pattern>
        </defs>
        <rect width="1200" height="400" fill="url(#dots)" />
      </svg>
    </div>

    <div class="absolute top-0 left-0 right-0 h-px bg-gray-200"></div>

    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 md:grid-cols-3 gap-8 md:gap-12 lg:gap-16">

        <!-- COUNTRIES -->
        <div class="flex flex-col items-center text-center md:items-center md:text-center space-y-2">
          <div class="text-5xl md:text-6xl lg:text-7xl font-bold text-teal-800">
            {{ displayedCountries }}
          </div>
          <p class="text-lg md:text-xl text-gray-600 font-medium">
            Countries Worldwide
          </p>
        </div>

        <!-- USERS -->
        <div class="flex flex-col items-center text-center md:items-center md:text-center space-y-2">
          <div class="text-5xl md:text-6xl lg:text-7xl font-bold text-teal-800">
            {{ displayedUsers }}
          </div>
          <p class="text-lg md:text-xl text-gray-600 font-medium">
            Registered User
          </p>
        </div>

        <!-- COMPANIES -->
        <div class="flex flex-col items-center text-center md:items-center md:text-center space-y-2">
          <div class="text-5xl md:text-6xl lg:text-7xl font-bold text-teal-800">
            {{ displayedCompanies }}
          </div>
          <p class="text-lg md:text-xl text-gray-600 font-medium">
            Small & Big Companies
          </p>
        </div>

      </div>
    </div>

    <div class="absolute bottom-0 left-0 right-0 h-px bg-gray-200"></div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

const statsSection = ref<HTMLElement | null>(null)
const displayedCountries = ref(0)
const displayedUsers = ref(0)
const displayedCompanies = ref(0)

const animateCounter = (start: number, end: number, duration = 2000): Promise<void> => {
  return new Promise((resolve) => {
    let startTime: number | null = null

    const animate = (timestamp: number) => {
      if (!startTime) startTime = timestamp
      const progress = Math.min((timestamp - startTime) / duration, 1)

      displayedCountries.value = Math.floor(end * progress)
      displayedUsers.value = Math.floor(156 * progress)
      displayedCompanies.value = Math.floor(23 * progress)

      if (progress < 1) {
        requestAnimationFrame(animate)
      } else {
        displayedCountries.value = end
        displayedUsers.value = 156
        displayedCompanies.value = 23
        resolve()
      }
    }

    requestAnimationFrame(animate)
  })
}

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          animateCounter(0, 200)
          observer.unobserve(entry.target)
        }
      })
    },
    { threshold: 0.1 }
  )

  if (statsSection.value) {
    observer.observe(statsSection.value)
  }
})
</script>
