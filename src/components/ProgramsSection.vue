<script setup>
defineProps({
  lang: { type: String, required: true },
  copy: { type: Object, required: true },
})

const programLinks = [
  'https://pekanbaru.president.ac.id/study-program/sylabus/4235-information-system',
  'https://pekanbaru.president.ac.id/study-program/sylabus/1246-informatics',
]
</script>

<template>
  <section class="section aini-programs-section" id="programs">
    <div class="container">
      <header class="aini-programs-heading">
        <div>
          <span class="eyebrow">{{ copy.programsEyebrow }}</span>

          <h2>
            {{ copy.programsTitle }}<br />
            <em>{{ copy.programsEm }}</em>
          </h2>
        </div>

        <p>{{ copy.programsDesc }}</p>
      </header>

      <div class="aini-program-list">
        <article
          v-for="(program, index) in copy.programs"
          :key="program[0]"
          class="aini-program-card"
          :class="{ 'aini-program-card-reverse': index % 2 === 1 }"
        >
          <div class="aini-program-visual">
            <img
              :src="index === 0
                ? '/images/program-information-systems.jpg'
                : '/images/program-informatics.jpg'"
              :alt="program[0]"
              loading="lazy"
            />
          </div>

          <div class="aini-program-content">
            <span class="aini-program-category">
              {{ lang === 'id' ? 'FAKULTAS ILMU KOMPUTER' : 'FACULTY OF COMPUTING' }}
            </span>

            <h3>{{ program[0] }}</h3>

            <p>{{ program[1] }}</p>

            <a
              class="aini-program-link"
              :href="programLinks[index]"
              target="_blank"
              rel="noopener noreferrer"
            >
              {{ program[2] }}
              <span aria-hidden="true">↗</span>
            </a>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>
