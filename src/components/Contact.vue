<template>
  <section id="contacto" class="contact">
    <div class="container">
      <h2 class="section-title text-center">Contacto</h2>
      <p class="section-subtitle text-center">Estamos disponibles las 24 horas para atenderte.</p>
      
      <div class="contact-grid">
        <div class="contact-info">
          <div class="info-card">
            <Phone :size="24" class="icon" />
            <div>
              <h3>Teléfono</h3>
              <p>341 000-0000</p>
              <a href="tel:+5493410000000" class="btn btn-outline btn-sm">Llamar ahora</a>
            </div>
          </div>
          
          <div class="info-card">
            <MessageCircle :size="24" class="icon" />
            <div>
              <h3>WhatsApp</h3>
              <p>+54 9 341 000-0000</p>
              <a href="https://wa.me/5493410000000" class="btn btn-success btn-sm">Enviar mensaje</a>
            </div>
          </div>
          
          <div class="info-card">
            <MapPin :size="24" class="icon" />
            <div>
              <h3>Zona de Trabajo</h3>
              <p>Rosario y alrededores</p>
            </div>
          </div>
        </div>
        
        <div class="contact-form-placeholder">
            <img src="../assets/tools.png" alt="Herramientas de plomería" class="contact-img" />
            <div class="contact-overlay">
                <h3>Servicio Profesional y Garantizado</h3>
                <p>No dudes en consultarnos por presupuestos y urgencias.</p>
            </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Phone, MessageCircle, MapPin } from 'lucide-vue-next';
</script>

<style scoped>
.contact {
    background-color: var(--secondary);
}

.section-title {
    color: var(--primary);
}

.section-subtitle {
    margin-bottom: 4rem;
    color: var(--text-muted);
}

.contact-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 4rem;
    align-items: center;
}

.contact-info {
    display: grid;
    gap: 2rem;
}

.info-card {
    display: flex;
    gap: 1.5rem;
    padding: 1.5rem;
    background: var(--accent);
    border-radius: 12px;
    align-items: flex-start;
}

.info-card h3 {
    margin-bottom: 0.25rem;
    font-size: 1.2rem;
}

.info-card p {
    color: var(--text-muted);
    margin-bottom: 1rem;
}

.icon {
    color: var(--primary);
    margin-top: 0.5rem;
}

.btn-sm {
    padding: 0.5rem 1rem;
    font-size: 0.9rem;
}

.contact-form-placeholder {
    position: relative;
    border-radius: 20px;
    overflow: hidden;
    height: 400px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.1);
}

.contact-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.contact-overlay {
    position: absolute;
    bottom: 0;
    left: 0;
    width: 100%;
    background: linear-gradient(transparent, rgba(0, 51, 102, 0.9));
    color: white;
    padding: 2rem;
}

@media (max-width: 992px) {
    .contact-grid {
        grid-template-columns: 1fr;
        gap: 2rem;
    }
    .contact-form-placeholder {
        height: 300px;
    }
}
</style>
