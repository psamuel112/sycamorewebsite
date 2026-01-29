<template>
  <section class="w-full bg-[#1F2334] overflow-hidden min-h-screen flex items-center">
       <img class="absolute top-[-32px] hidden md:block right-[22.2%] h-[40%]" src="data:image/svg+xml,%3csvg%20width='299'%20height='353'%20viewBox='0%200%20299%20353'%20fill='none'%20xmlns='http://www.w3.org/2000/svg'%3e%3cpath%20d='M82.8994%20299.957C1.6656%20202.325%20-35.6931%20344.357%2074.3868%20347.838C184.467%20351.319%20385.434%20265.915%20246.722%200.984375'%20stroke='%23B2EDA1'%20stroke-width='10'%20stroke-miterlimit='10'/%3e%3c/svg%3e" alt="" loading="lazy">
        <img class="absolute bottom-[3px] hidden md:block right-[31%] h-[70%]" src="data:image/svg+xml,%3csvg%20width='275'%20height='605'%20viewBox='0%200%20275%20605'%20fill='none'%20xmlns='http://www.w3.org/2000/svg'%3e%3cpath%20d='M1.71289%20599.989C1.71289%20599.989%20468.069%20436.813%20169.913%202.97119'%20stroke='%23B2EDA1'%20stroke-width='10'%20stroke-miterlimit='10'/%3e%3c/svg%3e" alt="img" loading="lazy">

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-20 w-full">
      <div class="grid grid-cols-1 md:grid-cols-2 gap-12 lg:gap-8 items-center">

        <!-- LEFT CONTENT -->
        <div class="flex flex-col  justify-center space-y-8">
          <div class="space-y-6">
            <h1
              class="text-4xl  md:text-5xl lg:text-[60px] font-[700] text-white leading-[2] animate-fade-up animate-delay-1"
            >
              Financial Security Made
              <span class="text-[#B2EDA1]">Unbeatable</span>
          </h1>

            <p
              class="text-base sm:text-lg text-gray-300 max-w-md leading-relaxed animate-fade-up animate-delay-2"
            >
              Staco is the dedicated platform for human management that helps to grow your startup business quickly
            </p>
          </div>

          <div class="flex items-center gap-4 pt-4 animate-fade-up animate-delay-3">
            <button
              class="px-8 py-3 sm:px-10 sm:py-4 bg-[#B2EDA1] text-slate-900 font-semibold rounded-full hover:bg-lime-300 transition-colors text-sm sm:text-base"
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
              loading="lazy"
                src="https://images.unsplash.com/photo-1552664730-d307ca884978?w=800&h=600&fit=crop"
                alt="Team meeting"
                class="w-full md:h-[400px] h-full object-cover aspect-video"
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
