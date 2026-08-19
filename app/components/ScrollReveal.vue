<template>
  <div
      ref="el"
      class="opacity-0 translate-y-6 transition-all duration-700 ease-out"
  >
    <slot />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const el = ref(null)

onMounted(() => {
  const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            entry.target.classList.remove('opacity-0', 'translate-y-6')
            entry.target.classList.add('opacity-100', 'translate-y-0')
          }
        })
      },
      { threshold: 0.2 }
  )

  if (el.value) observer.observe(el.value)
})
</script>
