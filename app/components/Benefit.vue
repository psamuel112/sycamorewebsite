<template>
  <section class="w-full py-16 lg:py-24 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Header -->
      <div class="text-center mb-12 lg:mb-20 ">
        <p class="text-lime-500 font-semibold text-sm lg:text-base uppercase tracking-wider">Benefits</p>
        <h2 class="text-4xl sm:text-5xl lg:text-6xl font-bold text-black mt-4 leading-tight">
          Most useful features<br />You must need
        </h2>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 lg:gap-12 items-start">
        
       
        <div class="relative">
          <div class="overflow-hidden rounded-3xl bg-gray-100 aspect-square">
            <img 
            loading="lazy"
              :src="features[activeFeature]?.image" 
              :alt="features[activeFeature]?.title"
              class="w-full h-full object-cover transition-opacity duration-500"
            />
          </div>
        </div>

        <!-- Feature List -->
        <div class="space-y-4">
          <div
            v-for="(feature, index) in features"
            :key="index"
            class="border-b border-gray-200 last:border-b-0 animate-on-view"
          >
            <button
              @click="activeFeature = index"
              class="w-full py-5 flex items-center justify-between group hover:text-lime-500 transition-colors"
            >
              <h3 class="text-lg lg:text-xl font-bold text-black text-left group-hover:text-lime-500 transition-colors">
                {{ feature.title }}
              </h3>
              <div class="flex-shrink-0 ml-4">
                <span
                  v-if="activeFeature === index"
                  class="text-2xl text-lime-500"
                >×</span>
                <span
                  v-else
                  class="text-2xl text-gray-400 group-hover:text-lime-500 transition-colors"
                >+</span>
              </div>
            </button>

            <!-- Accordion Content -->
            <div
              v-if="activeFeature === index"
              class="pb-5 pr-4"
            >
              <p class="text-gray-600 leading-relaxed">
                {{ feature.description }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted, watch } from 'vue'

interface Feature {
  title: string
  description: string
  image: string
}

const features = ref<Feature[]>([
  {
    title: 'Financial advisor program',
    description: 'We use as filler text for layouts, non-readability is of great before importance but because those who do not know how to pursue pleasure rationally encounter consequences.',
    image: 'https://images.unsplash.com/photo-1552664730-d307ca884978?w=600&h=600&fit=crop'
  },
  {
    title: 'Business growth',
    description: 'Accelerate your business growth with our comprehensive tools and strategies. We provide insights and analytics to help you make better decisions.',
    image: 'https://images.unsplash.com/photo-1580489944761-15a19d654956?w=600&h=800&fit=crop'
  },
  {
    title: 'Marketing plan',
    description: 'Create and execute powerful marketing campaigns. Our platform helps you reach your target audience effectively and measure results in real-time.',
    image: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=600&h=800&fit=crop'
  },
  {
    title: 'Ethical finance guide',
    description: 'Learn the principles of ethical finance and sustainable investing. Make decisions that align with your values while achieving financial goals.',
    image: 'https://images.unsplash.com/photo-1552664730-d307ca884978?w=600&h=600&fit=crop'
  }
])

const activeFeature = ref(0)
let autoScrollInterval: ReturnType<typeof setInterval> | null = null

const startAutoScroll = () => {
  autoScrollInterval = setInterval(() => {
    activeFeature.value = (activeFeature.value + 1) % features.value.length
  }, 5000)
}

const stopAutoScroll = () => {
  if (autoScrollInterval) {
    clearInterval(autoScrollInterval)
    autoScrollInterval = null
  }
}

const resetAutoScroll = () => {
  stopAutoScroll()
  startAutoScroll()
}

onMounted(() => {
  startAutoScroll()
  startAnimationObserver()
})

onUnmounted(() => {
  stopAutoScroll()
  if (observer) observer.disconnect()
})

watch(() => activeFeature.value, () => {
  resetAutoScroll()
})

// ----------------------
// Animate from bottom on view
// ----------------------
let observer: IntersectionObserver | null = null

const startAnimationObserver = () => {
  const elements = document.querySelectorAll('.animate-on-view')
  observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('opacity-100', 'translate-y-0')
        entry.target.classList.remove('opacity-0', 'translate-y-8')
        observer?.unobserve(entry.target)
      }
    })
  }, { threshold: 0.2 })
  elements.forEach(el => observer?.observe(el))
}
</script>

<style scoped>
.animate-on-view {
  opacity: 0;
  transform: translateY(32px);
  transition: all 0.7s ease-out;
}
.opacity-100 {
  opacity: 1;
}
.translate-y-0 {
  transform: translateY(0);
}
.translate-y-8 {
  transform: translateY(32px);
}
</style>
