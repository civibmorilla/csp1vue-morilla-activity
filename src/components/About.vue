<template>
  <section id="about" class="row py-5 align-items-center justify-content-between g-5">
    <div class="col-12 col-md-7 col-lg-6 order-2 order-md-1">
      <div class="d-flex flex-column gap-3">
        <div>
          <span class="badge bg-warning bg-opacity-10 text-gold border border-warning border-opacity-25 py-2 px-3 rounded-pill text-uppercase fw-bold about-badge">
            Full Stack Web Developer
          </span>
        </div>
        <h1 class="display-4 fw-black text-white glow-blue mb-0">Civib Morilla</h1>
        <h2 class="h4 text-primary fw-bold mb-0">About Me</h2>
        <p class="text-muted-custom bio-text mb-2">
          I am an aspiring Full-Stack Web Developer currently enrolled in the Zuitt Bootcamp, where I am building a strong foundation in both front-end and back-end development. Through hands-on projects and continuous learning, I am gaining experience in creating responsive, user-friendly, and functional web applications.
        </p>
        <div class="pt-2">
          <a href="#projects" class="btn-custom-gold">Explore Work</a>
        </div>
      </div>
    </div>
    <div class="col-12 col-md-5 col-lg-5 order-1 order-md-2 text-center">
      <div class="position-relative d-inline-block">
        <div class="position-absolute top-0 start-0 rounded-circle avatar-aura"></div>
        <img 
          src="/images/profile.png" 
          title="Full Stack Web Developer" 
          id="profileimg" 
          alt="Profile" 
          @error="onImgError"
        >
      </div>
    </div>
  </section>
</template>

<script setup>
const onImgError = (event) => {
  event.target.src = 'https://placehold.co/300x300/1c2541/ffb703?text=Civib+Morilla';
};
</script>