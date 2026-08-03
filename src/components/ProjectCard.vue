<template>
  <div class="col">
    <div class="glass-card d-flex flex-column justify-content-between">
      <img :src="project.image" class="card-img-top" :alt="project.title">
      <div class="card-body d-flex flex-column">
        <h5 class="card-title text-gold">{{ project.title }}</h5>
        <input type="checkbox" :id="'p' + project.id" class="read-more-state d-none">
        
        <!-- Splitting the text for standard vs read-more block -->
        <p class="card-text text-muted-custom read-more-wrap">
          {{ introductoryText }}
          <span v-if="remainingText" class="read-more-target">{{ remainingText }}</span>
        </p>
        
        <label v-if="remainingText" :for="'p' + project.id" class="read-more-trigger mt-auto"></label>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({
  project: {
    type: Object,
    required: true
  }
});

// Logic to extract first sentence/intro phrase for the "Read More" CSS toggle
const introductoryText = computed(() => {
  const desc = props.project.description;
  const sentenceEndIndex = desc.indexOf('. ');
  if (sentenceEndIndex !== -1) {
    return desc.slice(0, sentenceEndIndex + 1);
  }
  return desc;
});

const remainingText = computed(() => {
  const desc = props.project.description;
  const sentenceEndIndex = desc.indexOf('. ');
  if (sentenceEndIndex !== -1) {
    return desc.slice(sentenceEndIndex + 1);
  }
  return '';
});
</script>