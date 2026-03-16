<template>
  <section class="cta">
    <div class="container text-center">
      <h2>¿Tenés una pérdida de agua o una cañería rota?</h2>
      <p>No esperes a que el problema empeore. Contactanos ahora mismo para una solución rápida.</p>
      <div class="cta-actions">
        <a href="tel:+5493410000000" class="btn btn-primary btn-white-bg">
          <Phone :size="20" /> Llamar al 341 000-0000
        </a>
        <a href="https://wa.me/5493410000000" class="btn btn-success">
          <MessageCircle :size="20" /> Enviar WhatsApp
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Phone, MessageCircle } from 'lucide-vue-next';
</script>

<style scoped>
.cta {
    background: linear-gradient(135deg, var(--primary), #0056b3);
    color: white;
    padding: 6rem 1.5rem;
}

h2 {
    font-size: 2.5rem;
    margin-bottom: 1.5rem;
}

p {
    font-size: 1.25rem;
    opacity: 0.9;
    margin-bottom: 3rem;
    max-width: 700px;
    margin-left: auto;
    margin-right: auto;
}

.cta-actions {
    display: flex;
    justify-content: center;
    gap: 2rem;
    flex-wrap: wrap;
}

.btn-white-bg {
    background-color: white;
    color: var(--primary);
}

.btn-white-bg:hover {
    background-color: var(--accent);
}

.btn {
    padding: 1.2rem 2.5rem;
    font-size: 1.2rem;
}

@media (max-width: 768px) {
    h2 {
        font-size: 2rem;
    }
    .cta-actions {
        flex-direction: column;
        align-items: stretch;
    }
}
</style>
