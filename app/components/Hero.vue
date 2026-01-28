<template>
  <section class="w-full bg-slate-900 overflow-hidden min-h-screen flex items-center">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 w-full">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-8 items-center">

        <!-- LEFT CONTENT -->
        <div class="flex flex-col justify-center space-y-8">
          <div class="space-y-6">
            <h1
              class="text-4xl sm:text-5xl lg:text-6xl font-bold text-white leading-tight animate-fade-up animate-delay-1"
            >
              Financial Security Made
              <span class="text-lime-400">Unbeatable</span>
            </h1>

            <p
              class="text-base sm:text-lg text-gray-300 max-w-md leading-relaxed animate-fade-up animate-delay-2"
            >
              Staco is the dedicated platform for human management that helps to grow your startup business quickly
            </p>
          </div>

          <div class="flex items-center gap-4 pt-4 animate-fade-up animate-delay-3">
            <button
              class="px-8 py-3 sm:px-10 sm:py-4 bg-lime-400 text-slate-900 font-semibold rounded-full hover:bg-lime-300 transition-colors text-sm sm:text-base"
            >
              Get Start For Free
            </button>

            <button
              class="flex items-center gap-2 text-white hover:text-lime-400 transition-colors font-medium text-sm sm:text-base group"
            >
              Let's talk
              <svg
                class="w-5 h-5 group-hover:translate-x-1 transition-transform"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M9 5l7 7-7 7"
                />
              </svg>
            </button>
          </div>
        </div>

        <!-- RIGHT IMAGE (STACKS NATURALLY ON MOBILE) -->
        <div class="flex justify-center lg:justify-end animate-fade-up animate-delay-2">
          <div class="relative w-full max-w-md">
            <div class="relative rounded-3xl overflow-hidden bg-slate-800 shadow-2xl">
              <img
                src="https://images.unsplash.com/photo-1552664730-d307ca884978?w=800&h=600&fit=crop"
                alt="Team meeting"
                class="w-full h-auto object-cover aspect-video"
              />

              <button class="absolute inset-0 flex items-center justify-center group">
                <div
                  class="w-16 h-16 rounded-full bg-white flex items-center justify-center shadow-lg group-hover:scale-110 transition-transform"
                >
                  <svg
                    class="w-6 h-6 text-slate-900 ml-1"
                    fill="currentColor"
                    viewBox="0 0 24 24"
                  >
                    <path d="M8 5v14l11-7z" />
                  </svg>
                </div>
              </button>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<style scoped>
@keyframes fade-up {
  from {
    opacity: 0;
    transform: translateY(40px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-up {
  opacity: 0;
  animation: fade-up 0.9s ease-out forwards;
}

.animate-delay-1 {
  animation-delay: 0.1s;
}

.animate-delay-2 {
  animation-delay: 0.25s;
}

.animate-delay-3 {
  animation-delay: 0.4s;
}
</style>
