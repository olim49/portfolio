<template>
  <span>{{ displayed }}</span>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const props = defineProps({
  words: {
    type: Array,
    required: true
  },
  speed: {
    type: Number,
    default: 90
  },
  pause: {
    type: Number,
    default: 1200
  }
})

const displayed = ref('')
let index = 0
let charIndex = 0
let deleting = false

function type() {
  const current = props.words[index]

  if (!deleting) {
    displayed.value = current.substring(0, charIndex++)
  } else {
    displayed.value = current.substring(0, charIndex--)
  }

  if (!deleting && charIndex === current.length) {
    setTimeout(() => (deleting = true), props.pause)
  }

  if (deleting && charIndex === 0) {
    deleting = false
    index = (index + 1) % props.words.length
  }

  setTimeout(type, deleting ? props.speed / 2 : props.speed)
}

onMounted(() => {
  type()
})
</script>
