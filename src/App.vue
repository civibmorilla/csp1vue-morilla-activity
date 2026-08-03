<script setup>
import { ref } from 'vue';
import Navbar from './components/Navbar.vue';
import About from './components/About.vue';
import Projects from './components/Projects.vue';
import Tools from './components/Tools.vue';
import Contact from './components/Contact.vue';
import Footer from './components/Footer.vue';

const showSuccess = ref(false);

const showSuccessModal = () => {
  // Navigate to #success for standard CSS active-state target triggers
  window.location.hash = '#success';
};

const closeSuccess = () => {
  window.location.hash = '#';
};
</script>

<template>
  <Navbar />

  <div class="ambient-glow"></div>

  <main class="container py-5 main-container">
    <About />
    <Projects />
    <Tools />
    <Contact @form-submitted="showSuccessModal" />
  </main>

  <Footer />

  <!-- Success Modal (uses hash target/routing approach to work with CSS transitions) -->
  <div id="success" class="modal-overlay" :class="{ 'd-block-active': showSuccess }">
    <div class="modal-glass-container text-center d-flex flex-column gap-3">
      <div class="d-flex align-items-center justify-content-center bg-success bg-opacity-10 border border-success border-opacity-50 text-success rounded-circle mx-auto mb-4 modal-success-circle">
        <span class="fs-2">✓</span>
      </div>
      <h3 class="h3 fw-extrabold text-white mb-2">Message Sent!</h3>
      <p class="text-muted-custom small mb-4 modal-text">
        Thank you for reaching out! Since this is a static demo portfolio, your simulated message has been successfully routed. I look forward to working with you.
      </p>
      <div>
        <a href="#" class="btn-custom-gold text-decoration-none py-2 px-4" @click="closeSuccess">Close Preview</a>
      </div>
    </div>
  </div>

  <!-- Privacy Policy Modal -->
  <div id="privacy" class="modal-overlay">
    <div class="modal-glass-container modal-glass-container-privacy">
      <div class="d-flex justify-content-between align-items-center border-bottom border-secondary pb-3 mb-4">
        <h3 class="h4 fw-bold text-white mb-0">Privacy Policy</h3>
        <a href="#" class="text-decoration-none text-muted-custom hover:text-white fs-4 fw-bold">&times;</a>
      </div>
      <div class="text-muted-custom small mb-4 privacy-body d-flex flex-column gap-3">
        <p class="fw-bold text-white mb-2">Effective Date: June 25, 2026</p>
        <p class="mb-3">
          We value your privacy. This static single-page portfolio collects no personal information other than what you voluntary type inside our Contact Me form for messaging purposes.
        </p>
        <p class="mb-3">
          No automated tracking cookies are stored, and zero third-party script analytics track your viewport interactions.
        </p>
        <p class="mb-0">
          If you have questions regarding this custom layout, feel free to close this overlay and explore the codebase layouts directly!
        </p>
      </div>
      <div class="text-end pt-2">
        <a href="#" class="btn-custom-gold text-decoration-none py-2 px-4">Dismiss</a>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Additional inline scoping if required */
</style>