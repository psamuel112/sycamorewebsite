<template>
  <div class="min-h-screen bg-gradient-to-br from-gray-100 to-gray-200 py-20 px-4">
    <div class="container mx-auto max-w-7xl">
      <!-- Section Header -->
      <div class="mb-16">
        <h3 class="text-emerald-500 font-bold tracking-wider text-sm uppercase mb-4">
          BLOG POST
        </h3>
        <h1 class="text-5xl lg:text-6xl font-black text-gray-900">
          Latest Articles
        </h1>
      </div>

      <!-- Articles Grid -->
      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
        <!-- Article Card 1 - White Background -->
        <article class="bg-white rounded-[2rem] p-8 shadow-lg hover:shadow-2xl transition-all duration-300 flex flex-col justify-between">
          <div>
            <div class="mb-6">
              <span class="text-emerald-500 font-bold text-sm uppercase tracking-wide">
                INVESTMENTS
              </span>
            </div>

            <h2 class="text-2xl lg:text-3xl font-black text-gray-900 mb-6 leading-tight">
              We always try to discover success startup business
            </h2>

            <p class="text-gray-600 text-base leading-relaxed mb-8">
              Because those who do not know how to pursue pleasure rationally encounter consequences that are extremely painful nor again is there anyone.
            </p>
          </div>

          <div class="flex items-center justify-between pt-6 border-t border-gray-100">
            <div class="flex items-center gap-3">
              <img 
                src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=100&h=100&fit=crop" 
                alt="Adon Neo"
                class="w-12 h-12 rounded-full object-cover ring-2 ring-emerald-100"
              />
              <span class="font-semibold text-gray-900">Adon Neo</span>
            </div>
            <span class="text-gray-400 text-sm">22 Mar, 2023</span>
          </div>
        </article>

        <!-- Article Card 2 - Image Background with Overlay -->
        <article class="relative rounded-[2rem] overflow-hidden shadow-lg hover:shadow-2xl transition-all duration-300 min-h-[500px] group cursor-pointer">
          <!-- Background Image -->
          <img 
            src="https://images.unsplash.com/photo-1554224155-6726b3ff858f?w=800&h=1000&fit=crop" 
            alt="Integration workspace"
            class="absolute inset-0 w-full h-full object-cover group-hover:scale-110 transition-transform duration-700"
          />
          
          <!-- Gradient Overlay -->
          <div class="absolute inset-0 bg-gradient-to-b from-teal-700/80 via-teal-800/85 to-teal-900/95"></div>

          <!-- Content -->
          <div class="relative h-full flex flex-col justify-between p-8 text-white">
            <div>
              <div class="mb-6">
                <span class="font-bold text-sm uppercase tracking-wide text-white/90">
                  INTEGRATION
                </span>
              </div>

              <h2 class="text-2xl lg:text-3xl font-black mb-6 leading-tight">
                Seamless integration with Salesforce & HubSpot
              </h2>
            </div>

            <div class="flex items-center justify-between pt-6 border-t border-white/20">
              <div class="flex items-center gap-3">
                <img 
                  src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=100&h=100&fit=crop" 
                  alt="Henrey Nion"
                  class="w-12 h-12 rounded-full object-cover ring-2 ring-white/30"
                />
                <span class="font-semibold">Henrey Nion</span>
              </div>
              <span class="text-white/80 text-sm">30 Apr, 2023</span>
            </div>
          </div>
        </article>

        <!-- Article Card 3 - Light Green Background -->
        <article class="bg-gradient-to-br from-emerald-200 to-green-300 rounded-[2rem] p-8 shadow-lg hover:shadow-2xl transition-all duration-300 flex flex-col justify-between">
          <div>
            <div class="mb-6">
              <span class="font-bold text-sm uppercase tracking-wide text-gray-900">
                INTEGRATION
              </span>
            </div>

            <h2 class="text-2xl lg:text-3xl font-black text-gray-900 mb-6 leading-tight">
              Convenient way to find financial advisors in your business area
            </h2>
          </div>

          <div class="flex items-center justify-between pt-6 border-t border-gray-900/10">
            <div class="flex items-center gap-3">
              <img 
                src="https://images.unsplash.com/photo-1438761681033-6461ffad8d80?w=100&h=100&fit=crop" 
                alt="Mordana Loreo"
                class="w-12 h-12 rounded-full object-cover ring-2 ring-emerald-400"
              />
              <span class="font-semibold text-gray-900">Mordana Loreo</span>
            </div>
            <span class="text-emerald-600 text-sm font-medium">8 Aug, 2023</span>
          </div>
        </article>
      </div>

  
    </div>
  </div>
</template>

<script setup>
const articles = [
  {
    category: 'INVESTMENTS',
    title: 'We always try to discover success startup business',
    excerpt: 'Because those who do not know how to pursue pleasure rationally encounter consequences that are extremely painful nor again is there anyone.',
    author: 'Adon Neo',
    authorImage: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=100&h=100&fit=crop',
    date: '22 Mar, 2023',
    type: 'standard'
  },
  {
    category: 'INTEGRATION',
    title: 'Seamless integration with Salesforce & HubSpot',
    author: 'Henrey Nion',
    authorImage: 'https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=100&h=100&fit=crop',
    date: '30 Apr, 2023',
    backgroundImage: 'https://images.unsplash.com/photo-1554224155-6726b3ff858f?w=800&h=1000&fit=crop',
    type: 'featured'
  },
  {
    category: 'INTEGRATION',
    title: 'Convenient way to find financial advisors in your business area',
    author: 'Mordana Loreo',
    authorImage: 'https://images.unsplash.com/photo-1438761681033-6461ffad8d80?w=100&h=100&fit=crop',
    date: '8 Aug, 2023',
    type: 'highlighted'
  }
]
</script>

<style scoped>
/* Additional custom styles if needed */
</style>