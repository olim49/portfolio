<template>
  <header class="bg-brand-dark/80 backdrop-blur border-b border-white/10 sticky top-0 z-50">
    <nav class="max-w-6xl mx-auto px-6 py-4 flex items-center justify-between">

      <NuxtLink to="/" class="text-2xl font-bold text-brand-primary">
        Oliver.dev
      </NuxtLink>

      <div class="hidden md:flex items-center gap-8">
        <NuxtLink
            v-for="item in links"
            :key="item.to"
            :to="item.to"
            class="relative text-gray-300 font-medium hover:text-white transition"
        >
          {{ item.label }}
          <span class="absolute left-0 -bottom-1 w-0 h-[2px] bg-brand-primary transition-all duration-300 hover:w-full"></span>
        </NuxtLink>
      </div>

      <button class="md:hidden text-gray-300 text-3xl" @click="open = !open">☰</button>
    </nav>

    <div
        v-if="open"
        class="md:hidden bg-brand-dark border-t border-white/10 px-6 py-4 flex flex-col gap-4 text-gray-300"
    >
      <NuxtLink v-for="item in links" :key="item.to" :to="item.to" class="hover:text-brand-primary transition">
        {{ item.label }}
      </NuxtLink>
    </div>
  </header>
</template>

<script setup>
const open = ref(false)

const links = [
  { label: 'Accueil', to: '/' },
  { label: 'À propos', to: '/about' },
  { label: 'Compétences', to: '/skills' },
  { label: 'Expériences', to: '/experiences' },
  { label: 'Contact', to: '/contact' },
]
</script>
