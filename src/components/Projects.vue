<template>
  <section class="py-5" id="projects">
    <div class="text-center mb-5">
      <div class="h2 text-uppercase text-gold fw-bold glow-gold mb-2 section-title">
        <h2>My Projects</h2>
      </div>
    </div>
    
    <div v-for="(group, index) in chunkedProjects" :key="index" class="row row-cols-1 row-cols-sm-2 row-cols-md-3 g-4 text-center gy-5 mb-4">
      <ProjectCard v-for="project in group" :key="project.id" :project="project" />
    </div>
  </section>
</template>

<script setup>
import { computed } from 'vue';
import ProjectCard from './ProjectCard.vue';
import projectsData from '../data/projects.json';

const chunkSize = 3;
const chunkedProjects = computed(() => {
  const chunks = [];
  for (let i = 0; i < projectsData.length; i += chunkSize) {
    chunks.push(projectsData.slice(i, i + chunkSize));
  }
  return chunks;
});
</script>