<script setup lang="ts">
import { ref } from 'vue'
import RadialNav from './components/RadialNav.vue'
import HomeView from './pages/HomeView.vue'
import AboutView from './pages/AboutView.vue'
import ProjectsView from './pages/ProjectsView.vue'
import ContactView from './pages/ContactView.vue'

const pages: Record<string, unknown> = {
  home: HomeView,
  about: AboutView,
  projects: ProjectsView,
  contact: ContactView,
}

const currentPage = ref('home')
</script>

<template>
  <component :is="pages[currentPage]" />
  <RadialNav v-model="currentPage" />
</template>
