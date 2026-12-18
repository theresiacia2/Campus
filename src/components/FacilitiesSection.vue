<script setup>
import { computed } from 'vue'
import { getFacilities } from '../data/content'

const props = defineProps({
  lang: { type: String, required: true },
  copy: { type: Object, required: true },
})

const facilities = computed(() => getFacilities(props.lang))
</script>

<template>
  <section class="section facilities-section" id="facilities">
    <div class="container">

      <!-- JUDUL SECTION -->
      <div class="section-topline">
        <div class="section-heading">
          <span class="eyebrow">
            {{ copy.facilityEyebrow }}
          </span>

          <h2>
            {{ copy.facilityTitle }}<br />
            <span class="facility-title-accent">
              {{ copy.facilityEm }}
            </span>
          </h2>
        </div>

        <p class="section-description">
          {{ copy.facilityDesc }}
        </p>
      </div>

      <!-- DAFTAR FASILITAS -->
      <div class="facility-grid">

        <article
          v-for="(facility, index) in facilities"
          :key="facility.name"
          class="facility-card"
        >
          <!-- GAMBAR FASILITAS -->
          <div
            class="image-button facility-image"
            :aria-label="facility.name"
          >
            <img
              :src="facility.image"
              :alt="facility.name"
              loading="lazy"
            />

            <span class="zoom-hint">＋</span>
          </div>

          <!-- INFORMASI FASILITAS -->
          <div class="facility-caption">

            <div>
              <span>0{{ index + 1 }}</span>
              <h3>{{ facility.name }}</h3>
            </div>

            <p>{{ facility.detail }}</p>

          </div>
        </article>

      </div>
    </div>
  </section>
</template>

<style scoped>

/* =====================================
   SECTION HEADING
===================================== */

.facilities-section .eyebrow {
  display: inline-block;
  color: #BD1F35;
  font-family: 'Manrope', sans-serif;
  font-size: 20px;
  font-weight: 700;
  letter-spacing: 0.12em;
  margin-bottom: 12px;
}

.facilities-section .section-heading h2 {
  color: #10243D;
  font-family: 'Manrope', sans-serif;
  font-size: clamp(42px, 4.5vw, 60px);
  font-weight: 800;
  line-height: 1.15;
}

.facilities-section .facility-title-accent {
  color: #BD1F35;
  font-family: 'Manrope', sans-serif;
  font-style: normal;
  font-weight: 800;
}

/* =====================================
   SECTION DESCRIPTION
===================================== */

.facilities-section .section-description {
  color: #10243D;
  font-family: 'Manrope', sans-serif;
  font-size: 16px;
  line-height: 1.8;
}

/* =====================================
   FACILITY CARD
===================================== */

.facilities-section .facility-card {
  background: #FFFFFF;
  overflow: hidden;
  transition: transform 0.3s ease,
              box-shadow 0.3s ease;
}

.facilities-section .facility-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 28px rgba(16, 36, 61, 0.09);
}

/* =====================================
   FACILITY IMAGE
===================================== */

.facilities-section .facility-image {
  position: relative;
  overflow: hidden;
}

.facilities-section .facility-image img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.facilities-section .facility-card:hover
.facility-image img {
  transform: scale(1.04);
}

/* ZOOM ICON */

.facilities-section .zoom-hint {
  color: #FFFFFF;
  font-size: 24px;
}

/* =====================================
   FACILITY CAPTION
===================================== */

.facilities-section .facility-caption {
  padding: 20px;
  background: #FFFFFF;
}

.facilities-section .facility-caption > div {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 10px;
}

/* FACILITY NUMBER */

.facilities-section .facility-caption > div > span {
  color: #BD1F35;
  font-family: 'Manrope', sans-serif;
  font-size: 20px;
  font-weight: 700;
}

/* FACILITY NAME */

.facilities-section .facility-caption h3 {
  color: #10243D;
  font-family: 'Manrope', sans-serif;
  font-size: 20px;
  font-weight: 700;
  line-height: 1.5;
}

/* FACILITY DESCRIPTION */

.facilities-section .facility-caption p {
  color: #10243D;
  font-family: 'Manrope', sans-serif;
  font-size: 16px;
  line-height: 1.7;
}

/* =====================================
   RESPONSIVE TABLET
===================================== */

@media (max-width: 820px) {
  .facilities-section .section-heading h2 {
    font-size: 42px;
  }
}

/* =====================================
   RESPONSIVE MOBILE
===================================== */

@media (max-width: 560px) {
  .facilities-section .eyebrow {
    font-size: 16px;
  }

  .facilities-section .section-heading h2 {
    font-size: 42px;
  }

  .facilities-section .facility-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 12px;
  }

  .facilities-section .facility-card {
    min-width: 0;
  }

  .facilities-section .facility-caption {
    padding: 12px;
  }

  .facilities-section .facility-caption > div {
    flex-direction: column;
    align-items: flex-start;
    gap: 4px;
  }

  .facilities-section .facility-caption > div > span {
    font-size: 16px;
  }

  .facilities-section .facility-caption h3 {
    font-size: 15px;
    line-height: 1.4;
    white-space: normal;
    overflow-wrap: anywhere;
  }

  .facilities-section .facility-caption p {
    font-size: 14px;
    line-height: 1.6;
  }
}
</style>