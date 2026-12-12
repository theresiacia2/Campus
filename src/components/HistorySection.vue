
<script setup>
defineProps({
  lang: { type: String, required: true },
  copy: { type: Object, required: true },
})

const historyStories = [
  {
    year: '1997',
    eyebrow: {
      id: 'AWAL GAGASAN',
      en: 'THE BEGINNING',
    },
    title: {
      id: 'Gagasan membangun pendidikan masa depan',
      en: 'A vision for future education',
    },
    detail: {
      id: 'Pada September 1997, S. D. Darmono bersama Prof. Donald W. Watts merumuskan gagasan pendirian President University untuk mempersiapkan pemimpin masa depan di bidang industri dan masyarakat.',
      en: 'In September 1997, S. D. Darmono and Prof. Donald W. Watts formulated the idea of establishing President University to prepare future leaders in industry and society.',
    },
    image: 'https://president.bilinedev.com/uploads/43a6f7460ea29c271dcc81fe88d2a2df.png',
    imageAlt: 'Potret resmi S. D. Darmono, pendiri President University',
    imageCaption: {
      id: 'S. D. Darmono · Pendiri President University',
      en: 'S. D. Darmono · Founder of President University',
    },
    imageNote: {
      id: 'Potret resmi tokoh penggagas, bukan foto peristiwa tahun 1997.',
      en: 'Official founder portrait, not a photograph from the 1997 event.',
    },
    sourceUrl: 'https://president.ac.id/about-us/history',
    sourceLabel: {
      id: 'Sejarah resmi',
      en: 'Official history',
    },
  },
  {
    year: '2001–2004',
    eyebrow: {
      id: 'PERKEMBANGAN INSTITUSI',
      en: 'INSTITUTIONAL DEVELOPMENT',
    },
    title: {
      id: 'Perjalanan menjadi universitas',
      en: 'The journey to becoming a university',
    },
    detail: {
      id: 'Pada 2001, institusi mulai beroperasi dengan nama Cikarang School of Engineering. Kemudian, pada 16 April 2004, President University memperoleh status resmi sebagai universitas.',
      en: 'In 2001, the institution began operating as Cikarang School of Engineering. Later, on April 16, 2004, President University received official university status.',
    },
    image: 'https://president.bilinedev.com/uploads/8a2b2863bd79cfd56c73698ae895cc94.jpg',
    imageAlt: 'Dokumentasi sejarah President University dari halaman resmi',
    imageCaption: {
      id: 'Dokumentasi sejarah President University',
      en: 'President University historical documentation',
    },
    imageNote: {
      id: 'Foto arsip dari halaman sejarah resmi institusi.',
      en: 'Archive image from the institution’s official history page.',
    },
    sourceUrl: 'https://president.ac.id/about-us/history',
    sourceLabel: {
      id: 'Sejarah resmi',
      en: 'Official history',
    },
  },
  {
    year: '2022',
    eyebrow: {
      id: 'KERJA SAMA STRATEGIS',
      en: 'STRATEGIC PARTNERSHIP',
    },
    title: {
      id: 'Kesepakatan pengembangan kampus Pekanbaru',
      en: 'Partnership for Pekanbaru campus',
    },
    detail: {
      id: 'Yayasan Peputra Manggala Nusantara (YPMN) dan Yayasan Pendidikan President University (YPUP) menandatangani perjanjian kerja sama pada 28 November 2022 di Menara Batavia, Jakarta. Kesepakatan ini menjadi landasan pembentukan PSDKU President University Pekanbaru.',
      en: 'Yayasan Peputra Manggala Nusantara (YPMN) and Yayasan Pendidikan President University (YPUP) signed a cooperation agreement on November 28, 2022, at Menara Batavia, Jakarta. This agreement laid the foundation for PSDKU President University Pekanbaru.',
    },
    documentDate: '28 NOVEMBER 2022',
    sourceUrl: 'https://pekanbaru.president.ac.id/id/tentang-kami/presuniv-pekanbaru',
    sourceLabel: {
      id: 'Riwayat kerja sama',
      en: 'Partnership history',
    },
  },
  {
    year: '2023',
    eyebrow: {
      id: 'PEMBUKAAN KAMPUS',
      en: 'CAMPUS OPENING',
    },
    title: {
      id: 'PSDKU President University Pekanbaru resmi dibuka',
      en: 'PSDKU President University Pekanbaru officially opened',
    },
    detail: {
      id: 'Pada 3 November 2023, pembangunan calon kampus PSDKU President University Pekanbaru diresmikan melalui acara syukuran dan pengguntingan pita di Gedung Plaza The Central, Pekanbaru.',
      en: 'On November 3, 2023, the prospective PSDKU President University Pekanbaru campus building was inaugurated through a thanksgiving ceremony and ribbon-cutting event at Plaza The Central, Pekanbaru.',
    },
    image: 'https://pekanbaru.president.ac.id/upload/id/berita_dan_kegiatan/thumbnail/bc4fc865fc4009c1156c98a2a7a545e9.jpg',
    imageAlt: 'Dokumentasi grand opening PSDKU President University Pekanbaru',
    imageCaption: {
      id: 'Peresmian kampus · 3 November 2023',
      en: 'Campus inauguration · November 3, 2023',
    },
    imageNote: {
      id: 'Foto dokumentasi berita resmi President University Pekanbaru.',
      en: 'Photo from official President University Pekanbaru news documentation.',
    },
    sourceUrl: 'https://pekanbaru.president.ac.id/id/berita-acara/8100-president-university-pekanbaru-gelar-grand-opening',
    sourceLabel: {
      id: 'Baca berita resmi',
      en: 'Read official news',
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

      <!-- HISTORY INTRO -->
      <header class="aini-history-intro">
        <div class="aini-history-title">
          <span class="aini-history-eyebrow">
            {{ lang === 'id' ? 'PERJALANAN INSTITUSI' : 'INSTITUTIONAL JOURNEY' }}
          </span>

          <h2>
            {{ lang === 'id' ? 'Dari Jababeka menuju' : 'From Jababeka to' }}
            <span>{{ lang === 'id' ? 'Pekanbaru.' : 'Pekanbaru.' }}</span>
          </h2>

          <div class="aini-history-title-line"></div>
        </div>

        <p class="aini-history-summary">
          {{ lang === 'id'
            ? 'President University tumbuh melalui beberapa tahap perkembangan. Dari gagasan pendirian hingga hadirnya PSDKU President University di Pekanbaru, setiap perjalanan menjadi bagian dari perkembangan institusi.'
            : 'President University has grown through several stages of development. From its founding vision to the establishment of PSDKU President University in Pekanbaru, each milestone has shaped the institution.' }}
        </p>
      </header>

      <!-- CAMPUS PHOTOGRAPHS -->
      <div class="aini-history-campus">
        <figure class="aini-campus-photo aini-campus-photo-main">
          <img
            src="https://i.ytimg.com/vi/_3G-PYCVuKs/maxresdefault.jpg"
            alt="President University main campus"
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
            alt="PSDKU President University Pekanbaru"
            loading="lazy"
          />

          <figcaption>
            <span>{{ lang === 'id' ? 'KAMPUS PEKANBARU' : 'PEKANBARU CAMPUS' }}</span>
            <strong>PSDKU President University</strong>
            <small>Pekanbaru, Riau</small>
          </figcaption>
        </figure>
      </div>

      <!-- HISTORICAL JOURNEY -->
      <section class="aini-history-chronology">
        <div class="aini-history-chronology-heading">
          <div>
            <span>
              {{ lang === 'id' ? 'CATATAN PERKEMBANGAN' : 'KEY DEVELOPMENTS' }}
            </span>

            <h3>
              {{ lang === 'id'
                ? 'Jejak perjalanan President University'
                : 'The journey of President University' }}
            </h3>

            <p>
              {{ lang === 'id'
                ? 'Mengenal perjalanan institusi melalui dokumentasi dan catatan sejarah.'
                : 'Explore the institution’s journey through historical records and documentation.' }}
            </p>
          </div>

          <div class="aini-history-range">
            <strong>1997</strong>
            <i></i>
            <strong>2023</strong>
          </div>
        </div>

        <div class="aini-history-gallery">
          <article
            v-for="(story, index) in historyStories"
            :key="story.year"
            class="aini-history-story"
            :style="{ '--story-index': index }"
          >
            <figure
              v-if="story.image"
              class="aini-history-story-media"
            >
              <img
                :src="story.image"
                :alt="story.imageAlt"
                loading="lazy"
              />

              <span class="aini-history-photo-year">
                {{ story.year }}
              </span>

              <figcaption>
                {{ story.imageCaption[lang] }}
              </figcaption>
            </figure>

            <div
              v-else
              class="aini-history-document-media"
            >
              <span class="aini-history-document-label">
                {{ lang === 'id' ? 'DOKUMEN KERJA SAMA' : 'PARTNERSHIP DOCUMENT' }}
              </span>

              <strong>28</strong>

              <span class="aini-history-document-month">
                NOVEMBER 2022
              </span>

              <div class="aini-history-document-divider"></div>

              <span class="aini-history-document-parties">
                YPMN <i>×</i> YPUP
              </span>

              <small>MENARA BATAVIA · JAKARTA</small>
            </div>

            <div class="aini-history-story-body">
              <span class="aini-history-story-eyebrow">
                {{ story.eyebrow[lang] }}
              </span>

              <h4>{{ story.title[lang] }}</h4>

              <p>{{ story.detail[lang] }}</p>

              <small v-if="story.imageNote">
                {{ story.imageNote[lang] }}
              </small>

              <a
                :href="story.sourceUrl"
                target="_blank"
                rel="noopener noreferrer"
              >
                {{ story.sourceLabel[lang] }}
                <span aria-hidden="true">↗</span>
              </a>
            </div>
          </article>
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
            {{ lang === 'id' ? 'Sejarah PSDKU Pekanbaru' : 'PSDKU Pekanbaru history' }}
            <span aria-hidden="true">↗</span>
          </a>
        </div>
      </section>

      <!-- STUDENT ORGANIZATIONS -->
      <section class="aini-student-org" id="student-organizations">
        <div class="aini-org-heading">
          <div>
            <span class="aini-org-eyebrow">
              {{ lang === 'id' ? 'KEHIDUPAN MAHASISWA' : 'STUDENT LIFE' }}
            </span>

            <h2>
              {{ lang === 'id' ? 'Belajar juga tumbuh' : 'Learning also happens' }}
              <em>
                {{ lang === 'id' ? 'di luar kelas.' : 'beyond the classroom.' }}
              </em>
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
