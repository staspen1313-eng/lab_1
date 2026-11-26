<script setup lang="ts">
import { ref } from 'vue'
import QuoteDisplay from './components/QuoteDisplay.vue'
import QuotesList from './components/QuotesList.vue'
import type { Quote } from './types/quote'

const quotes = ref<Quote[]>([
  {
    id: 1,
    text: 'Єдиний спосіб робити велику роботу — любити те, що ти робиш.',
    author: 'Стів Джобс',
  },
  {
    id: 2,
    text: 'Подорож у тисячу миль починається з першого кроку.',
    author: 'Лао-цзи',
  },
  {
    id: 3,
    text: 'Успіх — це здатність рухатися від невдачі до невдачі, не втрачаючи ентузіазму.',
    author: 'Вінстон Черчилль',
  },
])

const currentQuote = ref<Quote | null>(null)
const newQuoteText = ref('')
const newQuoteAuthor = ref('')
const formError = ref('')
let nextQuoteId = quotes.value.length + 1

function showRandomQuote(): void {
  if (quotes.value.length === 0) {
    return
  }

  const randomIndex = Math.floor(Math.random() * quotes.value.length)
  const quote = quotes.value[randomIndex]

  if (quote) {
    currentQuote.value = quote
  }
}

function addQuote(): void {
  const text = newQuoteText.value.trim()
  const author = newQuoteAuthor.value.trim()
  formError.value = ''

  if (!text || !author) {
    formError.value = 'Заповніть текст цитати та ім’я автора.'
    return
  }

  const quote: Quote = {
    id: nextQuoteId,
    text,
    author,
  }

  nextQuoteId += 1
  quotes.value.push(quote)
  currentQuote.value = quote
  newQuoteText.value = ''
  newQuoteAuthor.value = ''
}
</script>

<template>
  <main class="page-shell">
    <div class="app-layout">
      <section class="generator" aria-labelledby="page-title">
        <header class="page-header">
          <p class="eyebrow">Трохи натхнення</p>
          <h1 id="page-title">Генератор цитат</h1>
          <p class="intro">
            Випадкова думка, яка може стати початком чогось нового.
          </p>
        </header>

        <div class="quote-stage">
          <QuoteDisplay v-if="currentQuote" :quote="currentQuote" />
          <div v-else class="welcome-message" role="status">
            <span class="welcome-icon" aria-hidden="true">✦</span>
            <p>Натисніть кнопку, щоб отримати цитату.</p>
          </div>
        </div>

        <button class="primary-button" type="button" @click="showRandomQuote">
          <span aria-hidden="true">↻</span>
          Нова цитата
        </button>

        <form class="quote-form" @submit.prevent="addQuote">
          <div class="form-heading">
            <p class="eyebrow">Ваша черга</p>
            <h2>Додати цитату</h2>
          </div>

          <label for="quote-text">Текст цитати</label>
          <textarea
            id="quote-text"
            v-model="newQuoteText"
            name="quote-text"
            placeholder="Введіть цитату"
            rows="3"
            @input="formError = ''"
            required
          ></textarea>

          <label for="quote-author">Автор</label>
          <input
            id="quote-author"
            v-model="newQuoteAuthor"
            name="quote-author"
            type="text"
            placeholder="Ім'я автора"
            @input="formError = ''"
            required
          />

          <p v-if="formError" class="form-error" role="alert">{{ formError }}</p>
          <button class="secondary-button" type="submit">Додати до списку</button>
        </form>
      </section>

      <aside class="list-panel">
        <QuotesList :quotes="quotes" />
      </aside>
    </div>
  </main>
</template>

<style>
:root {
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI',
    sans-serif;
  color: #23332d;
  background: #f5f2eb;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  font-optical-sizing: auto;
  font-weight: 400;
}

* {
  box-sizing: border-box;
}

body {
  min-width: 320px;
  min-height: 100vh;
  margin: 0;
}

