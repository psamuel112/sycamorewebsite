<template>
  <div
    class="flex flex-col h-full bg-gray-100 rounded-3xl p-8 sm:p-10 hover:shadow-lg transition-shadow duration-300 group"
  >
    <!-- Icon -->
    <div class="mb-8">
      <div class="w-12 h-12 rounded-lg bg- flex items-center justify-center">
        <img
        loading="lazy"
         :src="icon"
          class="w-12 h-12 text-gray-700 group-hover:text-white transition-colors duration-300"
        />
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
    <div class="flex justify-between items-center gap-4 pt-4">
      <a
        :href="link"
        class="font-semibold text-sm sm:text-base text-gray-900 transition-colors duration-300 group-hover:text-[#20c997]"
      >
        Learn more
      </a>
      <div class="w-10 h-10 rounded-full flex items-center justify-center bg-gray-300 transition-all duration-300 group-hover:bg-[#20c997]">
        <svg
          class="w-5 h-5 text-gray-700 transition-transform duration-300 group-hover:text-white group-hover:-rotate-45"
          fill="none"
          stroke="currentColor"
          viewBox="0 0 24 24"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M13 7l5 5m0 0l-5 5m5-5H6"
          />
        </svg>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
interface Props {
  title: string
  description: string
  icon: any
  link?: string
}

const props = withDefaults(defineProps<Props>(), {
  link: '#'
})
</script>
