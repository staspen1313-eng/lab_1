<script setup lang="ts">
import type { Quote } from '../types/quote'

defineProps<{
  quote: Quote
}>()
</script>

<template>
  <article class="quote-card" aria-live="polite">
    <span class="quote-mark" aria-hidden="true">“</span>
    <blockquote>{{ quote.text }}</blockquote>
    <p class="quote-author">{{ quote.author }}</p>
  </article>
</template>

<style scoped>
.quote-card {
  position: relative;
  padding: 2rem;
  overflow: hidden;
  color: #23332d;
  background: #fffefa;
  border: 1px solid #e8e4d9;
  border-radius: 1.25rem;
  box-shadow: 0 1rem 2.5rem rgb(44 53 46 / 7%);
}

.quote-mark {
  display: block;
  height: 2.75rem;
  color: #bd7953;
  font-family: Georgia, serif;
  font-size: 5rem;
  line-height: 1;
}

blockquote {
  margin: 0.75rem 0 1.5rem;
  font-family: Georgia, 'Times New Roman', serif;
  font-size: clamp(1.35rem, 3vw, 2rem);
  line-height: 1.5;
}

.quote-author {
  margin: 0;
  color: #69746e;
  font-size: 0.95rem;
  font-weight: 600;
}
</style>
