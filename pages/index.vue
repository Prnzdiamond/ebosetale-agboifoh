<!-- pages/index.vue -->
<template>
    <div>
      <!-- Hero Section -->
      <section class="px-6 py-16 lg:py-24">
        <div class="max-w-7xl mx-auto grid lg:grid-cols-2 gap-12 items-center">
          <!-- Left Content -->
          <div>
            <!-- Badge -->
        
  
            <!-- Name -->
            <h1 class="text-5xl lg:text-6xl font-['DM_Serif_Display'] mb-4">
              Ebosetale <span class="bg-gradient-to-r from-[#3B82F6] to-[#B1CDFB] bg-clip-text text-transparent">Sarah</span>
            </h1>
  
            <!-- Title -->
            <p class="text-xl text-gray-300 mb-6 font-['Inter']">Product Designer</p>
  
            <!-- Description -->
            <p class="text-gray-400 mb-8 font-['Inter'] leading-relaxed">
              I'm a product designer crafting thoughtful, user-centered experiences for web, 
              dashboards, and mobile apps. I love solving complex problems with simple, 
              beautiful design that balances function and form.
            </p>
  
            <!-- Action Buttons -->
            <div class="flex flex-wrap gap-4 mb-8">
              <button class="bg-blue-600 text-white px-6 py-3 rounded-md hover:bg-blue-700 transition-colors font-['Inter']">
                View my work
              </button>
              <button class="border border-gray-600 text-white px-6 py-3 rounded-md hover:bg-gray-800 transition-colors font-['Inter']">
                Hire me
              </button>
            </div>
  
            <!-- Availability Status -->
            <div class="flex items-center gap-2">
              <div class="w-2 h-2 bg-green-500 rounded-full"></div>
              <span class="text-green-500 font-['Inter'] text-sm">Available for freelance projects</span>
            </div>
          </div>
  
          <!-- Right Content - Profile Image -->
          <div class="relative">
            <div class="relative">
                <div class=" absolute inline-flex items-center top-[-25px] left-[-90px] gap-2 bg-blue-600 text-white px-4 py-2 rounded-md mb-6">
              <div class="w-8 h-8 rounded-md flex items-center justify-center">
                <span class="text-2xl font-bold">🎨</span>
              </div>
              <span class="font-['Inter'] text-sm">Creative Designer</span>
            </div>
              <!-- Profile image placeholder -->
              <div class="w-full max-w-md mx-auto aspect-square bg-gradient-to-br from-gray-800 to-gray-900 rounded-2xl overflow-hidden shadow shadow-[#3b82f6]">
                <img 
                  src="/public/assets/images/Screenshot 2025-07-10 143747.png" 
                  alt="Ebosetale Sarah" 
                  class="w-full h-full object-cover"
                />
              </div>
              
              <!-- Floating badges -->
              <div class="absolute -bottom-4 -right-4 bg-white text-gray-900 px-4 py-2 rounded-md shadow-lg">
                <div class="flex items-center gap-2">
                  <span class="text-yellow-500">✨</span>
                  <span class="font-['Inter'] text-sm font-medium">User Centered</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
  
      <!-- Services Section -->
      <section class="px-6 py-16">
        <div class="max-w-7xl mx-auto">
          <div class="text-center mb-16">
            <h2 class="text-4xl lg:text-5xl font-['DM_Serif_Display'] mb-4">
              My <span class="bg-gradient-to-r from-[#3B82F6] to-[#B1CDFB] bg-clip-text text-transparent">Services</span>
            </h2>
            <p class="text-gray-400 font-['Inter'] max-w-2xl mx-auto">
              I design digital experiences that are easy to use, visually engaging, and 
              built with users in mind. Here's how I can support your next project:
            </p>
          </div>
  
          <div class="grid md:grid-cols-3 gap-8">
            <!-- UI/UX Design -->
            <div class="bg-gradient-to-br from-blue-900/50 to-blue-800/30 p-8 rounded-xl border border-blue-800/30">
              <h3 class="text-2xl font-['DM_Serif_Display'] mb-4">UI/UX Design</h3>
              <p class="text-gray-300 font-['Inter'] leading-relaxed">
                End-to-end product design from user flows and wireframes to high-fidelity 
                mockups. I focus on usability, accessibility, and thoughtful interaction.
              </p>
            </div>
  
            <!-- Mobile App Design -->
            <div class="bg-gradient-to-br from-blue-900/50 to-blue-800/30 p-8 rounded-xl border border-blue-800/30">
              <h3 class="text-2xl font-['DM_Serif_Display'] mb-4">Mobile App Design</h3>
              <p class="text-gray-300 font-['Inter'] leading-relaxed">
                From wireframes to polished UI, I design mobile apps that are intuitive, 
                responsive, and user-focused tailored for both iOS and Android
              </p>
            </div>
  
            <!-- Web Design -->
            <div class="bg-gradient-to-br from-blue-900/50 to-blue-800/30 p-8 rounded-xl border border-blue-800/30">
              <h3 class="text-2xl font-['DM_Serif_Display'] mb-4">Web Design</h3>
              <p class="text-gray-300 font-['Inter'] leading-relaxed">
                Clean, modern, and functional websites that communicate clearly and work 
                beautifully across all devices
              </p>
            </div>
          </div>
        </div>
      </section>
  
      <!-- Professional Experience Section -->
      <section class="px-6 py-16">
        <div class="max-w-7xl mx-auto">
          <div class="text-center mb-16">
            <h2 class="text-4xl lg:text-5xl font-['DM_Serif_Display'] mb-4">
              Professional <span class="bg-gradient-to-r from-[#3B82F6] to-[#B1CDFB] bg-clip-text text-transparent">Experience</span>
            </h2>
          </div>
  
          <div class="space-y-8">
            <!-- Sanex -->
            <div class="bg-gradient-to-br from-gray-900/50 to-gray-800/30 p-8 rounded-xl border border-gray-800/30">
              <div class="flex flex-col md:flex-row md:items-center justify-between mb-4">
                <div>
                  <h3 class="text-2xl font-['DM_Serif_Display'] mb-2">Sanex</h3>
                  <p class="text-gray-400 font-['Inter']">Lead Product Designer (Contract)</p>
                </div>
                <div class="text-blue-400 font-['Inter'] text-sm">
                  September 2024 - January 2025
                </div>
              </div>
            </div>
  
            <!-- MedRe -->
            <div class="bg-gradient-to-br from-gray-900/50 to-gray-800/30 p-8 rounded-xl border border-gray-800/30">
              <div class="flex flex-col md:flex-row md:items-center justify-between mb-4">
                <div>
                  <h3 class="text-2xl font-['DM_Serif_Display'] mb-2">MedRe</h3>
                  <p class="text-gray-400 font-['Inter']">Product Designer (Contract)</p>
                </div>
                <div class="text-blue-400 font-['Inter'] text-sm">
                  October 2024 - December 2024
                </div>
              </div>
            </div>
  
            <!-- EcoSteps -->
            <div class="bg-gradient-to-br from-gray-900/50 to-gray-800/30 p-8 rounded-xl border border-gray-800/30">
              <div class="flex flex-col md:flex-row md:items-center justify-between mb-4">
                <div>
                  <h3 class="text-2xl font-['DM_Serif_Display'] mb-2">EcoSteps</h3>
                  <p class="text-gray-400 font-['Inter']">Product Designer</p>
                </div>
                <div class="text-blue-400 font-['Inter'] text-sm">
                  June 2024 - August 2024
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
  
      <!-- About Me Section -->
      <section class="px-6 py-16">
        <div class="max-w-7xl mx-auto grid lg:grid-cols-2 gap-12 items-center">
          <!-- Profile Image -->
          <div class="order-2 lg:order-1">
            <div class="w-full max-w-md mx-auto aspect-square bg-gradient-to-br from-gray-800 to-gray-900 rounded-2xl overflow-hidden">
              <img 
                src="/public/assets/images/Screenshot 2025-07-10 143747.png" 
                alt="Ebosetale Sarah" 
                class="w-full h-full object-cover"
              />
            </div>
          </div>
  
          <!-- Content -->
          <div class="order-1 lg:order-2">
            <h2 class="text-4xl lg:text-5xl font-['DM_Serif_Display'] mb-6">
              About <span class="bg-gradient-to-r from-[#3B82F6] to-[#B1CDFB] bg-clip-text text-transparent">Me</span>
            </h2>
            
            <div class="space-y-4 text-gray-300 font-['Inter'] leading-relaxed mb-8">
              <p>
                I'm Ebosetale Sarah, a product designer with over 2 years of experience 
                passionate about creating digital experiences that are intuitive, 
                functional, and user-centered. I love solving complex problems with 
                clean, thoughtful design whether I'm working on dashboards, mobile 
                apps, or web interfaces.
              </p>
              
              <p>
                My approach combines empathy, clarity, and an obsession with the 
                details that make good design feel effortless. Outside of work, I enjoy 
                exploring no-code tools, reading about self-development, and staying 
                curious about how technology can drive positive change.
              </p>
            </div>
  
            <button class="bg-blue-600 text-white px-6 py-3 rounded-md hover:bg-blue-700 transition-colors font-['Inter']">
              View More
            </button>
          </div>
        </div>
      </section>
  
      <!-- Selected Projects Section -->
      <section class="px-6 py-16">
        <div class="max-w-7xl mx-auto">
          <div class="text-center mb-16">
            <h2 class="text-4xl lg:text-5xl font-['DM_Serif_Display'] mb-4">
              Selected <span class="bg-gradient-to-r from-[#3B82F6] to-[#B1CDFB] bg-clip-text text-transparent">Projects</span>
            </h2>
            <p class="text-gray-400 font-['Inter'] max-w-2xl mx-auto">
              Here are a few projects where I solved real problems through 
              user-centered design, clear thinking, and clean execution
            </p>
          </div>
  
          <div class="grid lg:grid-cols-2 gap-8 mb-12">
            <!-- Travel/Tourism App - Emerging -->
            <div class="bg-gradient-to-br from-gray-900/50 to-gray-800/30 rounded-xl overflow-hidden border border-gray-800/30">
              <!-- Project Image -->
              <div class="bg-gradient-to-br from-blue-600 to-blue-800 p-8 relative">
                <div class="bg-white rounded-lg p-6 shadow-xl">
                  <div class="bg-gray-100 rounded-md h-48 flex items-center justify-center">
                    <span class="text-gray-500 font-['Inter']">Travel Website Preview</span>
                  </div>
                </div>
                <div class="absolute top-4 left-4 bg-blue-500 text-white px-3 py-1 rounded-md text-sm font-['Inter']">
                  UI/UX Case Study
                </div>
              </div>
  
              <!-- Project Content -->
              <div class="p-8">
                <h3 class="text-2xl font-['DM_Serif_Display'] mb-4">Travel/Tourism App - Emerging</h3>
                <p class="text-gray-300 font-['Inter'] leading-relaxed mb-6">
                  Emerging is a user-friendly web app for easily searching and booking 
                  vacation packages, with enhanced search, clear package details, and a 
                  seamless booking flow
                </p>
                <button class="bg-blue-600 text-white px-6 py-3 rounded-md hover:bg-blue-700 transition-colors font-['Inter']">
                  View Case Study
                </button>
              </div>
            </div>
  
            <!-- Sustainability App - EcoSteps -->
            <div class="bg-gradient-to-br from-gray-900/50 to-gray-800/30 rounded-xl overflow-hidden border border-gray-800/30">
              <!-- Project Image -->
              <div class="bg-gradient-to-br from-green-600 to-green-800 p-8 relative">
                <div class="bg-white rounded-lg p-6 shadow-xl flex items-center justify-center">
                  <div class="text-center">
                    <div class="w-16 h-16 bg-green-600 rounded-full mx-auto mb-4 flex items-center justify-center">
                      <span class="text-white text-2xl">🌱</span>
                    </div>
                    <h4 class="text-green-600 font-bold">EcoSteps</h4>
                    <p class="text-gray-600 text-sm">UX Case Study</p>
                  </div>
                </div>
              </div>
  
              <!-- Project Content -->
              <div class="p-8">
                <h3 class="text-2xl font-['DM_Serif_Display'] mb-4">Sustainability App - EcoSteps</h3>
                <p class="text-gray-300 font-['Inter'] leading-relaxed mb-6">
                  EcoSteps helps users track their carbon footprint and build sustainable 
                  habits with personalized tips, resources, and community support.
                </p>
                <button class="bg-blue-600 text-white px-6 py-3 rounded-md hover:bg-blue-700 transition-colors font-['Inter']">
                  View Case Study
                </button>
              </div>
            </div>
          </div>
  
          <!-- View All Projects Button -->
          <div class="text-center">
            <button class="border border-blue-500 text-blue-500 px-8 py-3 rounded-md hover:bg-blue-500 hover:text-white transition-colors font-['Inter']">
              View All Projects
            </button>
          </div>
        </div>
      </section>
  
      <!-- CTA Section -->
      <section class="px-6 py-16">
        <div class="max-w-4xl mx-auto text-center">
          <h2 class="text-4xl lg:text-5xl font-['DM_Serif_Display'] mb-4">
            Let's Work <span class="bg-gradient-to-r from-[#3B82F6] to-[#B1CDFB] bg-clip-text text-transparent">Together</span>
          </h2>
          <p class="text-gray-400 font-['Inter'] mb-8 max-w-2xl mx-auto">
            Whether you're starting a new project or just want to connect, I'd love 
            to hear from you.
          </p>
          <button class="bg-blue-600 text-white px-8 py-4 rounded-md hover:bg-blue-700 transition-colors font-['Inter'] text-lg">
            Get In Touch
          </button>
        </div>
      </section>
    </div>
  </template>
  
  <script setup>
  // This would be where you'd add any page-specific logic
  </script>