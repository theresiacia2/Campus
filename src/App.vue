<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { getCopy } from './data/content'

import SiteHeader from './components/SiteHeader.vue'
import HeroSection from './components/HeroSection.vue'
import IntroStrip from './components/IntroStrip.vue'
import AboutSection from './components/AboutSection.vue'
import HistorySection from './components/HistorySection.vue'
import ProgramsSection from './components/ProgramsSection.vue'
import LeadershipSection from './components/LeadershipSection.vue'
import FacilitiesSection from './components/FacilitiesSection.vue'
import AdmissionSection from './components/AdmissionSection.vue'
import TuitionSection from './components/TuitionSection.vue'
import NewsSection from './components/NewsSection.vue'
import ContactSection from './components/ContactSection.vue'
import SiteFooter from './components/SiteFooter.vue'
import FloatingHelp from './components/FloatingHelp.vue'

const lang = ref('id')
const activeSection = ref('home')
const copy = computed(() => getCopy(lang.value))

let sectionObserver = null

const navigationSections = new Set([
  'home',
  'about',
  'programs',
  'leadership',
  'facilities',
  'admission',
  'news',
  'contact',
])

onMounted(() => {
  if (!('IntersectionObserver' in window)) return

  sectionObserver = new IntersectionObserver(
    (entries) => {
      const current = entries
        .filter((entry) => entry.isIntersecting)
        .sort((a, b) => b.intersectionRatio - a.intersectionRatio)[0]

      if (current && navigationSections.has(current.target.id)) {
        activeSection.value = current.target.id
      }
    },
    {
      rootMargin: '-24% 0px -62% 0px',
      threshold: [0, 0.15, 0.35, 0.6],
    },
  )

  document
    .querySelectorAll('main section[id]')
    .forEach((section) => {
      if (navigationSections.has(section.id)) {
        sectionObserver.observe(section)
      }
    })
})

onUnmounted(() => {
  sectionObserver?.disconnect()
})
</script>

<template>
  <div class="site-shell">
    <SiteHeader
      :lang="lang"
      :copy="copy"
      :active-section="activeSection"
      @set-language="lang = $event"
      @navigate="activeSection = $event"
    />

    <main>
      <!-- Satu video profil diputar sebagai latar hero. -->
      <HeroSection :lang="lang" :copy="copy" />

      <IntroStrip :lang="lang" :copy="copy" />
      <AboutSection :lang="lang" :copy="copy" />
      <HistorySection :lang="lang" :copy="copy" />
      <ProgramsSection :lang="lang" :copy="copy" />
      <LeadershipSection :lang="lang" :copy="copy" />
      <FacilitiesSection :lang="lang" :copy="copy" />
      <AdmissionSection :lang="lang" :copy="copy" />
      <TuitionSection :lang="lang" :copy="copy" />
      <NewsSection :lang="lang" :copy="copy" />
      <ContactSection :lang="lang" :copy="copy" />
    </main>

    <SiteFooter :lang="lang" :copy="copy" />
    <FloatingHelp :lang="lang" :copy="copy" />
  </div>
</template>
