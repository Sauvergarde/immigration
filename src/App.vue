<template>
  <div class="min-h-screen bg-gray-50 font-sans antialiased">
    
    <AppHeader />

    <main>
      <HeroBanner />

      <Services />
      <section class=" py-4 bg-white">
        <div class="max-w-7xl mx-auto px-6">
        
          <justification />
          </div>
      </section>
      <mediatheque />
      <contacter />
        

    </main>
      <Footer/>
    </div>
</template>

<script setup>
import AppHeader from './views/Header.vue'
import HeroBanner from './views/HeroBanner.vue';
import justification from './views/justification.vue';
import Services from './views/Services.vue';
import mediatheque from './views/mediatheque.vue';
import contacter from './views/contacter.vue';
import Footer from './views/footer.vue';
</script>