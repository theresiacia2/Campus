<script setup>
defineProps({
  lang: { type: String, required: true },
  copy: { type: Object, required: true },
})
</script>

<template>
  <section class="hero hero-video" id="home" aria-label="Video profil President University">
    <div class="container hero-video-layout">
      <div class="hero-video-copy">
        <span class="hero-kicker">
          <i></i>{{ copy.videoEyebrow }}
        </span>

        <h1>
  {{ copy.videoTitle }}<br />
  <em class="hero-brand-name">
    <span class="brand-president">President</span>
    <span class="brand-university">University</span>
  </em>
</h1>

        <p>{{ copy.videoDesc }}</p>

        <div class="hero-actions">
          <a class="button button-red" href="#programs">
            {{ copy.explore }} <span aria-hidden="true">↗</span>
          </a>

          <a class="button button-outline" href="#about">
            {{ copy.aboutBtn }}
          </a>
        </div>
      </div>

      <div class="hero-video-side">
        <div class="hero-video-label">
          <span>{{ lang === 'id' ? 'VIDEO PROFIL RESMI' : 'OFFICIAL PROFILE VIDEO' }}</span>
          <span> PRESIDENT UNIVERSITY</span>
        </div>

        <div class="hero-video-media">
          <iframe
            src="https://www.youtube-nocookie.com/embed/_3G-PYCVuKs?autoplay=1&mute=1&loop=1&playlist=_3G-PYCVuKs&controls=1&playsinline=1&rel=0&modestbranding=1"
            title="Video profil President University"
            allow="autoplay; accelerometer; encrypted-media; gyroscope; picture-in-picture; web-share"
            referrerpolicy="strict-origin-when-cross-origin"
            allowfullscreen
          ></iframe>
        </div>

        <p class="hero-video-caption">
          {{ lang === 'id'
            ? 'Kenali lingkungan kampus dan kehidupan akademik President University melalui video profil berikut.'
            : 'Explore the campus environment and academic life at President University through this profile video.' }}
        </p>
      </div>
    </div>

    <a
      class="hero-scroll-cue"
      href="#about"
      :aria-label="lang === 'id' ? 'Lanjut ke halaman' : 'Scroll to content'"
    >
      <span></span>
    </a>
  </section>
</template>
