<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-grid">
        <div class="footer-brand">
          <h3>Plomería 24 hs Rosario</h3>
          <p>Servicio profesional de plomería y reparaciones de urgencia en Rosario y alrededores.</p>
        </div>
        
        <div class="footer-info">
          <h4>Contacto</h4>
          <p>Tel: 341 000-0000</p>
          <p>WhatsApp: +54 9 341 000-0000</p>
        </div>
        
        <div class="footer-area">
          <h4>Zona de Trabajo</h4>
          <p>Rosario, Funes, Roldán, V. G. Gálvez.</p>
          <p>Servicio 24 horas todos los días.</p>
        </div>
      </div>
      
      <div class="footer-bottom">
        <p>&copy; {{ new Date().getFullYear() }} Plomería 24 hs Rosario. Todos los derechos reservados.</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
    background-color: #0b1120;
    color: white;
    padding: 4rem 1.5rem 2rem;
}

.footer-grid {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr;
    gap: 4rem;
    margin-bottom: 3rem;
}

.footer-brand h3 {
    font-size: 1.5rem;
    margin-bottom: 1rem;
    color: #3b82f6;
}

.footer-brand p {
    opacity: 0.7;
    max-width: 400px;
}

h4 {
    margin-bottom: 1.5rem;
    font-size: 1.2rem;
}

.footer-info p, .footer-area p {
    margin-bottom: 0.5rem;
    opacity: 0.7;
}

.footer-bottom {
    border-top: 1px solid rgba(255,255,255,0.1);
    padding-top: 2rem;
    text-align: center;
    font-size: 0.9rem;
    opacity: 0.5;
}

@media (max-width: 992px) {
    .footer-grid {
        grid-template-columns: 1fr;
        gap: 2rem;
    }
}
</style>
