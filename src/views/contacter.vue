<template>
  <section class="py-24 bg-white overflow-hidden">
    <div class="w-full mx-auto px-6 md:px-12">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-start">
        
        <div class="space-y-12">
          <div>
            <h2 class="text-blue-600 font-bold text-sm uppercase tracking-widest mb-4">
              Contactez-nous
            </h2>
            <p class="text-5xl font-black text-blue-950 tracking-tighter mb-6">
              Prêt à décoller ? <br/>
              Parlons de votre <span class="text-blue-500">projet.</span>
            </p>
            <p class="text-gray-500 text-lg">
              Notre équipe d'experts est disponible pour répondre à toutes vos questions sur l'immigration et les voyages.
            </p>
          </div>

          <div class="space-y-6">
            <div
              v-for="method in contactMethods"
              :key="method.title"
              class="flex items-center p-6 rounded-2xl bg-gray-50 hover:bg-blue-50 transition-colors group"
            >
              <div
                class="w-12 h-12 bg-white rounded-xl flex items-center justify-center text-blue-600 shadow-sm group-hover:scale-110 transition-transform"
              >
                <component :is="method.icon" class="w-6 h-6" />
              </div>

              <div class="ml-6">
                <h4 class="font-bold text-blue-900">{{ method.title }}</h4>
                <p class="text-gray-600 text-sm">{{ method.value }}</p>
              </div>
            </div>
          </div>
        </div>

        <div class="relative">
          <div class="absolute -inset-4 bg-blue-100/50 rounded-3xl blur-2xl"></div>

          <form class="relative bg-white border border-gray-100 p-8 md:p-10 rounded-3xl shadow-2xl space-y-6">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <input
                type="text"
                placeholder="Nom complet"
                class="w-full px-6 py-4 bg-gray-50 border-none rounded-xl focus:ring-2 focus:ring-blue-500 outline-none transition-all"
              />
              <input
                type="email"
                placeholder="Email professionnel"
                class="w-full px-6 py-4 bg-gray-50 border-none rounded-xl focus:ring-2 focus:ring-blue-500 outline-none transition-all"
              />
            </div>

            <select
              class="w-full px-6 py-4 bg-gray-50 border-none rounded-xl focus:ring-2 focus:ring-blue-500 outline-none transition-all text-gray-400"
            >
              <option>Quel service vous intéresse ?</option>
              <option>Immigration Canada</option>
              <option>Billet d'avion</option>
            </select>

            <textarea
              placeholder="Votre message..."
              rows="4"
              class="w-full px-6 py-4 bg-gray-50 border-none rounded-xl focus:ring-2 focus:ring-blue-500 outline-none transition-all"
            ></textarea>

            <button
              class="w-full bg-blue-600 text-white py-4 rounded-xl font-bold text-lg hover:bg-blue-700 transition-all shadow-xl shadow-blue-500/20"
            >
              Envoyer ma demande
            </button>
          </form>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { Mail, Phone, MapPin } from "lucide-vue-next"

interface ContactMethod {
  title: string
  value: string
  icon: any
}

const contactMethods: ContactMethod[] = [
  {
    title: "Email",
    value: "contact@immiagency.com",
    icon: Mail
  },
  {
    title: "Téléphone",
    value: "+237 6XX XX XX XX",
    icon: Phone
  },
  {
    title: "Adresse",
    value: "Douala, Cameroun",
    icon: MapPin
  }
]
</script>
