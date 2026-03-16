<template>
  <section class="emergency">
    <div class="container flex-container">
      <div class="emergency-content">
        <div class="badge">Urgencias</div>
        <h2>Emergencias de Plomería 24 Horas</h2>
        <p>¿Tenés una inundación, una cañería rota o una pérdida importante? No desesperes. Trabajamos todos los días, incluyendo feriados, para brindarte una solución inmediata.</p>
        <div class="emergency-stats">
            <div class="stat">
                <Clock :size="30" />
                <span>Atención todos los días</span>
            </div>
            <div class="stat">
                <Truck :size="30" />
                <span>Llegamos rápido</span>
            </div>
        </div>
      </div>
      <div class="emergency-cta">
          <div class="cta-box">
              <h3>¿Necesitás ayuda urgente?</h3>
              <p>Llamanos ahora y un plomero irá a tu domicilio.</p>
              <a href="tel:+5493410000000" class="btn btn-primary btn-full">
                  <Phone :size="20" /> Llamar al 341 000-0000
              </a>
          </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Clock, Truck, Phone } from 'lucide-vue-next';
</script>

<style scoped>
.emergency {
    background-color: #001a33;
    color: white;
}

.flex-container {
    display: flex;
    align-items: center;
    gap: 4rem;
}

.badge {
    display: inline-block;
    background-color: #cc0000;
    color: white;
    padding: 0.25rem 1rem;
    border-radius: 20px;
    font-weight: 700;
    text-transform: uppercase;
    font-size: 0.8rem;
    margin-bottom: 1rem;
}

h2 {
    font-size: 2.5rem;
    margin-bottom: 1.5rem;
}

p {
    font-size: 1.1rem;
    opacity: 0.9;
    margin-bottom: 2rem;
}

.emergency-stats {
    display: flex;
    gap: 2rem;
}

.stat {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
}

.stat span {
    font-weight: 600;
}

.cta-box {
    background: white;
    color: var(--primary);
    padding: 2.5rem;
    border-radius: 15px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);
    text-align: center;
}

.cta-box h3 {
    margin-bottom: 1rem;
}

.btn-full {
    width: 100%;
    justify-content: center;
    margin-top: 1.5rem;
}

@media (max-width: 992px) {
    .flex-container {
        flex-direction: column;
        gap: 3rem;
    }
}
</style>
