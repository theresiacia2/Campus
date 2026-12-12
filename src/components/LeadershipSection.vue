<script setup>
import { computed } from 'vue'
import { getRector, getCampusLeaders, getLecturers } from '../data/content'

const props = defineProps({
  lang: { type: String, default: 'id' },
  copy: { type: Object, default: () => ({}) },
})

const rector = computed(() => getRector(props.lang))
const leaders = computed(() => getCampusLeaders(props.lang))
const lecturers = computed(() => getLecturers(props.lang))
</script>

<template>
  <section id="leadership" class="amel-leadership">
    <h2>
      {{ lang === 'id' ? 'Dipimpin oleh tim yang' : 'Led by an' }}
      <span>{{ lang === 'id' ? 'berpengalaman' : 'experienced team' }}</span>
    </h2>

    <div class="amel-rector">
      <img :src="rector.image" :alt="rector.name" />
      <div>
        <h3>{{ rector.name }}</h3>
        <p class="amel-role">{{ rector.role }}</p>
        <p v-if="lang === 'id'">{{ rector.description }}</p>
      </div>
    </div>

    <h3 class="amel-title">{{ lang === 'id' ? 'Pimpinan PSDKU' : 'PSDKU Leadership' }}</h3>
    <div class="amel-grid">
      <article v-for="person in leaders" :key="person.name">
        <img v-if="person.image" :src="person.image" :alt="person.name" />
        <h4>{{ person.name }}</h4>
        <p class="amel-role">{{ person.role }}</p>
      </article>
    </div>

    <h3 class="amel-title">{{ lang === 'id' ? 'Tenaga Pengajar' : 'Lecturers' }}</h3>
    <div class="amel-grid">
      <article v-for="person in lecturers" :key="person.name">
        <img v-if="person.image" :src="person.image" :alt="person.name" />
        <h4>{{ person.name }}</h4>
        <p class="amel-role">{{ person.role }}</p>
      </article>
    </div>
  </section>
</template>

<style scoped>
.amel-leadership { max-width: 1100px; margin: 0 auto; padding: 72px 24px; font-family: Manrope, sans-serif; color: #0d2038; }
h2 { font-size: 36px; font-weight: 800; margin-bottom: 32px; }
h2 span, .amel-role { color: #B51F32; }
.amel-rector { display: flex; flex-wrap: wrap; gap: 24px; align-items: center; padding: 24px; background: #f4f6f8; border-radius: 16px; }
.amel-rector img { width: 220px; border-radius: 12px; }
.amel-rector div { flex: 1; min-width: 240px; }
.amel-title { margin: 48px 0 20px; font-weight: 800; }
.amel-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 20px; }
article { padding: 16px; border: 1px solid #e4e8ee; border-radius: 16px; }
article img { width: 100%; aspect-ratio: 1; object-fit: contain; background: #f4f6f8; border-radius: 12px; }
.amel-role { font-size: 14px; font-weight: 700; }
</style>