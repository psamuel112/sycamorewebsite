<template>
  <nav 
    class="fixed left-1/2 transform -translate-x-1/2 z-50 transition-all duration-500 ease-out w-full px-4"
    :class="isVisible ? 'top-4 sm:top-8' : '-top-32'"
  >
    <div class="relative max-w-fit mx-auto">
      <!-- Desktop Navigation -->
      <div class="hidden md:block">
        <div class="bg-gradient-to-r from-gray-800/90 via-gray-900/95 to-gray-800/90 backdrop-blur-xl rounded-full px-2 py-2 shadow-2xl border border-gray-700/50">
          <div class="flex items-center gap-1 relative">
            <!-- Active Background Slider -->
            <div 
              class="absolute h-[calc(100%-8px)] bg-white rounded-full transition-all duration-500 ease-out shadow-lg"
              :style="{
                left: `${activeTabPosition.left}px`,
                width: `${activeTabPosition.width}px`,
                top: '4px'
              }"
            ></div>

            <!-- Hover Background (shows on hover) -->
            <div 
              v-if="hoverTab !== null && hoverTab !== activeTab"
              class="absolute h-[calc(100%-8px)] bg-white/20 rounded-full transition-all duration-300 ease-out"
              :style="{
                left: `${hoverTabPosition.left}px`,
                width: `${hoverTabPosition.width}px`,
                top: '4px'
              }"
            ></div>

            <!-- Navigation Items -->
            <button
              v-for="(item, index) in navItems"
              :key="item.id"
              :ref="el => { if (el) itemRefs[index] = el }"
              @click="setActiveTab(index)"
              @mouseenter="setHoverTab(index)"
              @mouseleave="clearHoverTab"
              class="relative px-6 lg:px-8 py-3 rounded-full font-medium text-sm lg:text-base transition-all duration-300 whitespace-nowrap z-10 select-none cursor-pointer"
              :class="activeTab === index 
                ? 'text-gray-900' 
                : 'text-gray-300 hover:text-white'"
            >
              {{ item.label }}
            </button>
          </div>
        </div>

        <!-- Decorative glow effect -->
        <div class="absolute inset-0 bg-gradient-to-r from-emerald-500/20 via-blue-500/20 to-purple-500/20 rounded-full blur-xl opacity-50 -z-10 animate-pulse-slow"></div>
      </div>

      <!-- Mobile Navigation -->
      <div class="md:hidden">
        <!-- Mobile Menu Button -->
        <div class="bg-gradient-to-r from-gray-800/90 via-gray-900/95 to-gray-800/90 backdrop-blur-xl rounded-full px-4 py-3 shadow-2xl border border-gray-700/50 flex items-center justify-between">
          <span class="text-white font-medium text-base">
            {{ navItems[activeTab].label }}
          </span>
          <button 
            @click="mobileMenuOpen = !mobileMenuOpen"
            class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center hover:bg-white/20 transition-colors"
            :aria-label="mobileMenuOpen ? 'Close menu' : 'Open menu'"
          >
            <svg 
              class="w-5 h-5 text-white transition-transform duration-300"
              :class="{ 'rotate-180': mobileMenuOpen }"
              fill="none" 
              stroke="currentColor" 
              viewBox="0 0 24 24"
            >
              <path 
                v-if="!mobileMenuOpen"
                stroke-linecap="round" 
                stroke-linejoin="round" 
                stroke-width="2" 
                d="M4 6h16M4 12h16M4 18h16"
              ></path>
              <path 
                v-else
                stroke-linecap="round" 
                stroke-linejoin="round" 
                stroke-width="2" 
                d="M6 18L18 6M6 6l12 12"
              ></path>
            </svg>
          </button>
        </div>

        <!-- Mobile Dropdown Menu -->
        <transition name="mobile-menu">
          <div 
            v-if="mobileMenuOpen"
            class="absolute top-full left-0 right-0 mt-2 bg-gradient-to-r from-gray-800/95 via-gray-900/98 to-gray-800/95 backdrop-blur-xl rounded-3xl shadow-2xl border border-gray-700/50 overflow-hidden"
          >
            <button
              v-for="(item, index) in navItems"
              :key="item.id"
              @click="setActiveTabMobile(index)"
              class="w-full px-6 py-4 text-left font-medium text-base transition-all duration-300 border-b border-gray-700/30 last:border-b-0"
              :class="activeTab === index 
                ? 'text-white bg-white/10' 
                : 'text-gray-300 hover:text-white hover:bg-white/5'"
            >
              <span class="flex items-center justify-between">
                {{ item.label }}
                <svg 
                  v-if="activeTab === index"
                  class="w-5 h-5 text-emerald-400" 
                  fill="none" 
                  stroke="currentColor" 
                  viewBox="0 0 24 24"
                >
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
                </svg>
              </span>
            </button>
          </div>
        </transition>

        <!-- Decorative glow effect for mobile -->
        <div class="absolute inset-0 bg-gradient-to-r from-emerald-500/20 via-blue-500/20 to-purple-500/20 rounded-full blur-xl opacity-50 -z-10 animate-pulse-slow"></div>
      </div>
    </div>
  </nav>

  <!-- Mobile Menu Backdrop -->
  <transition name="backdrop">
    <div 
      v-if="mobileMenuOpen"
      @click="mobileMenuOpen = false"
      class="fixed inset-0 bg-black/50 backdrop-blur-sm z-40 md:hidden"
    ></div>
  </transition>
