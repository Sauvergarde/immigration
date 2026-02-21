<template>
  <footer class="bg-blue-950 text-white pt-20 pb-10">
    <div class="w-full mx-auto px-6 md:px-12">
      
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 pb-16 border-b border-white/10">
        <div class="lg:col-span-4">
          <div class="text-3xl font-black tracking-tighter mb-6">
            JBC<span class="text-blue-400">.</span>
          </div>
          <p class="text-blue-100/60 max-w-sm mb-8 leading-relaxed">
            Expertise mondiale en immigration et solutions de voyage. Nous accompagnons vos ambitions au-delà des frontières depuis 2026.
          </p>
          <div class="flex space-x-4">
            <a v-for="i in 4" :key="i" href="#" class="w-10 h-10 rounded-full bg-white/5 flex items-center justify-center hover:bg-blue-500 transition-colors">
              <div class="w-5 h-5 bg-white/20 rounded-sm"></div> </a>
          </div>
        </div>

        <div class="lg:col-span-8 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div>
            <h4 class="font-bold mb-6 text-white uppercase text-xs tracking-widest">Immigration</h4>
            <ul class="space-y-4 text-sm text-blue-100/60">
              <li><a href="#" class="hover:text-blue-400 transition">Canada</a></li>
              <li><a href="#" class="hover:text-blue-400 transition">Australie</a></li>
              <li><a href="#" class="hover:text-blue-400 transition">États-Unis</a></li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold mb-6 text-white uppercase text-xs tracking-widest">Services</h4>
            <ul class="space-y-4 text-sm text-blue-100/60">
              <li><a href="#" class="hover:text-blue-400 transition">Billet d'avion</a></li>
              <li><a href="#" class="hover:text-blue-400 transition">Études à l'étranger</a></li>
              <li><a href="#" class="hover:text-blue-400 transition">Médiathèque</a></li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold mb-6 text-white uppercase text-xs tracking-widest">Agence</h4>
            <ul class="space-y-4 text-sm text-blue-100/60">
              <li><a href="#" class="hover:text-blue-400 transition">À propos</a></li>
              <li><a href="#" class="hover:text-blue-400 transition">Carrières</a></li>
              <li><a href="#" class="hover:text-blue-400 transition">FAQ</a></li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold mb-6 text-white uppercase text-xs tracking-widest">Contact</h4>
            <ul class="space-y-4 text-sm text-blue-100/60">
              <li><a href="#" class="hover:text-blue-400 transition">Nous écrire</a></li>
              <li><a href="#" class="hover:text-blue-400 transition">Nous appeler</a></li>
              <li><a href="#" class="hover:text-blue-400 transition">Visiter JBC</a></li>
            </ul>
          </div>
        </div>
      </div>

      <div class="mt-10 flex flex-col md:flex-row justify-between items-center text-xs text-blue-100/40 font-medium space-y-4 md:space-y-0">
        <div>
          © 2026 JBC Immigration & AirTickets. Tous droits réservés.
        </div>
        <div class="flex space-x-8">
          <a href="#" class="hover:text-white transition">Politique de confidentialité</a>
          <a href="#" class="hover:text-white transition">Conditions d'utilisation</a>
          <a href="#" class="hover:text-white transition">Cookies</a>
        </div>
      </div>
    </div>
  </footer>
</template>