<template>
  <div class="min-h-screen bg-white relative overflow-hidden">
    <div class="absolute top-0 left-0 w-full h-64 overflow-hidden">
      <div class="absolute top-8 left-32 w-64 h-32 opacity-30">
        <div class="grid grid-cols-12 gap-2">
          <div v-for="i in 96" :key="i" class="w-1.5 h-1.5 rounded-full bg-gray-300"></div>
        </div>
      </div>
    </div>

    <div class="container mx-auto px-6 lg:px-20 py-20 relative z-10">
      <div class="grid lg:grid-cols-2 gap-16 items-center">
  
        <div class="space-y-8">
          <div class="space-y-4">
            <h3 class="text-emerald-500 font-semibold tracking-wider text-sm uppercase">
              WHY CHOOSE US
            </h3>
            <h1 class="text-5xl lg:text-6xl font-bold text-gray-900 leading-tight">
              Discover business<br />Opportunities
            </h1>
          </div>

          <p class="text-gray-600 text-lg leading-relaxed max-w-xl">
            We use as filler text for layouts, non-readability is of great importance but
            because those who do not know how to pursue pleasure rationally encounter
            consequences that are extremely painful nor again is there anyone.
          </p>

          <div class="space-y-4 pt-4">
            <div class="flex items-start space-x-3">
              <svg class="w-6 h-6 text-emerald-500 flex-shrink-0 mt-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
              </svg>
              <span class="text-gray-900 font-medium text-lg">Profile Consultation</span>
            </div>
            
            <div class="flex items-start space-x-3">
              <svg class="w-6 h-6 text-emerald-500 flex-shrink-0 mt-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
              </svg>
              <span class="text-gray-900 font-medium text-lg">Asset management</span>
            </div>
            
            <div class="flex items-start space-x-3">
              <svg class="w-6 h-6 text-emerald-500 flex-shrink-0 mt-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
              </svg>
              <span class="text-gray-900 font-medium text-lg">No-risk business idea</span>
            </div>
          </div>
        </div>

    
        <div class="relative h-[600px] lg:h-[700px]">
          <div class="flex items-center justify-center h-full gap-4">
       
            <div 
              class="relative rounded-3xl overflow-hidden shadow-2xl cursor-pointer transition-all duration-700 ease-in-out"
              :class="expandedImage === 0 ? 'w-[70%] h-[90%]' : 'w-[30%] h-[85%]'"
              @click="expandImage(0)"
            >
              <img 
                :src="images[currentImages[0]].url" 
                :alt="images[currentImages[0]].title"
                class="w-full h-full object-cover"
              />
           
            </div>

            <div 
              class="relative rounded-3xl overflow-hidden shadow-2xl cursor-pointer transition-all duration-700 ease-in-out"
              :class="expandedImage === 1 ? 'w-[70%] h-[90%]' : 'w-[30%] h-[85%]'"
              @click="expandImage(1)"
            >
              <img 
                :src="images[currentImages[1]].url" 
                :alt="images[currentImages[1]].title"
                class="w-full h-full object-cover"
              />
      
            </div>

            <div 
              class="relative rounded-3xl overflow-hidden shadow-2xl cursor-pointer transition-all duration-700 ease-in-out"
              :class="expandedImage === 2 ? 'w-[70%] h-[90%]' : 'w-[30%] h-[85%]'"
              @click="expandImage(2)"
            >
              <img 
                :src="images[currentImages[2]].url" 
                :alt="images[currentImages[2]].title"
                class="w-full h-full object-cover"
              />
           
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const expandedImage = ref(null)
const currentImages = ref([0, 1, 2])
const autoRotateInterval = ref(null)

const images = [
  { 
    url: 'https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?w=800&h=1000&fit=crop', 
    title: 'Business Consultation',
    description: 'Expert guidance for your business growth'
  },
  { 
    url: 'https://images.unsplash.com/photo-1580489944761-15a19d654956?w=600&h=800&fit=crop', 
    title: 'Team Collaboration',
    description: 'Working together towards success'
  },
  { 
    url: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=600&h=800&fit=crop', 
    title: 'Professional Growth',
    description: 'Advancing your career objectives'
  },
  { 
    url: 'https://images.unsplash.com/photo-1573497019940-1c28c88b4f3e?w=800&h=1000&fit=crop', 
    title: 'Strategic Planning',
    description: 'Building roadmaps for success'
  },
  { 
    url: 'https://images.unsplash.com/photo-1560250097-0b93528c311a?w=600&h=800&fit=crop', 
    title: 'Business Development',
    description: 'Expanding opportunities and networks'
  },
  { 
    url: 'https://images.unsplash.com/photo-1573496799652-408c2ac9fe98?w=600&h=800&fit=crop', 
    title: 'Client Success',
    description: 'Delivering exceptional results'
  },
]

const expandImage = (index) => {
  expandedImage.value = expandedImage.value === index ? null : index
  if (expandedImage.value !== null) {
    stopAutoRotate()
  } else {
    startAutoRotate()
  }
}

const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const rotateImages = () => {
  currentImages.value = currentImages.value.map(index => {
    return (index + 1) % images.length
  })
}

const startAutoRotate = () => {
  stopAutoRotate()
  autoRotateInterval.value = setInterval(() => {
    if (expandedImage.value === null) {
      rotateImages()
    }
  }, 4000)
}

const stopAutoRotate = () => {
  if (autoRotateInterval.value) {
    clearInterval(autoRotateInterval.value)
    autoRotateInterval.value = null
  }
}

onMounted(() => {
  startAutoRotate()
})

onUnmounted(() => {
  stopAutoRotate()
})
</script>

<style scoped>
/* Smooth transitions */
</style>