<template>
  <div class="min-h-screen bg-gradient-to-br from-teal-50 via-blue-50 to-gray-100 py-20 px-4 relative overflow-hidden">
    <button 
      class="fixed bottom-8 right-8 w-14 h-14 rounded-full bg-white shadow-lg flex items-center justify-center hover:bg-emerald-50 transition-colors duration-300 border border-emerald-200 z-50"
      @click="scrollToTop"
    >
      <svg class="w-6 h-6 text-emerald-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 10l7-7m0 0l7 7m-7-7v18"></path>
      </svg>
    </button>

    <div class="container mx-auto max-w-7xl">
      <div class="bg-white rounded-[3rem] shadow-2xl overflow-hidden relative">
        <div class="grid lg:grid-cols-2 items-center min-h-[600px]">

          <div class="relative h-full min-h-[600px] flex items-center justify-center p-12 lg:p-16">
         
            <div class="relative z-10">
              <div class="w-80 h-96 rounded-[3rem]  overflow-hidden relative">    
                <transition name="fade-slide" mode="out-in">
                  <img 
                  loading="lazy"
                    :key="currentTestimonial"
                    :src="testimonials[currentTestimonial].image" 
                    :alt="testimonials[currentTestimonial].name"
                    class="w-full h-full object-cover"
                  />
                </transition>
              </div>
            </div>
        
          </div>
          <div class="p-12 lg:p-16 lg:pr-20 relative">
            <div class="mb-8">
              <div class="w-16 h-16 rounded-full bg-emerald-500 flex items-center justify-center">
                <svg class="w-8 h-8 text-white" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M14.017 21v-7.391c0-5.704 3.731-9.57 8.983-10.609l.995 2.151c-2.432.917-3.995 3.638-3.995 5.849h4v10h-9.983zm-14.017 0v-7.391c0-5.704 3.748-9.57 9-10.609l.996 2.151c-2.433.917-3.996 3.638-3.996 5.849h3.983v10h-9.983z"/>
                </svg>
              </div>
            </div>

            <transition name="fade-up" mode="out-in">
              <div :key="currentTestimonial" class="space-y-8">
                <p class="text-gray-800 text-xl lg:text-2xl leading-relaxed font-normal">
                  {{ testimonials[currentTestimonial].quote }}
                </p>

                <div class="pt-4">
                  <h3 class="text-gray-900 text-2xl font-bold mb-1">
                    {{ testimonials[currentTestimonial].name }}
                  </h3>
                  <p class="text-gray-600 text-lg">
                    {{ testimonials[currentTestimonial].position }}
                  </p>
                </div>
              </div>
            </transition>
   
          </div>
        </div>
        <div class="border-t border-gray-200 bg-gray-50/50">
          <div class="container mx-auto px-12 py-8">
            <div class="flex items-center justify-between flex-wrap gap-8">
              <div class="opacity-40 hover:opacity-100 transition-opacity duration-300 grayscale hover:grayscale-0">
                <svg class="h-8" viewBox="0 0 100 40" fill="currentColor">
                  <text x="10" y="25" font-family="Arial, sans-serif" font-size="20" font-weight="bold" fill="#666">jQuery</text>
                </svg>
              </div>
              <div class="opacity-40 hover:opacity-100 transition-opacity duration-300 grayscale hover:grayscale-0">
                <svg class="h-8" viewBox="0 0 100 40" fill="currentColor">
                  <text x="10" y="25" font-family="Arial, sans-serif" font-size="20" font-weight="bold" fill="#666">GitHub</text>
                </svg>
              </div>
              <div class="opacity-40 hover:opacity-100 transition-opacity duration-300 grayscale hover:grayscale-0">
                <svg class="h-8" viewBox="0 0 100 40" fill="currentColor">
                  <text x="10" y="25" font-family="Arial, sans-serif" font-size="20" font-weight="bold" fill="#666">Portis</text>
                </svg>
              </div>
              <div class="opacity-40 hover:opacity-100 transition-opacity duration-300 grayscale hover:grayscale-0">
                <svg class="h-8" viewBox="0 0 100 40" fill="currentColor">
                  <text x="10" y="25" font-family="Arial, sans-serif" font-size="20" font-weight="bold" fill="#666">envato</text>
                </svg>
              </div>
              <div class="opacity-40 hover:opacity-100 transition-opacity duration-300 grayscale hover:grayscale-0">
                <svg class="h-8" viewBox="0 0 100 40" fill="currentColor">
                  <text x="10" y="25" font-family="Arial, sans-serif" font-size="20" font-weight="bold" fill="#666">daomak</text>
                </svg>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const currentTestimonial = ref(0)
const autoRotateInterval = ref(null)

const testimonials = [
  {
    image: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=600&h=800&fit=crop',
    quote: 'I must explain to you how all this mistaken idea of denouncing pleasure and praising pain was born and I will give you a complete account. 😍',
    name: 'Roe Smith',
    position: 'Director, Growth Marketing'
  },
  {
    image: 'https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?w=600&h=800&fit=crop',
    quote: 'The team\'s dedication and expertise have transformed our business operations. Their innovative solutions exceeded all our expectations. 🚀',
    name: 'Sarah Johnson',
    position: 'CEO, Tech Solutions'
  },
  {
    image: 'https://images.unsplash.com/photo-1560250097-0b93528c311a?w=600&h=800&fit=crop',
    quote: 'Working with this company has been an absolute game-changer. The results speak for themselves and our growth has been phenomenal. 💼',
    name: 'Michael Chen',
    position: 'Founder, StartupX'
  },
  {
    image: 'https://images.unsplash.com/photo-1580489944761-15a19d654956?w=600&h=800&fit=crop',
    quote: 'Outstanding service and remarkable attention to detail. They truly understand what it takes to drive success in today\'s market. ⭐',
    name: 'Emily Rodriguez',
    position: 'VP of Operations, Global Corp'
  }
]

const nextTestimonial = () => {
  if (currentTestimonial.value < testimonials.length - 1) {
    currentTestimonial.value++
    resetAutoRotate()
  }
}

const previousTestimonial = () => {
  if (currentTestimonial.value > 0) {
    currentTestimonial.value--
    resetAutoRotate()
  }
}

const goToTestimonial = (index) => {
  currentTestimonial.value = index
  resetAutoRotate()
}

const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const startAutoRotate = () => {
  autoRotateInterval.value = setInterval(() => {
    currentTestimonial.value = (currentTestimonial.value + 1) % testimonials.length
  }, 5000) // Change every 5 seconds
}

const stopAutoRotate = () => {
  if (autoRotateInterval.value) {
    clearInterval(autoRotateInterval.value)
    autoRotateInterval.value = null
  }
}

const resetAutoRotate = () => {
  stopAutoRotate()
  startAutoRotate()
}

onMounted(() => {
  startAutoRotate()
})

onUnmounted(() => {
  stopAutoRotate()
})
</script>

<style scoped>
/* Fade and slide up animation for text */
.fade-up-enter-active,
.fade-up-leave-active {
  transition: all 0.5s ease;
}

.fade-up-enter-from {
  opacity: 0;
  transform: translateY(20px);
}

.fade-up-leave-to {
  opacity: 0;
  transform: translateY(-20px);
}

/* Fade and slide for image */
.fade-slide-enter-active,
.fade-slide-leave-active {
  transition: all 0.6s ease;
}

.fade-slide-enter-from {
  opacity: 0;
  transform: scale(0.95);
}

.fade-slide-leave-to {
  opacity: 0;
  transform: scale(1.05);
}
</style>