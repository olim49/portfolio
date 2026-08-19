<template>
  <div class="text-animate">
    <slot />
  </div>
</template>

<style scoped>
.text-animate > * {
  opacity: 0;
  transform: translateY(10px);
  animation: textFadeIn 0.6s ease-out forwards;
}

.text-animate > *:nth-child(1) { animation-delay: 0.1s; }
.text-animate > *:nth-child(2) { animation-delay: 0.25s; }
.text-animate > *:nth-child(3) { animation-delay: 0.4s; }
.text-animate > *:nth-child(4) { animation-delay: 0.55s; }
.text-animate > *:nth-child(5) { animation-delay: 0.7s; }

@keyframes textFadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
