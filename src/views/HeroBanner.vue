<template>
  <section class="relative h-[85vh] flex items-center overflow-hidden">
    <div class="absolute inset-0 z-0">
      <img src="../../public/travel.jpg" alt="Voyage" class="w-full h-full object-cover" />
      <div class="absolute inset-0 bg-gradient-to-r from-blue-950/90 via-blue-900/40 to-transparent"></div>
    </div>

    <div class="container mx-auto px-6 lg:px-12 relative z-10">
      <div class="max-w-2xl text-white">
        <span class="inline-block px-4 py-1 rounded-full bg-blue-500/20 border border-blue-400/30 text-blue-300 text-sm font-bold uppercase tracking-widest mb-6 backdrop-blur-sm">
          À la une
        </span>

        <h1 class="text-5xl lg:text-7xl font-extrabold leading-tight mb-6 tracking-tighter">
          Votre nouvelle vie commence <span class="text-blue-400">ici.</span>
        </h1>

        <p class="text-lg lg:text-xl text-gray-200 mb-10 leading-relaxed font-medium">
          Découvrez comment nous avons aidé plus de 500 familles à s'installer au Canada cette année. Profitez de notre expertise pour simplifier vos démarches.
        </p>

        <div class="flex flex-col sm:flex-row gap-4">
          <button @click="openModal('billet')" class="px-8 py-4 bg-blue-600 hover:bg-blue-700 text-white rounded-xl font-bold text-lg shadow-xl shadow-blue-900/40 transition-all hover:-translate-y-1 flex items-center justify-center">
            <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 10h18M7 15h1m4 0h1m4 0h1m-7 4h12a3 3 0 003-3V8a3 3 0 00-3-3H6a3 3 0 00-3 3v8a3 3 0 003 3z"/></svg>
            Acheter un billet d'avion
          </button>
          
          <button @click="openModal('visa')" class="px-8 py-4 bg-white/10 hover:bg-white/20 text-white border border-white/30 backdrop-blur-md rounded-xl font-bold text-lg transition-all hover:-translate-y-1 flex items-center justify-center">
             Lancer une procédure de visa
             <svg class="w-5 h-5 ml-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"/></svg>
          </button>
        </div>
      </div>
    </div>

    <Transition name="fade">
      <div v-if="showModal" class="fixed inset-0 z-[100] flex items-center justify-center p-4">
        <div class="absolute inset-0 bg-blue-950/60 backdrop-blur-md" @click="showModal = false"></div>
        
        <div class="relative bg-white w-full max-w-lg rounded-3xl shadow-2xl overflow-hidden p-8">
          <button @click="showModal = false" class="absolute top-6 right-6 text-gray-400 hover:text-gray-600 text-xl">✕</button>
          
          <h3 class="text-2xl font-black text-blue-950 mb-2">
            {{ modalType === 'billet' ? 'Réserver un vol' : 'Démarrer un dossier Visa' }}
          </h3>
          <p class="text-gray-500 mb-8 text-sm">Remplissez ces informations pour être recontacté sur WhatsApp.</p>

          <form @submit.prevent="submitToWhatsApp" class="space-y-4">
            <input v-model="formData.name" type="text" placeholder="Nom complet" required class="w-full px-5 py-3.5 bg-gray-50 border border-gray-100 rounded-xl focus:ring-2 focus:ring-blue-500 outline-none transition-all" />
            
            <template v-if="modalType === 'billet'">
              <input v-model="formData.destination" type="text" placeholder="Destination souhaitée" required class="w-full px-5 py-3.5 bg-gray-50 border border-gray-100 rounded-xl focus:ring-2 focus:ring-blue-500 outline-none transition-all" />
              <input v-model="formData.date" type="date" required class="w-full px-5 py-3.5 bg-gray-50 border border-gray-100 rounded-xl focus:ring-2 focus:ring-blue-500 outline-none transition-all" />
            </template>

            <template v-if="modalType === 'visa'">
              <select v-model="formData.country" required class="w-full px-5 py-3.5 bg-gray-50 border border-gray-100 rounded-xl focus:ring-2 focus:ring-blue-500 outline-none transition-all">
                <option value="" disabled selected>Pays de destination</option>
                <option value="Canada">Canada</option>
                <option value="Australie">Australie</option>
                <option value="USA">États-Unis</option>
              </select>
            </template>

            <button type="submit" class="w-full bg-green-600 hover:bg-green-700 text-white py-4 rounded-xl font-bold text-lg shadow-lg shadow-green-200 flex items-center justify-center transition-all">
               Continuer sur WhatsApp
            </button>
          </form>
        </div>
      </div>
    </Transition>
  </section>
</template>

<script setup>
import { ref, reactive } from 'vue'

const showModal = ref(false)
const modalType = ref('') // 'billet' ou 'visa'

const formData = reactive({
  name: '',
  destination: '',
  date: '',
  country: ''
})

const openModal = (type) => {
  modalType.value = type
  showModal.value = true
}

const submitToWhatsApp = () => {
  const phone = "2376XXXXXXXX" // REMPLACEZ PAR VOTRE NUMÉRO (avec code pays sans +)
  let message = ""

  if (modalType.value === 'billet') {
    message = `Bonjour JBC, je souhaite acheter un billet d'avion.%0A%0A*Nom:* ${formData.name}%0A*Destination:* ${formData.destination}%0A*Date:* ${formData.date}`
  } else {
    message = `Bonjour JBC, je souhaite lancer une procédure de visa.%0A%0A*Nom:* ${formData.name}%0A*Pays:* ${formData.country}`
  }

  // Ouvrir WhatsApp
  window.open(`https://wa.me/+237655491178?text=${message}`, '_blank')
  showModal.value = false
}
</script>

<style scoped>
.fade-enter-active, .fade-leave-active { transition: opacity 0.3s ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; }
</style>