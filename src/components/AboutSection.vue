<script setup>
defineProps({
  lang: { type: String, required: true },
  copy: { type: Object, required: true },
})
</script>

<template>
  <section class="section aini-about-section" id="about">
    <div class="container">
      <div class="aini-about-layout">
        <div class="aini-about-heading">
          <span class="eyebrow">{{ copy.aboutEyebrow }}</span>

          <h2 class="aini-about-title">
  {{ copy.aboutTitle }}

  <span class="aini-about-brand">
    <span class="brand-president">President</span>
    <span class="brand-university">University</span>
  </span>

  <span class="aini-about-campus">Pekanbaru</span>
</h2>

          <span class="aini-about-rule" aria-hidden="true"></span>
        </div>

        <div class="aini-about-copy">
          <p class="aini-about-lead">{{ copy.aboutLead }}</p>
          <p class="aini-about-description">{{ copy.aboutText }}</p>

          <a class="aini-about-link" href="#history">
            {{ lang === 'id' ? 'Lihat perjalanan kampus' : 'Explore the campus journey' }}
            <span aria-hidden="true">↗</span>
          </a>
        </div>
      </div>

      <div class="aini-vision-panel">
        <div class="aini-vision-mark" aria-hidden="true">P</div>

        <div class="aini-vision-content">
          <span class="aini-vision-eyebrow">{{ copy.vision }}</span>

          <h3>
            {{ copy.visionTitle }}<br />
            <em>{{ copy.visionEm }}</em>
          </h3>

          <p>{{ copy.visionText }}</p>

          <ul v-if="lang === 'id'" class="aini-mission-list">
            <li>Memberikan pendidikan berkualitas tinggi yang mengintegrasikan teori dan praktik.</li>
            <li>Mendorong penelitian dan pengembangan yang inovatif serta berdampak.</li>
            <li>Membangun kemitraan strategis dengan industri, pemerintah, dan lembaga pendidikan.</li>
            <li>Berkomitmen pada pengabdian masyarakat dan kepedulian lingkungan.</li>
            <li>Meningkatkan kompetensi dosen, pegawai, dan kualitas lingkungan belajar.</li>
          </ul>

          <ul v-else class="aini-mission-list">
            <li>Provide high-quality education integrating theory and practice.</li>
            <li>Encourage innovative research and development with meaningful impact.</li>
            <li>Build strategic partnerships with industry, government, and educational institutions.</li>
            <li>Commit to community service and environmental awareness.</li>
            <li>Improve staff competencies and the quality of the learning environment.</li>
          </ul>

          <a
            class="aini-vision-link"
            href="https://pekanbaru.president.ac.id/id/tentang-kami/visi-misi"
            target="_blank"
            rel="noopener noreferrer"
          >
            {{ copy.visionLink }}
            <span aria-hidden="true">↗</span>
          </a>
        </div>
      </div>
    </div>
  </section>
</template>
