<template>
  <div class="md:px-12 px-4 py-8">
    <div class="bg-gradient-to-br rounded-[20px] from-slate-800 via-slate-900 to-slate-800 text-white">
      <div class="container mx-auto px-6 lg:px-20 py-16">
        <div class="grid grid-cols-2 md:grid-cols-2 lg:grid-cols-5 gap-12 mb-16"> 
          <div class="col-span-2 lg:col-span-1 mb-2 md:mb-0">
            <div class="flex items-center gap-3 mb-6">
              <div class="w-12 h-12 rounded-full bg-gradient-to-br from-emerald-400 to-emerald-500 flex items-center justify-center shadow-lg">
                <div class="w-10 h-10 rounded-full bg-gradient-to-br from-emerald-300 to-emerald-400"></div>
              </div>
              <h2 class="text-2xl font-bold">Staco</h2>
            </div>
            
            <p class="text-gray-400 text-base leading-relaxed mb-8">
              Staco is the dedicated platform for performance management that helps to grow your startup quickly
            </p>

            <div class="flex items-center gap-3">
              <a href="#" class="w-11 h-11 rounded-full border-2 border-gray-600 hover:border-emerald-400 flex items-center justify-center transition-all duration-300 hover:bg-emerald-400/10" aria-label="Facebook">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/>
                </svg>
              </a>
              <a href="#" class="w-11 h-11 rounded-full border-2 border-gray-600 hover:border-emerald-400 flex items-center justify-center transition-all duration-300 hover:bg-emerald-400/10" aria-label="Twitter">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/>
                </svg>
              </a>
            </div>
          </div>

          <!-- Second column -->
          <div>
            <h3 class="text-white font-bold text-lg mb-6 flex items-center gap-2">PRODUCTS</h3>
            <ul class="space-y-4">
              <li><a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300">HR Management</a></li>
              <li><a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300">Invoice System</a></li>
              <li><a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300">Email Marketing</a></li>
              <li><a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300">Web Services</a></li>
              <li><a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300">Digital Marketing</a></li>
            </ul>
          </div>

          <!-- Third column -->
          <div>
            <h3 class="text-white font-bold text-lg mb-6 flex items-center gap-2">WHY CHOOSE </h3>
            <ul class="space-y-4">
              <li><a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300">Customers</a></li>
              <li><a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300">Why Staco ?</a></li>
              <li><a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300">Book a demo</a></li>
            </ul>
          </div>

          <!-- Fourth column -->
          <div>
            <h3 class="text-white font-bold text-lg mb-6 flex items-center gap-2">RESOURCES </h3>
            <ul class="space-y-4">
              <li><a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300">Latest Blog</a></li>
              <li><a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300">Supports</a></li>
              <li><a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300">Knowledgebase</a></li>
              <li><a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300">FAQs</a></li>
            </ul>
          </div>

          <!-- Fifth column -->
          <div>
            <h3 class="text-white font-bold text-lg mb-6 flex items-center gap-2">COMPANY</h3>
            <ul class="space-y-4">
              <li><a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300">About</a></li>
              <li><a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300">What we do</a></li>
              <li><a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300">Contact us</a></li>
              <li><a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300">Careers</a></li>
            </ul>
          </div>
        </div>

        <!-- Footer Bottom -->
        <div class="pt-8 border-t border-gray-700 mt-12">
          <div class="flex flex-col md:flex-row justify-between items-center gap-4">
            <p class="text-gray-400 text-sm">2023 Staco. All rights reserved.</p>
            <div class="flex items-center gap-8">
              <a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300 text-sm">Terms and conditions</a>
              <a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300 text-sm">Cookies</a>
              <a href="#" class="text-gray-400 hover:text-emerald-400 transition-colors duration-300 text-sm">Privacy policy</a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>