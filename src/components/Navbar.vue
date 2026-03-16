<template>
  <nav class="navbar" :class="{ 'navbar-scrolled': scrolled }">
    <div class="container nav-container">
      <div class="logo">
        <span class="logo-text">Plomería 24 hs <span class="highlight">Rosario</span></span>
      </div>
      <div class="nav-links" :class="{ 'nav-active': mobileMenu }">
        <a href="#inicio" @click="mobileMenu = false">Inicio</a>
        <a href="#servicios" @click="mobileMenu = false">Servicios</a>
        <a href="#nosotros" @click="mobileMenu = false">Nosotros</a>
        <a href="#contacto" @click="mobileMenu = false">Contacto</a>
        <a href="tel:+5493410000000" class="btn btn-primary nav-cta">
          <Phone :size="18" /> Llamar Ahora
        </a>
      </div>
      <button class="mobile-toggle" @click="mobileMenu = !mobileMenu">
        <Menu v-if="!mobileMenu" />
        <X v-else />
      </button>
    </div>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import { Phone, Menu, X } from 'lucide-vue-next';

const scrolled = ref(false);
const mobileMenu = ref(false);

const handleScroll = () => {
  scrolled.value = window.scrollY > 50;
};

onMounted(() => {
  window.addEventListener('scroll', handleScroll);
});

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll);
});
</script>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  padding: 1.5rem 0;
  background: transparent;
  z-index: 1000;
  transition: var(--transition);
}

.navbar-scrolled {
  background: var(--secondary);
  padding: 1rem 0;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.nav-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo-text {
  font-size: 1.5rem;
  font-weight: 800;
  color: var(--primary);
}

.navbar-scrolled .logo-text {
  color: var(--primary);
}

.highlight {
  color: #0056b3;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 2rem;
}

.nav-links a {
  text-decoration: none;
  color: var(--text-main);
  font-weight: 500;
  transition: var(--transition);
}

.navbar:not(.navbar-scrolled) .nav-links a {
  color: white; /* Contrast with hero bg */
}

.nav-links a:hover {
  color: var(--primary);
}

.nav-cta {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.mobile-toggle {
  display: none;
  background: none;
  border: none;
  cursor: pointer;
  color: var(--primary);
}

.navbar:not(.navbar-scrolled) .mobile-toggle {
    color: white;
}

@media (max-width: 768px) {
  .mobile-toggle {
    display: block;
  }

  .nav-links {
    position: absolute;
    top: 100%;
    left: 0;
    width: 100%;
    background: var(--secondary);
    flex-direction: column;
    padding: 2rem;
    gap: 1.5rem;
    transform: translateY(-150%);
    transition: transform 0.3s ease;
    box-shadow: 0 4px 10px rgba(0,0,0,0.1);
  }

  .nav-links.nav-active {
    transform: translateY(0);
  }

  .nav-links a {
      color: var(--text-main) !important;
  }
}
</style>
