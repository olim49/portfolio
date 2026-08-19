<template>
  <div class="min-h-screen bg-brand-dark text-white flex flex-col">
    <Navbar />
    <PageTransition>
      <NuxtPage class="flex-1" />
    </PageTransition>
  </div>
</template>

<script setup>
import Navbar from '~/components/Navbar.vue'
import PageTransition from '~/components/PageTransition.vue'
</script>
