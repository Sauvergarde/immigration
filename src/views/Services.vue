<template>
  <section class="py-24 bg-white">
    <div class="w-full mx-auto px-6 md:px-12">
      
      <div class="flex flex-col md:flex-row md:items-end justify-between mb-16">
        <div class="max-w-2xl">
          <h2 class="text-blue-600 font-bold text-sm uppercase tracking-[0.2em] mb-4">Expertise & Accompagnement</h2>
          <p class="text-4xl md:text-5xl font-black text-blue-950 tracking-tighter">
            Des solutions sur mesure pour votre <span class="text-blue-500">mobilité internationale.</span>
          </p>
        </div>
        <div class="mt-6 md:mt-0">
          <p class="text-gray-500 max-w-xs text-sm leading-relaxed">
            Nous avons structuré nos pôles de compétences pour répondre précisément à chaque étape de votre projet.
          </p>
        </div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        
        <div v-for="service in services" :key="service.title" 
             class="group p-8 rounded-3xl border border-gray-100 bg-gray-50/50 hover:bg-white hover:shadow-2xl hover:shadow-blue-500/10 transition-all duration-500">
          
          <div class="w-14 h-14 bg-blue-600 rounded-2xl flex items-center justify-center mb-8 shadow-lg shadow-blue-200 group-hover:scale-110 transition-transform">
            <component :is="service.icon" class="w-7 h-7 text-white" />
          </div>

          <h3 class="text-2xl font-bold text-blue-900 mb-4">{{ service.title }}</h3>
          
          <ul class="space-y-3 mb-8">
            <li v-for="link in service.links" :key="link" class="flex items-center text-gray-600 group-hover:text-gray-900 transition-colors">
              <svg class="w-4 h-4 mr-2 text-blue-500 opacity-0 group-hover:opacity-100 transition-all -translate-x-2 group-hover:translate-x-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M9 5l7 7-7 7" />
              </svg>
              {{ link }}
            </li>
          </ul>

          <a href="#" class="inline-flex items-center text-sm font-black text-blue-600 uppercase tracking-wider group-hover:translate-x-2 transition-transform">
            En savoir plus
            <svg class="ml-2 w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path d="M17 8l4 4m0 0l-4 4m4-4H3" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
          </a>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup>
// On réutilise ici exactement les données de l'image client
const services = [
  {
    title: "Immigration Permanente",
    links: ["Immigrer au Canada", "Immigrer en Australie", "Immigrer aux Etats-Unis"],
    icon: 'GlobeAltIcon' // Vous pouvez utiliser HeroIcons ou des SVG
  },
  {
    title: "Étudier à l'étranger",
    links: ["Étudier en Français", "Study in English", "Étudier dans un autre pays"],
    icon: 'AcademicCapIcon'
  },
  {
    title: "Billet d'avion",
    links: ["Réserver un vol", "Acheter un billet", "Astuces billets d'avion"],
    icon: 'PaperAirplaneIcon'
  }
]
</script>