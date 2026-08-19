<template>
  <h2 class="text-3xl md:text-4xl font-bold text-white mb-10">
    {{ title }}
  </h2>
</template>

<script setup>
defineProps({
  title: {
    type: String,
    required: true
  }
})
</script>
