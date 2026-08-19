<template>
  <main class="px-6 py-20 max-w-5xl mx-auto">

    <!-- Titre -->
    <ScrollReveal>
      <SectionTitle title="Contact" />
    </ScrollReveal>

    <div class="space-y-16 text-gray-300">

      <!-- Intro -->
      <ScrollReveal>
        <section class="space-y-4">
          <p class="text-lg leading-relaxed">
            Vous souhaitez collaborer, discuter d’un projet, ou me contacter pour une alternance
            en <span class="text-brand-primary font-semibold">développement Full‑Stack / Cloud / DevOps</span> ?
            Je suis disponible et réactif pour les échanges professionnels, missions freelance
            et opportunités techniques.
          </p>
        </section>
      </ScrollReveal>

      <!-- Contact direct -->
      <ScrollReveal>
        <section class="p-6 bg-white/5 border border-white/10 rounded-xl space-y-4">
          <h3 class="text-xl font-semibold text-white">Me contacter directement</h3>

          <ul class="space-y-2 text-sm">
            <li>• Téléphone : <span class="text-white font-semibold">+33 7 45 31 04 32</span></li>
            <li>• Email : <span class="text-white font-semibold">mukwamuoliver49@gmail.com</span></li>
            <li>• Localisation : Poissy (Île‑de‑France)</li>
            <li>• Mobilité : France et international</li>
            <li>• Disponibilité : Alternance 2026–2028 (HETIC — Mastère CTO & Tech Lead)</li>
            <li>• Freelance : Disponible pour projets web, branding, automatisation</li>
          </ul>
        </section>
      </ScrollReveal>

      <!-- Réseaux -->
      <ScrollReveal>
        <section class="p-6 bg-white/5 border border-white/10 rounded-xl">
          <h3 class="text-xl font-semibold text-white mb-4">Réseaux</h3>

          <ul class="space-y-2 text-sm">
            <li>
              • LinkedIn :
              <a
                  href="https://www.linkedin.com/in/oliver-mukwamu-2a2483380/"
                  target="_blank"
                  class="text-brand-primary font-semibold hover:underline"
              >
                linkedin.com/in/oliver-mukwamu-2a2483380/
              </a>
            </li>

            <li>
              • GitHub :
              <a
                  href="https://github.com/olim49"
                  target="_blank"
                  class="text-brand-primary font-semibold hover:underline"
              >
                github.com/olim49
              </a>
            </li>
          </ul>
        </section>
      </ScrollReveal>

    </div>
  </main>
</template>

<script setup>
import ScrollReveal from '~/components/ScrollReveal.vue'
import SectionTitle from '~/components/SectionTitle.vue'
</script>

