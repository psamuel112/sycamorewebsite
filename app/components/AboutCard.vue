<template>
  <div class="flex flex-col h-full bg-gray-100 rounded-3xl p-8 sm:p-10 hover:shadow-lg transition-shadow duration-300">
    <!-- Icon -->
    <div class="mb-8">
      <div :class="['w-16 h-16 rounded-lg flex items-center justify-center', iconBgColor]">
        <component :is="icon" :class="['w-8 h-8', iconColor]" />
      </div>
    </div>

    <!-- Title -->
    <h3 class="text-xl sm:text-2xl font-bold text-gray-900 mb-4">
      {{ title }}
    </h3>

    <!-- Description -->
    <p class="text-gray-600 text-sm sm:text-base leading-relaxed mb-8 flex-grow">
      {{ description }}
    </p>

    <!-- Learn More Link -->
    <div class="flex items-center gap-4 pt-4">
      <a :href="link" :class="['font-semibold text-sm sm:text-base transition-colors', linkColor]">
        Learn more
      </a>
      <div :class="['w-10 h-10 rounded-full flex items-center justify-center transition-colors', buttonBgColor]">
        <svg class="w-5 h-5" :class="buttonIconColor" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7l5 5m0 0l-5 5m5-5H6" />
        </svg>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

interface Props {
  title: string
  description: string
  icon: any
  variant?: 'default' | 'green' | 'purple'
  link?: string
}

const props = withDefaults(defineProps<Props>(), {
  variant: 'default',
  link: '#'
})

const iconBgColor = computed(() => {
  const colors = {
    default: 'bg-teal-100',
    green: 'bg-green-100',
    purple: 'bg-purple-100'
  }
  return colors[props.variant] || colors.default
})

const iconColor = computed(() => {
  const colors = {
    default: 'text-teal-600',
    green: 'text-green-600',
    purple: 'text-purple-600'
  }
  return colors[props.variant] || colors.default
})

const linkColor = computed(() => {
  const colors = {
    default: 'text-gray-900 hover:text-teal-600',
    green: 'text-green-500 hover:text-green-600',
    purple: 'text-gray-900 hover:text-purple-600'
  }
  return colors[props.variant] || colors.default
})

const buttonBgColor = computed(() => {
  const colors = {
    default: 'bg-gray-300 hover:bg-gray-400',
    green: 'bg-green-500 hover:bg-green-600',
    purple: 'bg-gray-300 hover:bg-gray-400'
  }
  return colors[props.variant] || colors.default
})

const buttonIconColor = computed(() => {
  const colors = {
    default: 'text-gray-700',
    green: 'text-white',
    purple: 'text-gray-700'
  }
  return colors[props.variant] || colors.default
})
</script>
