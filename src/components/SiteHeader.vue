<script setup>
import { computed, ref } from 'vue'

const props = defineProps({
  lang: { type: String, required: true },
  copy: { type: Object, required: true },
  activeSection: { type: String, required: true },
})

const emit = defineEmits(['set-language', 'navigate'])
const menuOpen = ref(false)

const navHrefs = [
  '#home',
  '#about',
  '#programs',
  '#leadership',
  '#facilities',
  '#admission',
  '#news',
  '#contact',
]

const fallbackNav = computed(() =>
  props.lang === 'id'
    ? ['Beranda', 'Tentang Kami', 'Program Studi', 'Pimpinan', 'Fasilitas', 'Penerimaan', 'Berita', 'Kontak']
    : ['Home', 'About Us', 'Study Programs', 'Leadership', 'Facilities', 'Admission', 'News', 'Contact'],
)

const navItems = computed(() =>
  navHrefs.map((href, index) => ({
    href,
    label: props.copy?.nav?.[index] || fallbackNav.value[index],
  })),
)

function setLanguage(value) {
  emit('set-language', value)
  menuOpen.value = false
}

function navigateTo(href) {
  emit('navigate', href.slice(1))
  menuOpen.value = false
}
</script>

<template>
  <div class="site-header">
    <div class="topbar">
      <div class="container topbar-inner">
        <span class="topbar-campus-name">PSDKU PRESIDENT UNIVERSITY PEKANBARU</span>

        <div class="topbar-right">
          <span class="topbar-note">
            {{ lang === 'id' ? 'Pendidikan tinggi untuk masa depan' : 'Higher education for the future' }}
          </span>

          <div class="language-switch" aria-label="Pilih bahasa">
            <button
              type="button"
              :class="{ active: lang === 'id' }"
              @click="setLanguage('id')"
              aria-label="Bahasa Indonesia"
              :aria-pressed="lang === 'id'"
            >
              <svg class="flag flag-id" viewBox="0 0 24 16" aria-hidden="true">
                <rect width="24" height="8" fill="#e31d35" />
                <rect y="8" width="24" height="8" fill="#ffffff" />
                <rect x="0.5" y="0.5" width="23" height="15" fill="none" stroke="#00000020" />
              </svg>
            </button>

            <button
              type="button"
              :class="{ active: lang === 'en' }"
              @click="setLanguage('en')"
              aria-label="English"
              :aria-pressed="lang === 'en'"
            >
              <svg class="flag flag-gb" viewBox="0 0 60 30" aria-hidden="true">
                <clipPath id="uk-flag-clip"><rect width="60" height="30" /></clipPath>
                <g clip-path="url(#uk-flag-clip)">
                  <rect width="60" height="30" fill="#012169" />
                  <path d="M0 0 L60 30 M60 0 L0 30" stroke="#ffffff" stroke-width="6" />
                  <path d="M0 0 L60 30 M60 0 L0 30" stroke="#c8102e" stroke-width="2.5" />
                  <path d="M30 0 V30 M0 15 H60" stroke="#ffffff" stroke-width="10" />
                  <path d="M30 0 V30 M0 15 H60" stroke="#c8102e" stroke-width="5" />
                </g>
              </svg>
            </button>
          </div>
        </div>
      </div>
    </div>

    <header class="main-header">
      <div class="container header-inner">
        <a class="brand" href="#home" @click="navigateTo('#home')">
          <span class="brand-emblem">
            <img src="/logo-president-university.png" alt="President University Logo" />
          </span>

          <span class="brand-copy">
            <strong>PRESIDENT UNIVERSITY</strong>
            <small>PEKANBARU CAMPUS</small>
          </span>
        </a>

        <button
          class="menu-toggle"
          type="button"
          :aria-expanded="menuOpen"
          @click="menuOpen = !menuOpen"
          aria-label="Toggle navigation"
        >
          <span></span>
          <span></span>
          <span></span>
        </button>

        <nav class="main-nav" :class="{ 'is-open': menuOpen }" aria-label="Main navigation">
          <a
            v-for="item in navItems"
            :key="item.href"
            :href="item.href"
            :class="{ active: activeSection === item.href.slice(1) }"
            @click="navigateTo(item.href)"
          >
            {{ item.label }}
          </a>
        </nav>
      </div>
    </header>
  </div>
</template>
