<script setup>
defineProps({
  lang: { type: String, required: true },
  copy: { type: Object, required: true },
})

const milestones = [
  {
    year: '1997',
    title: {
      id: 'Gagasan pendirian',
      en: 'The founding idea',
    },
    detail: {
      id: 'Gagasan President University dirumuskan oleh S. D. Darmono bersama Prof. Donald W. Watts.',
      en: 'The concept of President University was formulated by S. D. Darmono and Prof. Donald W. Watts.',
    },
  },
  {
    year: '2001',
    title: {
      id: 'Mulai beroperasi',
      en: 'Operations began',
    },
    detail: {
      id: 'Institusi mulai beroperasi dengan nama Cikarang School of Engineering.',
      en: 'The institution began operating as Cikarang School of Engineering.',
    },
  },
  {
    year: '2004',
    title: {
      id: 'Menjadi universitas',
      en: 'Official university status',
    },
    detail: {
      id: 'President University memperoleh status resmi sebagai universitas pada 16 April 2004.',
      en: 'President University received official university status on 16 April 2004.',
    },
  },
  {
    year: '2022',
    title: {
      id: 'Kerja sama untuk Pekanbaru',
      en: 'Partnership for Pekanbaru',
    },
    detail: {
      id: 'Yayasan Peputra Manggala Nusantara (YPMN) dan Yayasan Pendidikan President University (YPUP) menandatangani perjanjian kerja sama pada 28 November 2022.',
      en: 'Yayasan Peputra Manggala Nusantara (YPMN) and Yayasan Pendidikan President University (YPUP) signed a cooperation agreement on 28 November 2022.',
    },
  },
  {
    year: '2023',
    title: {
      id: 'PSDKU Pekanbaru dibuka',
      en: 'PSDKU Pekanbaru opened',
    },
    detail: {
      id: 'PSDKU President University Pekanbaru menggelar grand opening pada November 2023.',
      en: 'PSDKU President University Pekanbaru held its grand opening in November 2023.',
    },
  },
]

const organizations = [
  {
    shortName: 'PUMA IT',
    fullName: 'President University Major Association – Informatics',
    image: '/images/puma-it.jpg',
    instagram: 'https://www.instagram.com/pumait_pku/',
    description: {
      id: 'Wadah mahasiswa Informatika untuk mengembangkan kemampuan teknologi, kreativitas, kolaborasi, dan kontribusi sosial.',
      en: 'A student community for Informatics students to develop technology skills, creativity, collaboration, and social contribution.',
    },
  },
  {
    shortName: 'PUMA IS',
    fullName: 'President University Major Association – Information Systems',
    image: '/images/puma-is.jpg',
    instagram: 'https://www.instagram.com/pumais_pku/',
    description: {
      id: 'Wadah mahasiswa Sistem Informasi untuk menyalurkan aspirasi serta mengembangkan minat, bakat, dan keterampilan.',
      en: 'A community for Information Systems students to share ideas and develop their interests, talents, and skills.',
    },
  },
]
</script>

