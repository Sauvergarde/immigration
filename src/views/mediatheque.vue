<template>
  <section class="py-24 bg-gray-50/50">
    <div class="w-full mx-auto px-6 md:px-12">
      
      <div class="flex items-center justify-between mb-12">
        <div>
          <h2 class="text-4xl font-black text-blue-950 tracking-tighter">Médiathèque & <span class="text-blue-600">Succès.</span></h2>
          <p class="text-gray-500 mt-2 font-medium">Inspirez-vous des parcours de ceux qui ont franchi le pas.</p>
        </div>
        <button class="hidden md:block text-blue-600 font-bold border-b-2 border-blue-600 pb-1 hover:text-blue-800 transition-all">
          Voir tout l'album
        </button>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-12 gap-6 h-[600px]">
        <div class="md:col-span-8 relative rounded-3xl overflow-hidden group shadow-2xl">
          <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?q=80&w=2071" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700" />
          <div class="absolute inset-0 bg-gradient-to-t from-blue-950/80 via-transparent to-transparent"></div>
          <div class="absolute bottom-8 left-8 text-white">
            <span class="bg-blue-600 px-3 py-1 rounded-full text-[10px] font-bold uppercase tracking-widest">Témoignage</span>
            <h3 class="text-3xl font-bold mt-2">"J'ai réalisé mon rêve canadien avec JBC"</h3>
            <p class="text-white/80 mt-1">L'histoire inspirante de la famille Koné.</p>
          </div>
          <button class="absolute inset-0 flex items-center justify-center">
            <div class="w-20 h-20 bg-white/20 backdrop-blur-md rounded-full flex items-center justify-center group-hover:scale-110 transition-transform">
              <div class="w-16 h-16 bg-white rounded-full flex items-center justify-center text-blue-600 shadow-xl">
                <svg class="w-8 h-8 ml-1" fill="currentColor" viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>
              </div>
            </div>
          </button>
        </div>

        <div class="md:col-span-4 flex flex-col gap-6">
          <div v-for="i in 2" :key="i" class="flex-1 relative rounded-3xl overflow-hidden group">
            <img src="https://images.unsplash.com/photo-1434030216411-0b793f4b4173?q=80&w=2070" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700" />
            <div class="absolute inset-0 bg-blue-900/40 group-hover:bg-blue-900/20 transition-colors"></div>
            <div class="absolute inset-0 flex items-center px-6">
              <p class="text-white font-bold text-lg leading-tight">Vidéos <br/> Instructives #{{i}}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>