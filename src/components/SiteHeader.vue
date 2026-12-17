
<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  lang: { type: String, required: true },
  copy: { type: Object, required: true },
  activeSection: { type: String, required: true },
})

const emit = defineEmits(['set-language', 'navigate'])

const menuOpen = ref(false)

const navItems = computed(() => [
  { id: 'home', label: props.copy.nav[0] },
  { id: 'about', label: props.copy.nav[1] },
  { id: 'programs', label: props.copy.nav[2] },
  { id: 'leadership', label: props.copy.nav[3] },
  { id: 'facilities', label: props.copy.nav[4] },
  { id: 'admission', label: props.copy.nav[5] },
  { id: 'news', label: props.copy.nav[6] },
  { id: 'contact', label: props.copy.nav[7] },
])

function navigateTo(id) {
  emit('navigate', id)
  menuOpen.value = false
}

function changeLanguage(language) {
  emit('set-language', language)
}
</script>

<template>
  <header class="site-header">

    <!-- TOPBAR -->
    <div class="topbar">
      <div class="container topbar-inner">

        <span class="topbar-campus-name">
          PSDKU PRESIDENT UNIVERSITY PEKANBARU
         </span>

        <div class="topbar-right">

          <span class="topbar-note">
            {{ lang === 'id'
              ? 'Pendidikan tinggi untuk masa depan'
              : 'Higher education for the future'
            }}
          </span>

          <!-- LANGUAGE SWITCH -->
          <div class="language-switch">

            <!-- INDONESIA FLAG -->
            <button
              type="button"
              :class="{ active: lang === 'id' }"
              @click="changeLanguage('id')"
              aria-label="Bahasa Indonesia"
              :aria-pressed="lang === 'id'"
            >
              <svg class="flag flag-id" viewBox="0 0 24 16" aria-hidden="true">
                <rect width="24" height="8" fill="#e31d35" />
                <rect y="8" width="24" height="8" fill="#ffffff" />
                <rect
                  x="0.5"
                  y="0.5"
                  width="23"
                  height="15"
                  fill="none"
                  stroke="#00000020"
                />
              </svg>
            </button>

            <!-- UNITED KINGDOM FLAG -->
            <button
              type="button"
              :class="{ active: lang === 'en' }"
              @click="changeLanguage('en')"
              aria-label="English"
              :aria-pressed="lang === 'en'"
            >
              <svg class="flag flag-gb" viewBox="0 0 60 30" aria-hidden="true">
                <clipPath id="uk-flag-clip">
                  <rect width="60" height="30" />
                </clipPath>

                <g clip-path="url(#uk-flag-clip)">
                  <rect width="60" height="30" fill="#012169" />

                  <path
                    d="M0 0 L60 30 M60 0 L0 30"
                    stroke="#ffffff"
                    stroke-width="6"
                  />

                  <path
                    d="M0 0 L60 30 M60 0 L0 30"
                    stroke="#c8102e"
                    stroke-width="2.5"
                  />

                  <path
                    d="M30 0 V30 M0 15 H60"
                    stroke="#ffffff"
                    stroke-width="10"
                  />

                  <path
                    d="M30 0 V30 M0 15 H60"
                    stroke="#c8102e"
                    stroke-width="5"
                  />
                </g>
              </svg>
            </button>

          </div>
        </div>
      </div>
    </div>

    <!-- MAIN HEADER -->
    <div class="main-header">
      <div class="container header-inner">

        <!-- BRAND -->
        <a
          class="brand"
          href="#home"
          @click="navigateTo('home')"
        >
          <span class="brand-emblem">
            <img
              src="/logo-president-university.png"
              alt="Logo President University"
            />
          </span>

          <span class="brand-copy">
            <strong>PRESIDENT UNIVERSITY</strong>
            <small>PEKANBARU CAMPUS</small>
          </span>
        </a>

        <!-- MOBILE MENU -->
        <button
          class="menu-toggle"
          type="button"
          :aria-expanded="menuOpen"
          aria-label="Toggle navigation"
          @click="menuOpen = !menuOpen"
        >
          <span></span>
          <span></span>
          <span></span>
        </button>

        <!-- NAVIGATION -->
        <nav
          class="main-nav"
          :class="{ 'is-open': menuOpen }"
          aria-label="Main navigation"
        >
          <a
            v-for="item in navItems"
            :key="item.id"
            :href="`#${item.id}`"
            :class="{ active: activeSection === item.id }"
            @click="navigateTo(item.id)"
          >
            {{ item.label }}
          </a>
        </nav>

      </div>
    </div>

  </header>
</template>
