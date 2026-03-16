<template>
  <header id="inicio" class="hero">
    <div class="hero-overlay"></div>
    <div class="container hero-content">
      <h1>Plomero en <span class="highlight">Rosario</span> 24 hs</h1>
      <p>Soluciones rápidas para problemas de agua y cañerías. Atención inmediata en hogares y comercios.</p>
      <div class="hero-actions">
        <a href="tel:+5493410000000" class="btn btn-primary btn-lg">
          <Phone :size="20" /> Llamar ahora
        </a>
        <a href="https://wa.me/5493410000000" class="btn btn-success btn-lg">
          <MessageCircle :size="20" /> WhatsApp
        </a>
      </div>
    </div>
  </header>
</template>

<script setup>
import { Phone, MessageCircle } from 'lucide-vue-next';
</script>

<style scoped>
.hero {
  position: relative;
  height: 100vh;
  min-height: 600px;
  background: url('../assets/hero_bg.png') center/cover no-repeat;
  display: flex;
  align-items: center;
  color: white;
}

.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(to right, rgba(0, 51, 102, 0.8), rgba(0, 0, 0, 0.4));
}

.hero-content {
  position: relative;
  z-index: 1;
  max-width: 800px;
}

h1 {
  font-size: 4rem;
  margin-bottom: 1.5rem;
}

.highlight {
  color: #3b82f6;
}

p {
  font-size: 1.5rem;
  margin-bottom: 2.5rem;
  opacity: 0.9;
}

.hero-actions {
  display: flex;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.btn-lg {
  padding: 1rem 2rem;
  font-size: 1.1rem;
}

@media (max-width: 768px) {
  h1 {
    font-size: 2.5rem;
  }
  p {
    font-size: 1.1rem;
  }
  .hero-actions {
    flex-direction: column;
  }
}
</style>