</template>

<script setup>
import { ref, onMounted, onUnmounted, nextTick } from 'vue'

const navItems = [
  { id: 'Home', label: 'Home' },
  { id: 'About', label: 'About' },
  { id: 'Benefit', label: 'Benefits' },
  { id: 'Testimonials', label: 'Testimonials' }
]

const activeTab = ref(1) 
const hoverTab = ref(null)
const itemRefs = ref([])
const activeTabPosition = ref({ left: 0, width: 0 })
const hoverTabPosition = ref({ left: 0, width: 0 })
const mobileMenuOpen = ref(false)


const isVisible = ref(true)
const lastScrollY = ref(0)
const scrollThreshold = 10 

const updateActiveTabPosition = () => {
  nextTick(() => {
    const activeElement = itemRefs.value[activeTab.value]
    if (activeElement) {
      const rect = activeElement.getBoundingClientRect()
      const parentRect = activeElement.parentElement.getBoundingClientRect()
      
      activeTabPosition.value = {
        left: rect.left - parentRect.left,
        width: rect.width
      }
    }
  })
}

const updateHoverTabPosition = (index) => {
  nextTick(() => {
    const hoverElement = itemRefs.value[index]
    if (hoverElement) {
      const rect = hoverElement.getBoundingClientRect()
      const parentRect = hoverElement.parentElement.getBoundingClientRect()
      
      hoverTabPosition.value = {
        left: rect.left - parentRect.left,
        width: rect.width
      }
    }
  })
}

const setActiveTab = (index) => {
  activeTab.value = index
  updateActiveTabPosition()

  // Smooth scroll to section
  const sectionId = navItems[index].id
  const section = document.getElementById(sectionId)
  if (section) {
    section.scrollIntoView({ behavior: 'smooth', block: 'start' })
  }

  console.log(`Navigating to: ${navItems[index].label}`)
}

const setActiveTabMobile = (index) => {
  activeTab.value = index
  mobileMenuOpen.value = false

  // Smooth scroll to section
  const sectionId = navItems[index].id
  const section = document.getElementById(sectionId)
  if (section) {
    section.scrollIntoView({ behavior: 'smooth', block: 'start' })
  }

  console.log(`Navigating to: ${navItems[index].label}`)
}


const setHoverTab = (index) => {
  hoverTab.value = index
  updateHoverTabPosition(index)
}

const clearHoverTab = () => {
  hoverTab.value = null
}

const handleScroll = () => {
  const currentScrollY = window.scrollY

  if (currentScrollY < 50) {
    isVisible.value = true
    lastScrollY.value = currentScrollY
    return
  }
  const scrollDifference = Math.abs(currentScrollY - lastScrollY.value)
  
  if (scrollDifference > scrollThreshold) {
    if (currentScrollY > lastScrollY.value) {
      isVisible.value = false
      mobileMenuOpen.value = false 
    } else {
      isVisible.value = true
    }
    lastScrollY.value = currentScrollY
  }
}

onMounted(() => {
  updateActiveTabPosition()
  lastScrollY.value = window.scrollY
  
  window.addEventListener('scroll', handleScroll, { passive: true })
  
  const handleResize = () => {
    updateActiveTabPosition()
    if (hoverTab.value !== null) {
      updateHoverTabPosition(hoverTab.value)
    }
  }
  
  window.addEventListener('resize', handleResize)
  
  onUnmounted(() => {
    window.removeEventListener('scroll', handleScroll)
    window.removeEventListener('resize', handleResize)
  })
})
</script>

<style scoped>
/* Smooth animations */
button {
  -webkit-tap-highlight-color: transparent;
  user-select: none;
}

/* Custom pulse animation for glow */
@keyframes pulse-slow {
  0%, 100% {
    opacity: 0.5;
  }
  50% {
    opacity: 0.3;
  }
}

.animate-pulse-slow {
  animation: pulse-slow 4s ease-in-out infinite;
}

/* Smooth text color transition */
button {
  transition: color 0.3s ease, transform 0.2s ease;
}

button:active {
  transform: scale(0.98);
}

/* Mobile menu transitions */
.mobile-menu-enter-active,
.mobile-menu-leave-active {
  transition: all 0.3s ease;
}

.mobile-menu-enter-from {
  opacity: 0;
  transform: translateY(-10px) scale(0.95);
}

.mobile-menu-leave-to {
  opacity: 0;
  transform: translateY(-10px) scale(0.95);
}

/* Backdrop transitions */
.backdrop-enter-active,
.backdrop-leave-active {
  transition: opacity 0.3s ease;
}

.backdrop-enter-from,
.backdrop-leave-to {
  opacity: 0;
}
</style>