<script setup>
defineProps({
  lang: { type: String, required: true },
  copy: { type: Object, required: true },
})
</script>

<template>
  <section class="section admission-section" id="admission">
    <div class="container">
      <div class="section-heading">
        <span class="eyebrow">{{ copy.admissionEyebrow }}</span>
        <h2>{{ copy.admissionTitle }}<br /><em>{{ copy.admissionEm }}</em></h2>
        <div class="heading-rule"></div>
      </div>
      <p class="lead">{{ copy.admissionDesc }}</p>

      <h3>{{ copy.admissionRoutesTitle }}</h3>
      <div class="admission-grid">
        <article v-for="route in copy.admissionRoutes" :key="route[0]" class="admission-card">
          <h4>{{ route[0] }}</h4>
          <p>{{ route[1] }}</p>
        </article>
      </div>

      <h3>{{ copy.requirementsTitle }}</h3>
      <ul class="requirements-list">
        <li v-for="item in copy.requirements" :key="item">{{ item }}</li>
      </ul>

      <h3>{{ copy.scholarshipTitle }}</h3>
      <p>{{ copy.scholarshipDesc }}</p>
    </div>
  </section>
</template>
