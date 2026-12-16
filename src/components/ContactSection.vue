
<script setup>
import {
  contactUrl,
  instagramUrl,
  officialEmail
} from '../data/contactInfo'

defineProps({
  lang: { type: String, required: true },
  copy: { type: Object, required: true },
})
</script>

<template>
  <section class="contact-section" id="contact">
    <div class="container contact-layout">

      <!-- CONTACT INTRODUCTION -->
      <div class="contact-intro">
        <span class="eyebrow light">
          {{ copy.contactEyebrow }}
        </span>

        <h2>
          {{ copy.contactTitle }}<br />
          <span class="contact-title-accent">
            {{ copy.contactEm }}
          </span>
        </h2>

        <p>{{ copy.contactDesc }}</p>
      </div>

      <!-- CONTACT INFORMATION -->
      <div class="contact-card">

        <!-- ADDRESS -->
        <div class="contact-row">
          <span>{{ copy.address }}</span>

          <strong>
            Plaza The Central Lt. 2,<br />
            Jalan Ahmad Yani No. 42A,<br />
            Pekanbaru, Riau, Indonesia
          </strong>
        </div>

        <!-- PHONE -->
        <div class="contact-row">
          <span>{{ copy.phone }}</span>
          <strong>0859 4236 3468</strong>
        </div>

        <!-- EMAIL -->
        <div class="contact-row">
          <span>{{ copy.email }}</span>

          <strong>
            <a :href="`mailto:${officialEmail}`">
              {{ officialEmail }}
            </a>
          </strong>
        </div>

        <!-- INSTAGRAM -->
        <div class="contact-row">
          <span>{{ copy.instagram }}</span>

          <strong>
            <a
              :href="instagramUrl"
              target="_blank"
              rel="noopener noreferrer"
            >
              @presunivpekanbaru
            </a>
          </strong>
        </div>

        <!-- CONTACT BUTTONS -->
        <div class="contact-actions">

          <a
            class="button button-red"
            :href="contactUrl"
            target="_blank"
            rel="noopener noreferrer"
          >
            {{ copy.whatsapp }}
            <span aria-hidden="true">&#8599;</span>
          </a>

          <a
            class="contact-map"
            href="https://www.google.com/maps/search/?api=1&query=Plaza+The+Central+Jalan+Ahmad+Yani+42A+Pekanbaru"
            target="_blank"
            rel="noopener noreferrer"
          >
            {{ lang === 'id' ? 'Lihat lokasi' : 'View location' }}
            <span aria-hidden="true">&#8599;</span>
          </a>

        </div>
      </div>

    </div>
  </section>
</template>

<style scoped>

/* =====================================
   CONTACT HEADING
===================================== */

.contact-section .contact-intro .eyebrow {
  display: inline-block;
  color: #BD1F35;
  font-family: 'Manrope', sans-serif;
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.12em;
  margin-bottom: 12px;
}

.contact-section .contact-intro h2 {
  color: #FFFFFF;
  font-family: 'Manrope', sans-serif;
  font-size: clamp(42px, 4.5vw, 60px);
  font-weight: 800;
  font-style: normal;
  line-height: 1.15;
}

.contact-section .contact-title-accent {
  color: #BD1F35;
  font-family: 'Manrope', sans-serif;
  font-style: normal;
  font-weight: 800;
}

/* =====================================
   CONTACT DESCRIPTION
===================================== */

.contact-section .contact-intro > p {
  color: #E5EAF0;
  font-family: 'Manrope', sans-serif;
  font-size: 16px;
  line-height: 1.8;
}

/* =====================================
   CONTACT CARD
===================================== */

.contact-section .contact-card {
  background: #FFFFFF;
}

/* CONTACT ROW */

.contact-section .contact-row {
  display: grid;
  grid-template-columns: minmax(100px, 0.8fr) 1.4fr;
  gap: 18px;
  align-items: start;
}

/* CONTACT LABEL */

.contact-section .contact-row > span {
  color: #BD1F35;
  font-family: 'Manrope', sans-serif;
  font-size: 14px;
  font-weight: 700;
  line-height: 1.6;
}

/* CONTACT INFORMATION */

.contact-section .contact-row strong {
  color: #10243D;
  font-family: 'Manrope', sans-serif;
  font-size: 16px;
  font-weight: 600;
  line-height: 1.8;
  overflow-wrap: anywhere;
}

/* CONTACT LINKS */

.contact-section .contact-row strong a {
  color: #10243D;
  font-family: 'Manrope', sans-serif;
  font-size: 16px;
  text-decoration: none;
  overflow-wrap: anywhere;
  transition: color 0.2s ease;
}

.contact-section .contact-row strong a:hover {
  color: #BD1F35;
}

/* =====================================
   CONTACT ACTIONS
===================================== */

.contact-section .contact-actions {
  display: flex;
  align-items: center;
  gap: 18px;
  flex-wrap: wrap;
}

.contact-section .contact-actions a {
  font-family: 'Manrope', sans-serif;
  font-size: 15px;
}

.contact-section .contact-map {
  color: #10243D;
  font-weight: 700;
  text-decoration: none;
  transition: color 0.2s ease;
}

.contact-section .contact-map:hover {
  color: #BD1F35;
}

/* =====================================
   RESPONSIVE TABLET
===================================== */

@media (max-width: 820px) {
  .contact-section .contact-intro h2 {
    font-size: 42px;
  }
}

/* =====================================
   RESPONSIVE MOBILE
===================================== */

@media (max-width: 600px) {

  .contact-section .contact-intro .eyebrow {
    font-size: 14px;
  }

  .contact-section .contact-intro h2 {
    font-size: 42px;
  }

  .contact-section .contact-row {
    grid-template-columns: 1fr;
    gap: 5px;
  }

  .contact-section .contact-row > span {
    font-size: 14px;
  }

  .contact-section .contact-row strong,
  .contact-section .contact-row strong a {
    font-size: 15px;
  }

  .contact-section .contact-actions {
    gap: 14px;
  }

}

</style>
