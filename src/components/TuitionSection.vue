<script setup>
defineProps({
  lang: { type: String, required: true },
  copy: { type: Object, required: true },
})
</script>

<template>
  <section class="section tuition-section" id="tuition">
    <div class="container">
      <div class="section-heading">
        <span class="eyebrow">{{ copy.tuitionEyebrow }}</span>
        <h2>{{ copy.tuitionTitle }}<br /><em>{{ copy.tuitionEm }}</em></h2>
        <div class="heading-rule"></div>
      </div>
      <p class="lead">{{ copy.tuitionDesc }}</p>

      <div class="tuition-grid">
        <article v-for="fee in copy.tuitionFees" :key="fee[0]" class="tuition-card">
          <span class="tuition-label">{{ fee[0] }}</span>
          <strong class="tuition-amount">{{ fee[1] }}</strong>
        </article>
      </div>

      <h3>{{ copy.paymentTitle }}</h3>
      <p>{{ copy.paymentDesc }}</p>
    </div>
  </section>
</template>
<style scoped>
.tuition-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 16px;
  margin: 24px 0 32px;
}

.tuition-card {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 24px;
  border: 1px solid #e3e6ee;
  border-radius: 12px;
}

.tuition-label {
  color: #6b7280;
}

.tuition-amount {
  font-size: 1.4rem;
  color: #b41f32;
}
</style>
