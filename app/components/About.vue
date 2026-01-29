<template>
  <section class="w-full py-16 sm:py-20 lg:py-24 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div
        ref="container"
        class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 sm:gap-8 lg:gap-10"
      >
        <BenefitCard
          v-for="(card, i) in cards"
          :key="card.title"
          :title="card.title"
          :description="card.description"
          :icon="card.icon"
          :variant="card.variant"
          link="#"
          class="card"
          :style="{ animationDelay: `${i * 0.15}s` }"
        />
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted, defineComponent } from 'vue'
import BenefitCard from './AboutCard.vue'
import About1 from '../assets/svg/about1.svg'
import About2 from '../assets/svg/about2.svg'
import About3 from '../assets/svg/about3.svg'
const container = ref<HTMLElement | null>(null)

onMounted(() => {
  if (!container.value) return
  const observer = new IntersectionObserver(
    (entries) => {
      const entry = entries[0]
      if (entry?.isIntersecting) {
        container.value!.classList.add('show')
        observer.disconnect()
      }
    },
    { threshold: 0.2 }
  )
  observer.observe(container.value)
})

// Icon components
const CpuIcon = defineComponent({
  template: `
    <svg viewBox="0 0 24 24" fill="currentColor">
      <path d="M10 6V4h4v2h3v3h2v4h-2v3h-3v2h-4v-2H7v-3H5v-4h2V6h3z"/>
      <path d="M8 8h8v8H8z" fill="white" opacity="0.3"/>
    </svg>
  `
})

const PenToolIcon = defineComponent({
  template: `
    <svg viewBox="0 0 24 24" fill="currentColor">
      <circle cx="12" cy="12" r="8"/>
      <path d="M12 6v12M6 12h12" stroke="white" stroke-width="1.5" fill="none"/>
    </svg>
  `
})

const BookmarkIcon = defineComponent({
  template: `
    <svg viewBox="0 0 24 24" fill="currentColor">
      <path d="M5 2h14c1.1 0 2 .9 2 2v18l-9-4-9 4V4c0-1.1.9-2 2-2z"/>
    </svg>
  `
})

// Cards data
type Card = {
  title: string
  description: string
  icon?: unknown
  variant?: 'default' | 'green' | 'purple'
}

const cards: Card[] = [
  {
    title: 'Used advanced technologies',
    description:
      'I must explain to you how all this mistaken. Idea of main denouncing pleasure and praising pain was born',
    icon: About1,
    variant: 'default'
  },
  {
    title: 'Clean design & Typography',
    description:
      'I must explain to you how all this mistaken. Idea of main denouncing pleasure and praising pain was born',
    icon: About2,
    variant: 'default'
  },
  {
    title: 'Best customer support',
    description:
      'I must explain to you how all this mistaken. Idea of main denouncing pleasure and praising pain was born',
    icon: About3,
    variant: 'default'
  }
]
</script>

<style scoped>
.card {
  opacity: 0;
  transform: translateY(40px);
}

.show .card {
  animation: fadeUp 0.7s ease-out forwards;
}

@keyframes fadeUp {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
