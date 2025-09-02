<!-- layouts/default.vue -->
<template>
    <div class="min-h-screen bg-[#0F0F0F] text-white">
      <!-- Navbar -->
      <nav class="bg-[#1A1A1A] px-6 py-4">
        <div class="max-w-7xl mx-auto flex items-center justify-between">
          <!-- Logo -->
          <div class="flex items-center">
            <span class="text-2xl font-normal text-white font-['DM_Serif_Display']">
              Ebosetale <span class="bg-gradient-to-r from-[#3B82F6] to-[#B1CDFB] bg-clip-text text-transparent">Sarah</span>
            </span>
          </div>
  
          <!-- Navigation Links -->
          <div class="hidden md:flex items-center space-x-8">
            <NavLink to="/" text="Home" />
            <NavLink to="/about" text="About me" />
            <NavLink to="/projects" text="Projects" />
            <NavLink to="/contact" text="Contact" />
          </div>
  
          <!-- View Resume Button -->
          <div class="hidden md:block">
            <button class="border border-blue-500 text-blue-500 px-4 py-2 rounded-md hover:bg-blue-500 hover:text-white transition-colors font-['Inter']">
              View Resume
            </button>
          </div>
  
          <!-- Mobile Menu Button -->
          <div class="md:hidden">
            <button @click="mobileMenuOpen = !mobileMenuOpen" class="text-white">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
              </svg>
            </button>
          </div>
        </div>
  
        <!-- Mobile Menu -->
        <div v-if="mobileMenuOpen" class="md:hidden mt-4 pb-4">
          <div class="flex flex-col space-y-4">
            <NavLink to="/" text="Home" />
            <NavLink to="/about" text="About me" />
            <NavLink to="/projects" text="Projects" />
            <NavLink to="/contact" text="Contact" />
            <button class="border border-blue-500 text-blue-500 px-4 py-2 rounded-md hover:bg-blue-500 hover:text-white transition-colors font-['Inter'] w-fit">
              View Resume
            </button>
          </div>
        </div>
      </nav>
  
      <!-- Main Content -->
      <main>
        <slot />
      </main>
  
      <!-- Footer -->
      <footer class="bg-[#1A1A1A] px-6 py-8 mt-16">
        <div class="max-w-7xl mx-auto flex flex-col md:flex-row items-center justify-between">
          <!-- Copyright -->
          <div class="flex items-center mb-4 md:mb-0">
            <span class="text-sm text-gray-400 font-['Inter']">© Ebosetale Sarah 2025</span>
          </div>
  
          <!-- Social Links -->
          <div class="flex items-center space-x-6">
            <a href="#" class="text-gray-400 hover:text-white transition-colors">
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/>
              </svg>
            </a>
            <a href="#" class="text-gray-400 hover:text-white transition-colors">
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/>
              </svg>
            </a>
            <a href="#" class="text-gray-400 hover:text-white transition-colors">
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
              </svg>
            </a>
            <a href="#" class="text-gray-400 hover:text-white transition-colors">
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                <path d="M8.987 7.875c0 .97-.303 1.937-.303 1.937s-.303-.967-.303-1.937c0-.97.303-1.875.303-1.875s.303.905.303 1.875zm2.629 0c0 .97-.303 1.937-.303 1.937s-.303-.967-.303-1.937c0-.97.303-1.875.303-1.875s.303.905.303 1.875zm2.629 0c0 .97-.303 1.937-.303 1.937s-.303-.967-.303-1.937c0-.97.303-1.875.303-1.875s.303.905.303 1.875zM24 12c0 6.627-5.373 12-12 12S0 18.627 0 12 5.373 0 12 0s12 5.373 12 12z"/>
              </svg>
            </a>
          </div>
        </div>
      </footer>
    </div>
  </template>
  
  <script setup>
import { ref } from 'vue';
  import NavLink from '~/components/NavLink.vue';
  
  const mobileMenuOpen = ref(false)
  </script>