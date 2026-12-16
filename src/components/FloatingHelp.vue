
<script setup>
import { ref } from 'vue'
import {
  contactUrl,
  instagramUrl,
  officialEmail
} from '../data/contactInfo'

defineProps({
  lang: { type: String, required: true },
  copy: { type: Object, required: true },
})

const showContactMenu = ref(false)
</script>

<template>
  <div class="floating-help">

    <!-- CONTACT POPOVER -->
    <div
      v-if="showContactMenu"
      id="help-contact-menu"
      class="help-popover"
    >
      <strong>{{ copy.help }}</strong>

      <span class="help-description">
        {{
          lang === 'id'
            ? 'Pilih kanal untuk menghubungi kampus.'
            : 'Choose a channel to contact the campus.'
        }}
      </span>

      <!-- WHATSAPP -->
      <a
        :href="contactUrl"
        target="_blank"
        rel="noopener noreferrer"
      >
        <b class="contact-icon wa-icon">W</b>
        WhatsApp <span aria-hidden="true">&#8599;</span>
      </a>

      <!-- INSTAGRAM -->
      <a
        :href="instagramUrl"
        target="_blank"
        rel="noopener noreferrer"
      >
        <b class="contact-icon ig-icon">&#9678;</b>
        Instagram <span aria-hidden="true">&#8599;</span>
      </a>

      <!-- EMAIL -->
      <a :href="`mailto:${officialEmail}`">
        <b class="contact-icon mail-icon">&#9993;</b>
        Email <span aria-hidden="true">&#8599;</span>
      </a>
    </div>

    <!-- FLOATING BUTTON -->
    <button
      class="float-help-button"
      type="button"
      :aria-expanded="showContactMenu"
      aria-controls="help-contact-menu"
      :aria-label="
        showContactMenu
          ? (lang === 'id' ? 'Tutup bantuan' : 'Close help')
          : (lang === 'id' ? 'Buka bantuan' : 'Open help')
      "
      @click="showContactMenu = !showContactMenu"
    >
      <span>{{ showContactMenu ? '×' : '?' }}</span>
    </button>

  </div>
</template>

<style scoped>

/* =================================
   FLOATING HELP
================================= */

.floating-help {
  z-index: 1000;
}

/* =================================
   POPOVER TITLE
================================= */

.floating-help .help-popover strong {
  color: #10243D;
  font-family: 'Manrope', sans-serif;
  font-size: 15px;
  font-weight: 800;
}

/* DESCRIPTION */

.floating-help .help-popover > span {
  color: #10243D;
  font-family: 'Manrope', sans-serif;
  font-size: 14px;
  line-height: 1.7;
}

/* =================================
   CONTACT LINKS
================================= */

.floating-help .help-popover a {
  color: #10243D;
  font-family: 'Manrope', sans-serif;
  font-size: 14px;
  line-height: 1.7;
  text-decoration: none;
  transition: color 0.25s ease;
}

.floating-help .help-popover a:hover {
  color: #BD1F35;
}

/* =================================
   CONTACT ICONS
================================= */

.floating-help .contact-icon {
  font-size: 14px;
}

/* =================================
   FLOATING BUTTON
================================= */

.floating-help .float-help-button {
  font-family: 'Manrope', sans-serif;
  font-size: 22px;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.25s ease;
}

.floating-help .float-help-button:hover {
  background-color: #10243D;
}

/* =================================
   RESPONSIVE
================================= */

@media (max-width: 600px) {

  .floating-help .help-popover {
    max-width: calc(100vw - 32px);
  }

  .floating-help .help-popover strong {
    font-size: 15px;
  }

  .floating-help .help-popover > span,
  .floating-help .help-popover a {
    font-size: 14px;
  }

}

</style>
