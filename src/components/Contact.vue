<template>
  <section id="contact" class="py-5">
    <h2 class="h2 text-uppercase text-gold text-center fw-bold glow-gold mb-5 section-title">
      Contact
    </h2>

    <div class="row g-5 align-items-stretch">
      <!-- Maps -->
      <div class="col-12 col-md-6">
        <div class="position-relative h-100">
          <iframe 
            src="https://www.google.com/maps/embed?pb=!1m14!1m12!1m3!1d7727.602468462715!2d120.4772645!3d14.438615500000013!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!5e0!3m2!1sen!2sph!4v1782411200245!5m2!1sen!2sph" 
            class="contact-map-frame" 
            allowfullscreen="" 
            loading="lazy" 
            referrerpolicy="strict-origin-when-cross-origin"
          ></iframe>
        </div>
      </div>

      <!-- Form -->
      <div class="col-12 col-md-6">
        <div class="contact-form-container">
          <!-- Binds submit event using @submit.prevent to intercept native post -->
          <form @submit.prevent="submitForm" class="h-100 d-flex flex-column justify-content-between gap-3">
            <div class="d-flex flex-column gap-3">
              <!-- Full Name -->
              <div>
                <input 
                  type="text" 
                  name="fullname" 
                  id="fullname" 
                  required 
                  v-model="name"
                  class="form-control form-control-custom-contact" 
                  placeholder="First Name M.I. Last Name"
                >
              </div>

              <!-- Email -->
              <div>
                <input 
                  type="email" 
                  name="email" 
                  id="email" 
                  required 
                  v-model="email"
                  class="form-control form-control-custom-contact" 
                  placeholder="Email"
                >
              </div>

              <!-- Message -->
              <div>
                <textarea  
                  name="message" 
                  id="message" 
                  required 
                  v-model="message"
                  class="form-control form-control-custom-contact textarea-custom-contact" 
                  placeholder="Write your message."
                ></textarea>
              </div>

              <!-- CAPTCHA container (See Task 2 for setup) -->
              <div 
              class="g-recaptcha" 
              data-sitekey="6LfEJHMtAAAAAL75G5dALDGMGmc3t6Yb1by8RQtZ" 
              data-theme="dark"
              data-callback="onCaptchaVerified"
              data-expired-callback="onCaptchaExpired"
              ></div>
            </div>

            <!-- Socials & Submit Button -->
            <div class="contact-bottom-row">
              <div class="contact-social-icons"> 
                <a href="https://www.linkedin.com/in/civib-morilla-79aa20272" class="contact-social-link" aria-label="LinkedIn">
                  <img src="/images/linkedin.svg" class="social-svg-new" alt="LinkedIn">
                </a>
                <a href="https://www.facebook.com/iMvIzY" class="contact-social-link" aria-label="Facebook">
                  <img src="/images/facebook.svg" class="social-svg-new" alt="Facebook">
                </a>
                <a href="https://discord.com/users/civib.morilla_47732" class="contact-social-link" aria-label="Discord">
                  <img src="/images/discord.svg" class="social-svg-new" alt="Discord">
                </a>
                <a href="https://github.com/civibmorilla" class="contact-social-link" aria-label="Github">
                  <img src="/images/github.svg" class="social-svg-new" alt="GitHub">
                </a>
              </div>

              <!-- Submit button with loading state support -->
              <div>
                <button 
                  type="submit" 
                  class="btn-custom-gold border-0" 
                  :disabled="isLoading">
                  {{ isLoading ? 'Sending...' : 'Submit' }}
                </button>
              </div>
            </div>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from "vue";
import { Notyf } from "notyf";

const notyf = new Notyf({
  duration: 4000,
  position: { x: 'right', y: 'top' }
});

const name = ref("");
const email = ref("");
const message = ref("");
const isLoading = ref(false);

const isCaptchaVerified = ref(false);

const onCaptchaVerified = (response) => {
  isCaptchaVerified.value = true;
};

const onCaptchaExpired = () => {
  isCaptchaVerified.value = false;
};

// Expose callbacks globally so the Google reCAPTCHA script can trigger them
if (typeof window !== "undefined") {
  window.onCaptchaVerified = onCaptchaVerified;
  window.onCaptchaExpired = onCaptchaExpired;
}

// Access key from the discussion project
const WEB3FORMS_ACCESS_KEY = "3a59773d-c6de-4454-943b-5957d8b5692b";
const subject = "A User Sent a message from your WebPortfolio";

// Set to true if you are using hCaptcha (free zero-config spam prevention)
const useHCaptcha = ref(true);

const submitForm = async (event) => {
  const submitForm = async (event) => {
  // Check if Google reCAPTCHA has been completed
  if (!isCaptchaVerified.value) {
    notyf.error("Please complete the reCAPTCHA challenge first!");
    return; // Stop the form submission
  }

  isLoading.value = true;
  // ... rest of your fetch submit code ...
};
  isLoading.value = true;
  
  // Capture form data (including captchas if loaded dynamically)
  const formData = new FormData(event.target);
  
  // If sending via JSON (optional fallback)
  const jsonObject = {
    access_key: WEB3FORMS_ACCESS_KEY,
    subject: subject,
    name: name.value,
    email: email.value,
    message: message.value
  };

  // If using hCaptcha/recaptcha via Web3Forms client script, it is easiest to submit FormData
  if (useHCaptcha.value) {
    formData.append("access_key", WEB3FORMS_ACCESS_KEY);
    formData.append("subject", subject);
  }

  try {
    const response = await fetch("https://api.web3forms.com/submit", {
      method: "POST",
      headers: {
        // Only set Accept for JSON response when sending FormData
        Accept: "application/json",
        ...(useHCaptcha.value ? {} : { "Content-Type": "application/json" })
      },
      body: useHCaptcha.value ? formData : JSON.stringify(jsonObject)
    });

    const result = await response.json();

    if (result.success) {
      notyf.success("Message Sent Successfully!");
      // Reset input fields
      name.value = "";
      email.value = "";
      message.value = "";
      
      // Reset verification state
      isCaptchaVerified.value = false;
      
      // Reset Google reCAPTCHA widget
      if (window.grecaptcha) {
        window.grecaptcha.reset();
      }
    } else {
      notyf.error(result.message || "Failed to send message.");
    }
  } catch (error) {
    console.error(error);
    notyf.error("An error occurred. Please try again later.");
  } finally {
    isLoading.value = false;
  }
};
</script>