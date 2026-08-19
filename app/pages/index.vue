<template>
  <section class="relative px-6 py-32 max-w-6xl mx-auto text-center">

    <!-- Background gradient animé -->
    <div class="absolute inset-0 bg-gradient-to-br from-brand-primary/20 via-purple-600/10 to-transparent blur-3xl opacity-40 animate-pulse"></div>

    <!-- Contenu -->
    <div class="relative">

      <!-- Titre principal -->
      <ScrollReveal>
        <h1 class="text-4xl md:text-6xl font-extrabold text-white leading-tight drop-shadow-lg">
          Oliver Mukwamu
        </h1>
      </ScrollReveal>

      <!-- Typing effect propre -->
      <ScrollReveal>
        <h2 class="mt-4 text-2xl md:text-3xl font-semibold text-brand-primary">
          <TypingText :words="[
            'Développeur Full‑Stack',
            'Développeur Front‑End',
            'Créateur d’expériences web',
            'Passionné de technologie'
          ]" />
        </h2>
      </ScrollReveal>

      <!-- Sous‑titre -->
      <ScrollReveal>
        <p class="mt-6 text-lg md:text-xl text-gray-300 max-w-3xl mx-auto leading-relaxed">
          Développeur Full‑Stack & Front‑End passionné par la création d’expériences web modernes,
          performantes et centrées utilisateur. Actuellement admis en Mastère CTO & Tech Lead à HETIC.
        </p>
      </ScrollReveal>

      <!-- CTA -->
      <ScrollReveal>
        <div class="mt-10 flex flex-col md:flex-row items-center justify-center gap-4">

          <!-- Bouton contact -->
          <NuxtLink
              to="/contact"
              class="px-8 py-3 bg-brand-primary text-black font-semibold rounded-lg
                   hover:bg-brand-primary/80 transition shadow-lg hover:shadow-brand-primary/40"
          >
            Me contacter
          </NuxtLink>

          <!-- Bouton GitHub -->
          <a
              href="https://github.com/olim49"
              target="_blank"
              class="px-8 py-3 border border-white/20 text-white font-semibold rounded-lg
                   hover:bg-white/10 transition shadow-lg hover:shadow-white/20"
          >
            Voir mon GitHub
          </a>
        </div>
      </ScrollReveal>

    </div>
  </section>
</template>

<script setup>
import ScrollReveal from '~/components/ScrollReveal.vue'
import TypingText from '~/components/TypingText.vue'
</script>
