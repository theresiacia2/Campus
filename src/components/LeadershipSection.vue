<script setup>
defineProps({
  lang: { type: String, required: true },
  copy: { type: Object, required: true },
})
</script>

<template>
  <section class="section leadership-section" id="leadership">
    <div class="container">
      <div class="section-heading">
        <span class="eyebrow">{{ copy.leadershipEyebrow }}</span>
        <h2>{{ copy.leadershipTitle }}<br /><em>{{ copy.leadershipEm }}</em></h2>
        <div class="heading-rule"></div>
      </div>
      <p class="lead">{{ copy.leadershipDesc }}</p>
      <div class="leaders-grid">
        <article v-for="leader in copy.leaders" :key="leader[0]" class="leader-card">
          <div class="leader-photo"></div>
          <h3>{{ leader[0] }}</h3>
          <p>{{ leader[1] }}</p>
        </article>
      </div>
    </div>
  </section>
</template>
