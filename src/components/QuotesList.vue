<script setup lang="ts">
import type { Quote } from '../types/quote'

defineProps<{
  quotes: Quote[]
}>()
</script>

<template>
  <section class="quotes-section" aria-labelledby="quotes-heading">
    <div class="section-heading">
      <div>
        <p class="eyebrow">Колекція</p>
        <h2 id="quotes-heading">Усі цитати</h2>
      </div>
      <span class="quote-count">{{ quotes.length }}</span>
    </div>

    <ul v-if="quotes.length" class="quotes-list">
      <li v-for="quote in quotes" :key="quote.id" class="quote-item">
        <p class="quote-text">“{{ quote.text }}”</p>
        <p class="quote-author">{{ quote.author }}</p>
      </li>
    </ul>
    <p v-else class="empty-list">Список цитат поки порожній.</p>
  </section>
</template>

<style scoped>
.quotes-section {
  padding: 1.75rem;
  background: rgb(255 254 250 / 75%);
  border: 1px solid #e8e4d9;
  border-radius: 1.25rem;
}

.section-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 1rem;
}

.eyebrow {
  margin: 0 0 0.25rem;
  color: #bd7953;
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

h2 {
  margin: 0;
  font-family: Georgia, 'Times New Roman', serif;
  font-size: 1.5rem;
  font-weight: 500;
}

.quote-count {
  display: grid;
  width: 2.25rem;
  height: 2.25rem;
  color: #fffefa;
  background: #31483d;
  border-radius: 50%;
  font-size: 0.85rem;
  font-weight: 700;
  place-items: center;
}

.quotes-list {
  display: grid;
  gap: 0.75rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.quote-item {
  padding: 1rem 0;
  border-top: 1px solid #ece8df;
}

.quote-text {
  margin: 0 0 0.5rem;
  line-height: 1.55;
}

.quote-author,
.empty-list {
  margin: 0;
  color: #69746e;
  font-size: 0.9rem;
}

.empty-list {
  padding-top: 1rem;
  border-top: 1px solid #ece8df;
}
</style>
