<template>
  <section id="servicios" class="services">
    <div class="container">
      <h2 class="section-title text-center">Nuestros Servicios</h2>
      <p class="section-subtitle text-center">Ofrecemos soluciones integrales de plomería con garantía y profesionalismo.</p>
      
      <div class="services-grid">
        <div v-for="service in services" :key="service.title" class="service-card">
          <div class="service-icon">
            <component :is="service.icon" :size="32" />
          </div>
          <h3>{{ service.title }}</h3>
          <p>{{ service.description }}</p>
        </div>
      </div>
      
      <div class="other-services">
          <h3>También realizamos:</h3>
          <ul>
              <li>Reparación de calefones</li>
              <li>Reparación de mochilas de baño</li>
              <li>Instalaciones de plomería general</li>
              <li>Reparación de caños rotos</li>
          </ul>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Droplets, Pipette, Settings, Wrench, AlertCircle } from 'lucide-vue-next';

const services = [
  {
    title: 'Destapaciones',
    description: 'Destapaciones de cañerías, cloacas y desagües con máquinas de última generación.',
    icon: Pipette
  },
  {
    title: 'Reparaciones de Pérdidas',
    description: 'Localización y reparación de fugas de agua en caños, griferías y mochilas.',
    icon: Droplets
  },
  {
    title: 'Instalaciones',
    description: 'Instalación de grifería, sanitarios, termotanques y sistemas de agua fría/caliente.',
    icon: Settings
  },
  {
    title: 'Emergencias 24 hs',
    description: 'Atención inmediata para urgencias de plomería en cualquier momento del día.',
    icon: AlertCircle
  }
];
</script>

<style scoped>
.services {
  background-color: var(--accent);
}

.section-title {
  color: var(--primary);
  margin-bottom: 1rem;
}

.section-subtitle {
  color: var(--text-muted);
  margin-bottom: 4rem;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
}

.service-card {
  background: var(--secondary);
  padding: 2.5rem;
  border-radius: 15px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.05);
  transition: var(--transition);
  text-align: center;
}

.service-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 10px 25px rgba(0,0,0,0.1);
}

.service-icon {
  width: 70px;
  height: 70px;
  background-color: rgba(0, 51, 102, 0.1);
  color: var(--primary);
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  margin: 0 auto 1.5rem;
}

h3 {
  margin-bottom: 1rem;
  color: var(--primary);
}

.service-card p {
  color: var(--text-muted);
  font-size: 0.95rem;
}

.other-services {
    margin-top: 4rem;
    background: var(--primary);
    color: white;
    padding: 3rem;
    border-radius: 15px;
    text-align: center;
}

.other-services h3 {
    color: white;
    margin-bottom: 1.5rem;
}

.other-services ul {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 2rem;
    list-style: none;
}

.other-services li {
    font-weight: 500;
    display: flex;
    align-items: center;
    gap: 0.5rem;
}

.other-services li::before {
    content: '✓';
    color: #3b82f6;
    font-weight: bold;
}

@media (max-width: 768px) {
    .other-services ul {
        flex-direction: column;
        gap: 0.5rem;
        text-align: left;
        align-items: center;
    }
}
</style>
