
<template>
    <NuxtLink 
      :to="to" 
      class="relative flex items-center text-white hover:text-blue-400 transition-colors font-['Inter'] group"
    >
      <!-- Blue dot that appears on hover -->
      <span class="absolute -left-3 w-1 h-1 bg-blue-500 rounded-full opacity-0 group-hover:opacity-100 transition-opacity" />
      {{ text }}
    </NuxtLink>
  </template>
  
  <script setup>
  defineProps({
    to: {
      type: String,
      required: true
    },
    text: {
      type: String,
      required: true
    }
  })
  </script>