<template>
  <section class="section aini-history-section" id="history">
    <div class="container">
      <header class="aini-history-intro">
        <div class="aini-history-title">
          <span class="eyebrow">
            {{ lang === 'id' ? 'PERJALANAN INSTITUSI' : 'INSTITUTIONAL JOURNEY' }}
          </span>

          <h2>
            {{ lang === 'id' ? 'Dari Jababeka menuju' : 'From Jababeka to' }}<br />
            <em>{{ lang === 'id' ? 'Pekanbaru.' : 'Pekanbaru.' }}</em>
          </h2>
        </div>

        <p class="aini-history-summary">
          {{ lang === 'id'
            ? 'President University tumbuh melalui beberapa tahap perkembangan. Kerja sama pada 2022 menjadi salah satu langkah penting dalam menghadirkan PSDKU President University di Pekanbaru.'
            : 'President University has developed through several important stages. The 2022 partnership became one of the key steps towards establishing its off-campus study program in Pekanbaru.' }}
        </p>
      </header>

      <div class="aini-history-campus">
        <figure class="aini-campus-photo aini-campus-photo-main">
          <img
            src="https://i.ytimg.com/vi/_3G-PYCVuKs/maxresdefault.jpg"
            alt="President University main campus in Jababeka, Cikarang"
            loading="lazy"
          />
          <figcaption>
            <span>{{ lang === 'id' ? 'KAMPUS UTAMA' : 'MAIN CAMPUS' }}</span>
            <strong>President University</strong>
            <small>Jababeka, Cikarang</small>
          </figcaption>
        </figure>

        <figure class="aini-campus-photo aini-campus-photo-pku">
          <img
            src="/images/facility-lobby&reception.jpg"
            alt="PSDKU President University Pekanbaru lobby"
            loading="lazy"
          />
          <figcaption>
            <span>{{ lang === 'id' ? 'KAMPUS PEKANBARU' : 'PEKANBARU CAMPUS' }}</span>
            <strong>PSDKU President University</strong>
            <small>Pekanbaru, Riau</small>
          </figcaption>
        </figure>
      </div>

      <div class="aini-history-chronology">
        <div class="aini-history-chronology-heading">
          <div class="aini-history-chronology-heading-copy">
            <span>{{ lang === 'id' ? 'CATATAN PERKEMBANGAN' : 'KEY DEVELOPMENTS' }}</span>
            <h3>
              {{ lang === 'id' ? 'Jejak langkah menuju Pekanbaru' : 'The journey towards Pekanbaru' }}
            </h3>
          </div>
          <span class="aini-history-range">1997 <i></i> 2023</span>
        </div>

        <div class="aini-history-track">
          <article
            v-for="item in milestones"
            :key="item.year"
            class="aini-history-event"
          >
            <span class="aini-history-year">{{ item.year }}</span>
            <h3>{{ item.title[lang] }}</h3>
            <p>{{ item.detail[lang] }}</p>
          </article>
        </div>
      </div>

      <div class="aini-history-sources">
        <a
          href="https://president.ac.id/about-us/history"
          target="_blank"
          rel="noopener noreferrer"
        >
          {{ lang === 'id' ? 'Riwayat President University' : 'President University history' }}
          <span aria-hidden="true">↗</span>
        </a>

        <a
          href="https://pekanbaru.president.ac.id/id/tentang-kami/presuniv-pekanbaru"
          target="_blank"
          rel="noopener noreferrer"
        >
          {{ lang === 'id' ? 'Tentang PSDKU Pekanbaru' : 'About PSDKU Pekanbaru' }}
          <span aria-hidden="true">↗</span>
        </a>
      </div>

      <section class="aini-student-org" id="student-organizations">
        <div class="aini-org-heading">
          <div>
            <span class="aini-org-eyebrow">
              {{ lang === 'id' ? 'KEHIDUPAN MAHASISWA' : 'STUDENT LIFE' }}
            </span>

            <h2>
              {{ lang === 'id' ? 'Belajar juga tumbuh' : 'Learning also happens' }}<br />
              <em>{{ lang === 'id' ? 'di luar kelas.' : 'beyond the classroom.' }}</em>
            </h2>
          </div>

          <p>
            {{ lang === 'id'
              ? 'Organisasi mahasiswa menjadi ruang untuk bertukar gagasan, mengembangkan kemampuan, dan terlibat dalam kegiatan bersama.'
              : 'Student organizations provide space to exchange ideas, develop skills, and take part in shared activities.' }}
          </p>
        </div>

        <div class="aini-org-grid">
          <article
            v-for="organization in organizations"
            :key="organization.shortName"
            class="aini-org-card"
          >
            <div class="aini-org-logo">
              <img
                :src="organization.image"
                :alt="`Logo ${organization.shortName}`"
                loading="lazy"
              />
            </div>

            <div class="aini-org-content">
              <span>{{ organization.shortName }}</span>
              <h3>{{ organization.fullName }}</h3>
              <p>{{ organization.description[lang] }}</p>

              <a
                :href="organization.instagram"
                target="_blank"
                rel="noopener noreferrer"
              >
                {{ lang === 'id' ? 'Kunjungi Instagram' : 'Visit Instagram' }}
                <span aria-hidden="true">↗</span>
              </a>
            </div>
          </article>
        </div>

        <p class="aini-org-note">
          {{ lang === 'id'
            ? 'PUMA IT dan PUMA IS merupakan organisasi mahasiswa berdasarkan bidang studi masing-masing.'
            : 'PUMA IT and PUMA IS are student associations based on their respective study fields.' }}
        </p>
      </section>
    </div>
  </section>
</template>
