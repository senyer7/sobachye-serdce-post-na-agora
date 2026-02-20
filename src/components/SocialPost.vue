<script setup>
import { ref } from "vue";

const liked = ref(false);
const likes = ref(866);

function toggleLike() {
  liked.value = !liked.value;
  likes.value += liked.value ? 1 : -1;
}

const post = {
  author: "Полиграф Полиграфович Шариков",
  handle: "@sharikov_pp",
  avatar: "Ш",
  time: "2 ч. назад",
  text: `Граждане! Пишу вам из квартиры в Калабуховском доме — семь комнат, между прочим, на одного профессора приходится! Это ж какое неравенство, товарищи! Живёт один, а комнат — как на целую коммуну. А я, между прочим, тоже теперь человек с документами, мне жилплощадь положена по закону.

Профессор Преображенский, конечно, учёный, спору нет. Но зачем ему столовая ОТДЕЛЬНО от кабинета? Зачем смотровая? Я предлагаю: взять и поделить. Справедливо же!

А ещё скажу: кто не работает — тот не ест. Это я вычитал. Только вот Филипп Филиппович целыми днями в своём кабинете сидит. Еду готовит ему Дарья Петровна, а Зина подаёт. Где тут справедливость?

P.S. Если кто знает, куда жаловаться на котов — напишите в личку. Достали.

#СобачьеСердце #Справедливость #КалабуховскийДом #ДолойКотов #Булгаков`,
  comments: 234,
  reposts: "2.3K",
};
</script>

<template>
  <section id="post" class="post-section">
    <h2 class="section-title">Пост в Агора</h2>

    <article class="post-card">
      <div class="post-header">
        <div class="avatar">{{ post.avatar }}</div>
        <div class="author-info">
          <span class="author-name">{{ post.author }}</span>
          <span class="author-handle">{{ post.handle }} · {{ post.time }}</span>
        </div>
      </div>

      <div class="post-body">
        <p
          v-for="(paragraph, i) in post.text.split('\n\n')"
          :key="i"
          class="post-paragraph"
        >
          {{ paragraph }}
        </p>
      </div>

      <div class="post-actions">
        <button
          class="action-btn"
          @click="toggleLike"
          :class="{ active: liked }"
        >
          <svg
            width="18"
            height="18"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
          >
            <path
              d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"
              :fill="liked ? 'currentColor' : 'none'"
            />
          </svg>
          <span>{{ likes }}</span>
        </button>
        <button class="action-btn">
          <svg
            width="18"
            height="18"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
          >
            <path
              d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"
            />
          </svg>
          <span>{{ post.comments }}</span>
        </button>
        <button class="action-btn">
          <svg
            width="18"
            height="18"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
          >
            <path d="M17 1l4 4-4 4" />
            <path d="M3 11V9a4 4 0 0 1 4-4h14" />
            <path d="M7 23l-4-4 4-4" />
            <path d="M21 13v2a4 4 0 0 1-4 4H3" />
          </svg>
          <span>{{ post.reposts }}</span>
        </button>
      </div>
    </article>

    <div id="about" class="about-block">
      <h3 class="about-title">О проекте</h3>
      <p class="about-text">
        Шариков — бывший бездомный пёс, ставший человеком в результате
        экспериментальной операции профессора Преображенского.
      </p>
      <p class="about-text">
        Я выбрал название социальной сети — «Агора», так как это площадь для
        собраний в древних городах.
      </p>
    </div>
  </section>
</template>

<style scoped>
.post-section {
  padding: 24px 0 64px;
}

.section-title {
  font-family: "Unbounded", sans-serif;
  font-weight: 700;
  font-size: 1.35rem;
  margin-bottom: 24px;
  color: #1a1a1a;
}

.post-card {
  background: #fff;
  border: 1px solid #e8e8e8;
  border-radius: 16px;
  padding: 28px;
  margin-bottom: 48px;
}

.post-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
}

.avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: #1a1a1a;
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Unbounded", sans-serif;
  font-weight: 700;
  font-size: 1.1rem;
  flex-shrink: 0;
}

.author-info {
  display: flex;
  flex-direction: column;
}

.author-name {
  font-weight: 600;
  font-size: 0.95rem;
  color: #1a1a1a;
}

.author-handle {
  font-size: 0.8rem;
  color: #999;
}

.post-body {
  margin-bottom: 24px;
}

.post-paragraph {
  font-size: 0.95rem;
  line-height: 1.75;
  color: #333;
  margin-bottom: 16px;
}

.post-paragraph:last-child {
  margin-bottom: 0;
  color: #666;
  font-size: 0.875rem;
}

.post-actions {
  display: flex;
  gap: 24px;
  padding-top: 16px;
  border-top: 1px solid #f0f0f0;
}

.action-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  background: none;
  border: none;
  cursor: pointer;
  color: #999;
  font-family: "Montserrat", sans-serif;
  font-size: 0.825rem;
  font-weight: 500;
  padding: 6px 10px;
  border-radius: 8px;
  transition: all 0.2s;
}

.action-btn:hover {
  background: #f5f5f5;
  color: #555;
}

.action-btn.active {
  color: #e74c3c;
}

.about-block {
  padding-top: 48px;
  border-top: 1px solid #e8e8e8;
}

.about-title {
  font-family: "Unbounded", sans-serif;
  font-weight: 700;
  font-size: 1.15rem;
  margin-bottom: 16px;
  color: #1a1a1a;
}

.about-text {
  font-size: 0.9rem;
  color: #555;
  line-height: 1.75;
  margin-bottom: 12px;
}

.about-text:last-child {
  margin-bottom: 0;
}

@media (max-width: 600px) {
  .post-card {
    padding: 20px;
    border-radius: 12px;
  }
}
</style>
