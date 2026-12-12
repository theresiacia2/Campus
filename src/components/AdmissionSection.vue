
<script setup>
const props = defineProps({
  lang: { type: String, default: 'id' },
  copy: { type: Object, default: () => ({}) },
})
</script>

<template>
  <section id="admission" class="admission-section">
    <div class="admission-container">
      <p class="eyebrow">{{ copy.admissionEyebrow }}</p>

      <h2>
        {{ copy.admissionTitle }}
        <span>{{ copy.admissionEm }}</span>
      </h2>

      <p class="description">{{ copy.admissionDesc }}</p>

      <div class="routes-grid">
        <article v-for="(route, index) in copy.routes" :key="route">
          <span class="route-number">0{{ index + 1 }}</span>
          <h3>{{ route }}</h3>
          <p>{{ copy.routeDesc[index] }}</p>
        </article>
      </div>

      <div class="admission-links">
        <a
          href="https://pekanbaru.president.ac.id/"
          target="_blank"
          rel="noopener noreferrer"
        >
          {{ copy.admissionLink }}
        </a>

        <a
          href="https://pekanbaru.president.ac.id/"
          target="_blank"
          rel="noopener noreferrer"
        >
          {{ copy.scholarship }}
        </a>
      </div>
    </div>
  </section>
</template>

<style scoped>
.admission-section {
  padding: 80px 24px;
  background: white;
  color: #0d2038;
}

.admission-container {
  max-width: 1100px;
  margin: auto;
}

.eyebrow {
  color: #b51f32;
  font-size: 13px;
  font-weight: 800;
  letter-spacing: 1.5px;
}

h2 {
  font-size: 36px;
  font-weight: 800;
  margin: 12px 0;
}

h2 span {
  color: #b51f32;
}

.description {
  color: #64748b;
  line-height: 1.7;
  max-width: 650px;
}

.routes-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
  margin: 35px 0;
}

.routes-grid article {
  padding: 24px;
  border: 1px solid #e4e8ee;
  border-radius: 16px;
}

.route-number {
  color: #b51f32;
  font-weight: 800;
}

.routes-grid h3 {
  margin: 14px 0 8px;
}

.routes-grid p {
  color: #64748b;
  font-size: 14px;
  line-height: 1.6;
}

.admission-links {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
}

.admission-links a {
  padding: 12px 20px;
  background: #b51f32;
  color: white;
  text-decoration: none;
  border-radius: 8px;
  font-weight: 700;
}

@media (max-width: 600px) {
  h2 {
    font-size: 28px;
  }
}
</style>
