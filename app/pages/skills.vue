<template>
  <main class="px-6 py-20 max-w-6xl mx-auto">

    <!-- Titre -->
    <ScrollReveal>
      <SectionTitle title="Compétences" />
    </ScrollReveal>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-10 text-gray-300">

      <!-- Développement Web & Mobile -->
      <ScrollReveal>
        <div>
          <h3 class="text-xl font-semibold text-white mb-3">Développement Web & Mobile</h3>

          <h4 class="text-lg font-semibold text-brand-primary mb-2">Frontend</h4>
          <ul class="space-y-1">
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
            <li>TypeScript</li>
            <li>Vue.js</li>
            <li>Nuxt.js</li>
            <li>React</li>
            <li>Next.js</li>
            <li>TailwindCSS</li>
            <li>Bootstrap</li>
            <li>Figma</li>
          </ul>

          <h4 class="text-lg font-semibold text-brand-primary mt-6 mb-2">API & Data</h4>
          <ul class="space-y-1">
            <li>GraphQL</li>
            <li>Apollo Client</li>
            <li>API REST</li>
            <li>Postman</li>
          </ul>

          <h4 class="text-lg font-semibold text-brand-primary mt-6 mb-2">Backend</h4>
          <ul class="space-y-1">
            <li>PHP</li>
            <li>Python</li>
            <li>Node.js</li>
            <li>Java</li>
            <li>TypeScript</li>
            <li>Express</li>
            <li>Symfony</li>
            <li>Spring Boot</li>
            <li>ASP.NET / C#</li>
            <li>GitHub / GitLab</li>
          </ul>
        </div>
      </ScrollReveal>

      <!-- Bases de données & Cloud -->
      <ScrollReveal>
        <div>
          <h3 class="text-xl font-semibold text-white mb-3">Bases de données & Cloud</h3>

          <h4 class="text-lg font-semibold text-brand-primary mb-2">Bases de données</h4>
          <ul class="space-y-1">
            <li>PostgreSQL</li>
            <li>MySQL</li>
            <li>MongoDB</li>
          </ul>

          <h4 class="text-lg font-semibold text-brand-primary mt-6 mb-2">DevOps & Cloud</h4>
          <ul class="space-y-1">
            <li>Docker</li>
            <li>Kubernetes</li>
            <li>AWS</li>
            <li>CI/CD</li>
            <li>Linux</li>
            <li>Nginx</li>
            <li>Monitoring (Umami, GlitchTip)</li>
            <li>VMWare</li>
          </ul>

          <h4 class="text-lg font-semibold text-brand-primary mt-6 mb-2">Outils & Méthodes</h4>
          <ul class="space-y-1">
            <li>GitHub / GitLab</li>
            <li>Postman</li>
            <li>Google Analytics</li>
            <li>Search Console</li>
          </ul>

          <h4 class="text-lg font-semibold text-brand-primary mt-6 mb-2">Transverses</h4>
          <ul class="space-y-1">
            <li>Analyse & résolution de problèmes</li>
            <li>Rédaction technique</li>
            <li>Communication internationale</li>
            <li>Clean Code</li>
            <li>Programmation fonctionnelle</li>
          </ul>
        </div>
      </ScrollReveal>

    </div>
  </main>
</template>

<script setup>
import ScrollReveal from '~/components/ScrollReveal.vue'
import SectionTitle from '~/components/SectionTitle.vue'
</script>