button,
input,
textarea {
  font: inherit;
}

button:focus-visible,
input:focus-visible,
textarea:focus-visible {
  outline: 3px solid #bd7953;
  outline-offset: 3px;
}

.page-shell {
  min-height: 100vh;
  padding: clamp(1.25rem, 5vw, 4.5rem) 1.25rem;
  background:
    radial-gradient(ellipse at 9% 12%, rgb(189 121 83 / 10%), transparent 25rem),
    #f5f2eb;
}

.app-layout {
  display: grid;
  width: min(100%, 70rem);
  margin: 0 auto;
  gap: 2rem;
  grid-template-columns: minmax(0, 1.4fr) minmax(17rem, 0.8fr);
  align-items: start;
}

.generator {
  min-width: 0;
}

.page-header {
  margin-bottom: 2rem;
}

.eyebrow {
  margin: 0 0 0.5rem;
  color: #bd7953;
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
}

h1,
.form-heading h2 {
  margin: 0;
  font-family: Georgia, 'Times New Roman', serif;
  font-weight: 500;
  letter-spacing: -0.035em;
}

h1 {
  font-size: clamp(2.4rem, 6vw, 4rem);
}

.intro {
  max-width: 34rem;
  margin: 0.75rem 0 0;
  color: #69746e;
  font-size: 1.05rem;
  line-height: 1.6;
}

.quote-stage {
  min-height: 15rem;
}

.welcome-message {
  display: grid;
  min-height: 15rem;
  padding: 2rem;
  color: #69746e;
  background: rgb(255 254 250 / 58%);
  border: 1px dashed #d8d2c5;
  border-radius: 1.25rem;
  text-align: center;
  place-content: center;
  justify-items: center;
}

.welcome-message p {
  margin: 0.75rem 0 0;
}

.welcome-icon {
  color: #bd7953;
  font-size: 1.75rem;
}

.primary-button,
.secondary-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.6rem;
  min-height: 3rem;
  padding: 0.75rem 1.25rem;
  border: 0;
  border-radius: 0.75rem;
  cursor: pointer;
  font-weight: 700;
  transition:
    background-color 160ms ease,
    transform 160ms ease;
}

.primary-button {
  margin-top: 1rem;
  color: #fffefa;
  background: #31483d;
}

.primary-button span {
  font-size: 1.2rem;
}

.primary-button:hover,
.secondary-button:hover {
  transform: translateY(-1px);
}

.primary-button:hover {
  background: #25392f;
}

.quote-form {
  display: grid;
  margin-top: 2.5rem;
  padding-top: 1.75rem;
  border-top: 1px solid #ded9ce;
  gap: 0.65rem;
}

.form-heading {
  margin-bottom: 0.5rem;
}

.form-heading h2 {
  font-size: 1.7rem;
}

.quote-form label {
  margin-top: 0.35rem;
  color: #46564e;
  font-size: 0.9rem;
  font-weight: 600;
}

.quote-form input,
.quote-form textarea {
  width: 100%;
  padding: 0.8rem 0.9rem;
  color: #23332d;
  background: #fffefa;
  border: 1px solid #dcd7cb;
  border-radius: 0.65rem;
}

.quote-form textarea {
  resize: vertical;
}

.quote-form input::placeholder,
.quote-form textarea::placeholder {
  color: #9a9f99;
}

.secondary-button {
  justify-self: start;
  margin-top: 0.4rem;
  color: #31483d;
  background: #e4e9e2;
}

.secondary-button:hover {
  background: #d7e0d6;
}

.form-error {
  margin: 0;
  color: #a13d32;
  font-size: 0.9rem;
}

.list-panel {
  position: sticky;
  top: 2rem;
}

@media (max-width: 760px) {
  .app-layout {
    max-width: 42rem;
    grid-template-columns: 1fr;
  }

  .list-panel {
    position: static;
  }
}
</style>
