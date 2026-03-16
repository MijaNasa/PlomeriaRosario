<template>
  <section class="service-area">
    <div class="container text-center">
      <h2 class="section-title">Nuestra Área de Cobertura</h2>
      <p>Brindamos servicios de plomería en toda la ciudad de <strong>Rosario</strong> y localidades aledañas.</p>
      
      <div class="area-grid">
          <div class="area-list">
              <h3>Rosario</h3>
              <ul>
                  <li>Centro</li>
                  <li>Pichincha</li>
                  <li>Barrio Martin</li>
                  <li>Echesortu</li>
                  <li>Arroyito</li>
                  <li>Fisherton</li>
                  <li>Zona Sur</li>
                  <li>Y todos los barrios...</li>
              </ul>
          </div>
          <div class="area-list">
              <h3>Alrededores</h3>
              <ul>
                  <li>Funes</li>
                  <li>Roldán</li>
                  <li>Granadero Baigorria</li>
                  <li>Villa Gobernador Gálvez</li>
                  <li>Pérez</li>
                  <li>Ibarlucea</li>
              </ul>
          </div>
      </div>
      
      <div class="map-placeholder">
          <MapPin :size="40" color="#003366" />
          <p>Rosario, Santa Fe, Argentina</p>
      </div>
    </div>
  </section>
</template>

<script setup>
import { MapPin } from 'lucide-vue-next';
</script>

<style scoped>
.section-title {
    color: var(--primary);
    margin-bottom: 1.5rem;
}

.area-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
    margin-top: 3rem;
}

.area-list {
    background: var(--accent);
    padding: 2rem;
    border-radius: 15px;
    text-align: left;
}

.area-list h3 {
    color: var(--primary);
    border-bottom: 2px solid rgba(0, 51, 102, 0.1);
    padding-bottom: 0.5rem;
    margin-bottom: 1rem;
}

.area-list ul {
    list-style: none;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0.5rem;
}

.area-list li::before {
    content: "•";
    color: var(--primary);
    margin-right: 0.5rem;
    font-weight: bold;
}

.map-placeholder {
    margin-top: 4rem;
    padding: 4rem;
    background: #e5e7eb;
    border-radius: 20px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 1rem;
}

@media (max-width: 768px) {
    .area-grid {
        grid-template-columns: 1fr;
    }
    .area-list ul {
        grid-template-columns: 1fr;
    }
}
</style>
