
<script setup>
import { computed, ref } from 'vue'
import { getNews } from '../data/content'

const props = defineProps({
  lang: { type: String, required: true },
  copy: { type: Object, required: true },
})

const news = computed(() => getNews(props.lang))
const newsTrack = ref(null)

function scrollNews(direction) {
  const track = newsTrack.value
  if (!track) return

  const card = track.querySelector('.news-card')
  const gap = parseFloat(getComputedStyle(track).gap) || 22

  const distance = card
    ? card.getBoundingClientRect().width + gap
    : track.clientWidth * 0.8

  track.scrollBy({
    left: direction * distance,
    behavior: 'smooth',
  })
}
</script>

<template>
  <section class="section news-section" id="news">
    <div class="container">

      <!-- SECTION HEADING -->
      <div class="section-topline">
        <div class="section-heading">
          <span class="eyebrow">{{ copy.newsEyebrow }}</span>

          <h2>
            {{ copy.newsTitle }}<br />
            <span class="news-title-accent">
              {{ copy.newsEm }}
            </span>
          </h2>
        </div>

        <a
          class="text-link all-news"
          href="https://pekanbaru.president.ac.id/id/berita-acara"
          target="_blank"
          rel="noopener noreferrer"
        >
          {{ copy.allNews }} <span>↗</span>
        </a>
      </div>

      <!-- SECTION DESCRIPTION -->
      <p class="section-description news-intro">
        {{ copy.newsDesc }}
      </p>

      <!-- NEWS CAROUSEL -->
      <div class="news-carousel">

        <!-- LEFT AND RIGHT ARROWS -->
        <div class="news-carousel-controls">

          <button
            type="button"
            class="news-arrow news-arrow-prev"
            @click="scrollNews(-1)"
            :aria-label="lang === 'id' ? 'Berita sebelumnya' : 'Previous news'"
          >
            ←
          </button>

          <button
            type="button"
            class="news-arrow news-arrow-next"
            @click="scrollNews(1)"
            :aria-label="lang === 'id' ? 'Berita berikutnya' : 'Next news'"
          >
            →
          </button>

        </div>

        <!-- NEWS CARDS -->
        <div
          ref="newsTrack"
          class="news-grid"
          role="region"
          aria-label="News and activities"
          tabindex="0"
        >
          <article
            v-for="item in news"
            :key="item.title"
            class="news-card"
          >

            <div class="news-image">
              <img
                :src="item.image"
                :alt="item.title"
                loading="lazy"
              />
            </div>

            <div class="news-info">
              <time>{{ item.date }}</time>

              <h3>{{ item.title }}</h3>

              <p>{{ item.text }}</p>
            </div>

          </article>
        </div>

      </div>
    </div>
  </section>
</template>

<style scoped>

/* =================================
   SECTION HEADING
================================= */

.news-section .section-heading h2 {
  color: #10243D;
  font-family: 'Manrope', sans-serif;
  font-size: clamp(42px, 4.5vw, 60px);
  font-weight: 800;
  line-height: 1.15;
  font-style: normal;
}

.news-section .news-title-accent {
  color: #BD1F35;
  font-family: 'Manrope', sans-serif;
  font-style: normal;
  font-weight: 800;
}

/* EYEBROW */

.news-section .eyebrow {
  color: #BD1F35;
  font-family: 'Manrope', sans-serif;
  font-size: 16px;
  font-weight: 700;
  letter-spacing: 0.12em;
}

/* SECTION DESCRIPTION */

.news-section .news-intro {
  color: #10243D;
  font-family: 'Manrope', sans-serif;
  font-size: 16px;
  line-height: 1.8;
}

/* ALL NEWS LINK */

.news-section .all-news {
  color: #BD1F35;
  font-family: 'Manrope', sans-serif;
  font-size: 16px;
  font-weight: 700;
  text-decoration: none;
}

/* =================================
   NEWS CAROUSEL
================================= */

