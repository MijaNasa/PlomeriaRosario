<template>
  <section id="nosotros" class="about">
    <div class="container grid">
      <div class="about-image">
        <img src="../assets/sink_repair.png" alt="Plomero trabajando" />
      </div>
      <div class="about-text">
        <h2 class="section-title">Sobre Nosotros</h2>
        <p>En <strong>Plomería 24 hs Rosario</strong>, entendemos que los problemas de plomería no esperan. Por eso, ofrecemos un servicio de asistencia rápida y confiable para hogares y comercios en toda la ciudad de Rosario y sus alrededores.</p>
        <p>Nuestro equipo de plomeros profesionales está capacitado para resolver desde pequeñas filtraciones hasta emergencias complejas en cañerías, asegurando un trabajo limpio, eficiente y garantizado.</p>
        <div class="features">
          <div class="feature-item">
            <CheckCircle :size="24" class="icon" />
            <span>Atención 24/7</span>
          </div>
          <div class="feature-item">
            <CheckCircle :size="24" class="icon" />
            <span>Respuesta Rápida</span>
          </div>
          <div class="feature-item">
            <CheckCircle :size="24" class="icon" />
            <span>Presupuestos sin compromiso</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { CheckCircle } from 'lucide-vue-next';
</script>

<style scoped>
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
}

.about-image img {
  width: 100%;
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
}

.section-title {
  color: var(--primary);
  margin-bottom: 2rem;
}

p {
  margin-bottom: 1.5rem;
  color: var(--text-muted);
}

.features {
  display: grid;
  gap: 1rem;
  margin-top: 2rem;
}

.feature-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  font-weight: 600;
  color: var(--primary);
}

.icon {
  color: #28a745;
}

@media (max-width: 768px) {
  .grid {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
}
</style>
