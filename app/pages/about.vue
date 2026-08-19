<template>
  <main class="px-6 py-20 max-w-5xl mx-auto">

    <ScrollReveal>
      <SectionTitle title="À propos" />
    </ScrollReveal>

    <div class="space-y-12 text-gray-300 leading-relaxed">

      <!-- Présentation -->
      <ScrollReveal>
        <p class="text-lg">
          Je suis <span class="text-white font-semibold">Oliver Mukwamu</span>,
          développeur <span class="text-brand-primary font-semibold">Full‑Stack / Front‑End</span>,
          passionné par la création d’expériences web modernes, performantes et centrées utilisateur.
          J’accompagne les entreprises, indépendants et organisations dans leur transformation digitale
          grâce à des solutions web fiables, esthétiques et adaptées à leurs besoins.
        </p>
      </ScrollReveal>

      <!-- Objectif -->
      <ScrollReveal>
        <p>
          Actuellement admis en <span class="text-white font-semibold">Mastère CTO & Tech Lead à HETIC</span>,
          je suis à la recherche d’une <span class="text-brand-primary font-semibold">alternance en développement Web Full‑Stack / Cloud / DevOps</span>
          pour la rentrée 2026. Mon objectif est de monter en expertise sur des architectures modernes,
          le cloud, l’automatisation et la conception de produits digitaux à forte valeur ajoutée.
        </p>
      </ScrollReveal>

      <!-- Expérience Oliwe -->
      <ScrollReveal>
        <div>
          <h3 class="text-xl font-semibold text-white mb-3">Projet Oliwe — Micro‑entreprise</h3>
          <p>
            Depuis 2025, j’accompagne des indépendants, start-up, e‑commerce et petites entreprises
            dans la création d’une présence en ligne professionnelle alignée avec leur identité.
            Je conçois des interfaces modernes, j’automatise des processus, j’intègre des API
            et j’améliore les performances des sites.
          </p>
        </div>
      </ScrollReveal>

      <!-- Expérience IBM -->
      <ScrollReveal>
        <div>
          <h3 class="text-xl font-semibold text-white mb-3">IBM — Développeur Web / Full Stack</h3>
          <p>
            Lors de mon expérience à IBM Bangalore, j’ai développé des interfaces web ergonomiques,
            intégré des fonctionnalités interactives, travaillé en C# / ASP.NET, participé à
            l’automatisation de processus administratifs et rédigé des guides utilisateurs.
          </p>
        </div>
      </ScrollReveal>

      <!-- Ce qui me distingue -->
      <ScrollReveal>
        <div>
          <h3 class="text-xl font-semibold text-white mb-3">Ce qui me distingue</h3>
          <ul class="space-y-2">
            <li>• Vision produit : compréhension des besoins, UX/UI, cohérence visuelle.</li>
            <li>• Polyvalence : Front‑End, Back‑End, Cloud, DevOps, CMS, automatisation.</li>
            <li>• Capacité à livrer : sites, interfaces, APIs, automatisations, branding.</li>
            <li>• Communication internationale (France, Inde).</li>
            <li>• Documentation, rigueur, Clean Code.</li>
          </ul>
        </div>
      </ScrollReveal>

      <!-- Centres d’intérêt -->
      <ScrollReveal>
        <div>
          <h3 class="text-xl font-semibold text-white mb-4">Centres d’intérêt</h3>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">

            <!-- Musique -->
            <div class="flex items-center gap-4 p-4 bg-white/5 border border-white/10 rounded-xl">
              <svg xmlns="http://www.w3.org/2000/svg" class="w-8 h-8 text-brand-primary" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5"
                      d="M9 19V6l12-2v13M9 10l12-2" />
              </svg>
              <p class="text-gray-300">Écouter de la musique — découvertes, playlists, nouveaux genres.</p>
            </div>

            <!-- Danse -->
            <div class="flex items-center gap-4 p-4 bg-white/5 border border-white/10 rounded-xl">
              <svg xmlns="http://www.w3.org/2000/svg" class="w-8 h-8 text-brand-primary" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5"
                      d="M12 6v6m0 0l3 3m-3-3l-3 3m9-9a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
              <p class="text-gray-300">Danse — expression, rythme, créativité.</p>
            </div>

            <!-- Jeux vidéo -->
            <div class="flex items-center gap-4 p-4 bg-white/5 border border-white/10 rounded-xl">
              <svg xmlns="http://www.w3.org/2000/svg" class="w-8 h-8 text-brand-primary" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5"
                      d="M12 4v16m8-8H4" />
              </svg>
              <p class="text-gray-300">Jeux vidéo — exploration, stratégie, immersion.</p>
            </div>

            <!-- Sorties entre amis -->
            <div class="flex items-center gap-4 p-4 bg-white/5 border border-white/10 rounded-xl">
              <svg xmlns="http://www.w3.org/2000/svg" class="w-8 h-8 text-brand-primary" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5"
                      d="M17 20h5v-2a4 4 0 00-4-4h-1m-4 6H2v-2a4 4 0 014-4h1m6-4a4 4 0 100-8 4 4 0 000 8z" />
              </svg>
              <p class="text-gray-300">Sortir avec mes amis — activités, découvertes, moments de partage.</p>
            </div>

          </div>
        </div>
      </ScrollReveal>

      <!-- Conclusion -->
      <ScrollReveal>
        <p class="pt-4 text-lg">
          Je suis ouvert aux projets, collaborations et opportunités d’alternance
          dans le développement web, le cloud, le DevOps ou la conception de produits digitaux.
        </p>
      </ScrollReveal>

    </div>
  </main>
</template>

<script setup>
import ScrollReveal from '~/components/ScrollReveal.vue'
import SectionTitle from '~/components/SectionTitle.vue'
</script>