.news-section .news-carousel {
  width: 100%;
  margin-top: 20px;
  position: relative;
}

/* =================================
   ARROW POSITION
   PANAH BERADA DI SISI FOTO
================================= */

.news-section .news-carousel-controls {
  position: absolute;
  top: 118px;
  left: 12px;
  right: 12px;

  z-index: 10;

  display: flex;
  align-items: center;
  justify-content: space-between;

  margin: 0;
  padding: 0;

  pointer-events: none;
}

/* =================================
   ARROW BUTTON
================================= */

.news-section .news-arrow {
  width: 46px;
  height: 46px;

  display: flex;
  justify-content: center;
  align-items: center;

  border: 1px solid #10243D;
  border-radius: 50%;

  background: #ffffff;
  color: #10243D;

  font-family: Arial, sans-serif;
  font-size: 25px;
  font-weight: 400;
  line-height: 1;

  cursor: pointer;
  pointer-events: auto;

  transition: all 0.25s ease;
}

.news-section .news-arrow:hover {
  background: #10243D;
  border-color: #10243D;
  color: #ffffff;
}

.news-section .news-arrow:focus-visible {
  outline: 3px solid #BD1F35;
  outline-offset: 3px;
}

/* =================================
   HORIZONTAL SLIDER
================================= */

.news-section .news-grid {
  display: flex;
  gap: 22px;

  overflow-x: auto;
  overflow-y: hidden;

  padding: 8px 2px 18px;

  scroll-snap-type: x mandatory;
  scroll-behavior: smooth;

  -webkit-overflow-scrolling: touch;

  scrollbar-width: thin;
  scrollbar-color: #10243D #e8ebef;
}

/* NEWS CARD */

.news-section .news-card {
  flex: 0 0 clamp(260px, 32%, 340px);
  min-width: 0;
  scroll-snap-align: start;
}

/* =================================
   NEWS IMAGE
================================= */

.news-section .news-image {
  width: 100%;
  overflow: hidden;
}

.news-section .news-image img {
  display: block;
  width: 100%;
  height: 220px;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.news-section .news-card:hover .news-image img {
  transform: scale(1.04);
}

/* =================================
   CARD INFORMATION
================================= */

.news-section .news-info {
  padding: 20px;
  background: #ffffff;
}

/* DATE */

.news-section .news-info time {
  display: block;
  color: #BD1F35;
  font-family: 'Manrope', sans-serif;
  font-size: 20px;
  font-weight: 700;
  line-height: 1.4;
  margin-bottom: 9px;
}

/* CARD TITLE */

.news-section .news-info h3 {
  color: #10243D;
  font-family: 'Manrope', sans-serif;
  font-size: 20px;
  font-weight: 700;
  line-height: 1.5;
  margin-bottom: 12px;
}

/* CARD DESCRIPTION */

.news-section .news-info p {
  color: #10243D;
  font-family: 'Manrope', sans-serif;
  font-size: 16px;
  line-height: 1.7;
}

/* =================================
   RESPONSIVE TABLET
================================= */

@media (max-width: 820px) {

  .news-section .news-card {
    flex-basis: 45%;
  }

}

/* =================================
   RESPONSIVE MOBILE
================================= */

@media (max-width: 600px) {

  .news-section .section-heading h2 {
    font-size: 42px;
  }

  .news-section .news-grid {
    gap: 16px;
  }

  .news-section .news-card {
    flex-basis: 82%;
  }

  .news-section .news-image img {
    height: 190px;
  }

  .news-section .news-carousel-controls {
    top: 103px;
    left: 10px;
    right: 10px;
  }

  .news-section .news-arrow {
    width: 38px;
    height: 38px;
    font-size: 21px;
  }

  .news-section .news-info {
    padding: 16px;
  }

  .news-section .news-info time,
  .news-section .news-info h3 {
    font-size: 20px;
  }

  .news-section .news-info p {
    font-size: 15px;
  }
}

</style>
