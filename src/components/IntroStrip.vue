
<script setup>
defineProps({
  lang: { type: String, required: true },
  copy: { type: Object, required: true },
})
</script>

<template>
  <section class="intro-strip">
    <div class="container intro-grid">

      <div class="intro-label">
        {{ copy.introTitle }}
      </div>

      <p>
        {{ copy.intro }}
      </p>

      <a href="#about" class="text-link">
        {{ lang === 'id' ? 'Tentang kampus' : 'About campus' }}
        <span aria-hidden="true">&#8599;</span>
      </a>

    </div>
  </section>
</template>

<style scoped>

/* INTRO SECTION */

.intro-strip {
  background: #F5F6F8;
  border-bottom: 1px solid #E1E5EA;
}

/* INTRO LABEL */

.intro-strip .intro-label {
  color: #BD1F35;
  font-family: 'Manrope', sans-serif;
  font-size: 12px;
  font-weight: 800;
  letter-spacing: 0.12em;
  line-height: 1.8;
}

/* INTRO PARAGRAPH */

.intro-strip .intro-grid p {
  color: #10243D;
  font-family: 'Manrope', sans-serif;
  font-size: 16px;
  font-weight: 400;
  line-height: 1.8;
  margin: 0;
  max-width: 680px;
}

/* INTRO LINK */

.intro-strip .text-link {
  color: #BD1F35;
  font-family: 'Manrope', sans-serif;
  font-size: 14px;
  font-weight: 700;
  text-decoration: none;
  transition: color 0.25s ease;
}

.intro-strip .text-link:hover {
  color: #10243D;
}

/* TABLET AND MOBILE */

@media (max-width: 820px) {
  .intro-strip .intro-grid {
    gap: 13px;
  }

  .intro-strip .intro-grid p {
    max-width: none;
    font-size: 16px;
  }

  .intro-strip .text-link {
    justify-self: start;
  }
}

</style>
