<template>
  <div>
    <Navbar />
    <Hero />
    <AboutUs />
    <Services />
    <Emergency />
    <ServiceArea />
    <Contact />
    <CTA />
    <Footer />
  </div>
</template>

<script setup>
import Navbar from './components/Navbar.vue';
import Hero from './components/Hero.vue';
import AboutUs from './components/AboutUs.vue';
import Services from './components/Services.vue';
import Emergency from './components/Emergency.vue';
import ServiceArea from './components/ServiceArea.vue';
import Contact from './components/Contact.vue';
import CTA from './components/CTA.vue';
import Footer from './components/Footer.vue';
</script>

<style>
/* Global styles are in style.css, but we can add page-level transitions here if needed */
body {
  overflow-x: hidden;
}

html {
  scroll-behavior: smooth;
}
</style>
