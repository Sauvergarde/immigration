<template>
  <nav class="bg-white border-b border-gray-100 sticky top-0 z-50 shadow-sm">
    <div class="w-full mx-auto px-6 md:px-12">
      <div class="flex justify-between h-20 items-center">
        
        <div class="flex-shrink-0 font-bold text-2xl text-blue-900 tracking-tighter">
          JBC<span class="text-blue-500 text-3xl">.</span>
        </div>

        <div class="hidden lg:flex items-center flex-1 justify-center px-8">
          <div class="flex items-center space-x-8"> <a href="#" class="text-gray-500 hover:text-blue-600 text-sm font-semibold transition-colors">
              Accueil
            </a>
            
            <div v-for="item in navigation" :key="item.name" class="relative group">
              <button class="flex items-center text-gray-500 group-hover:text-blue-600 text-sm font-semibold transition-all py-2">
                {{ item.name }}
                <svg class="ml-1.5 w-3.5 h-3.5 transition-transform group-hover:rotate-180 opacity-70" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M19 9l-7 7-7-7" />
                </svg>
              </button>

              <div class="absolute left-0 w-60 pt-2 opacity-0 invisible group-hover:opacity-100 group-hover:visible transition-all duration-300 translate-y-2 group-hover:translate-y-0 z-50">
                <div class="bg-white border border-gray-100 rounded-xl shadow-xl py-3 px-1">
                  <a v-for="link in item.links" :key="link" href="#" 
                     class="block px-4 py-2 text-sm text-gray-600 hover:bg-blue-50 hover:text-blue-700 rounded-lg transition-colors">
                    {{ link }}
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div class="hidden lg:block">
          <button class="bg-blue-600 text-white px-7 py-2.5 rounded-full text-sm font-bold hover:bg-blue-700 transition shadow-lg shadow-blue-500/20 active:scale-95">
            Lancer une procédure
          </button>
        </div>

        <div class="lg:hidden flex items-center">
          <button @click="toggleMobileMenu" class="text-gray-600 p-2">
            <svg v-if="!isMobileMenuOpen" class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7" />
            </svg>
            <svg v-else class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>
      </div>
    </div>

    <div v-if="isMobileMenuOpen" class="lg:hidden fixed inset-0 z-50 overflow-hidden">
      <div class="absolute inset-0 bg-black/50 backdrop-blur-sm" @click="toggleMobileMenu"></div>
      <div class="absolute inset-y-0 right-0 max-w-xs w-full bg-white shadow-2xl p-6 transition-transform duration-300">
        <div class="flex items-center justify-between mb-8">
          <span class="font-bold text-xl text-blue-900">Menu</span>
          <button @click="toggleMobileMenu" class="text-gray-500 text-2xl">✕</button>
        </div>
        <div class="space-y-4 overflow-y-auto h-full pb-20">
          <div v-for="item in navigation" :key="item.name" class="border-b border-gray-100 pb-2">
            <button @click="activeDropdown = activeDropdown === item.name ? null : item.name" 
                    class="flex justify-between w-full text-left font-semibold text-gray-800 py-2">
              {{ item.name }}
              <span class="text-blue-500">{{ activeDropdown === item.name ? '−' : '+' }}</span>
            </button>
            <div v-show="activeDropdown === item.name" class="pl-4 space-y-2 mt-2 bg-gray-50 rounded-lg py-2">
              <a v-for="link in item.links" :key="link" href="#" class="block text-sm text-gray-600 py-1 hover:text-blue-600">
                {{ link }}
              </a>
            </div>
          </div>
          <button class="w-full bg-blue-600 text-white py-3 rounded-xl font-bold mt-6">
            Lancer une procédure
          </button>
        </div>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { ref } from 'vue'

const isMobileMenuOpen = ref(false)
const activeDropdown = ref(null)

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

const navigation = [
  { name: 'Billet d’avion', links: ['Réserver un vol', 'Acheter un billet', 'Astuces billets d’avion'] },
  { name: 'Immigration Permanente', links: ['Immigrer au Canada', 'Immigrer en Australie', 'Immigrer aux Etats-Unis'] },
  { name: 'Étudier à l’étranger', links: ['Étudier en Français', 'Study in English', 'Étudier dans un autre pays'] },
  { name: 'Médiathèque', links: ['Vidéos instructives', 'Témoignages', 'Album photo'] },
  { name: 'Nous contacter', links: ['Nous écrire', 'Nous appeler', 'Visiter JBC'] },
  { name: 'Carrières', links: ['À propos de JBC', 'Travailler pour JBC', 'FAQ'] }
]
</script>