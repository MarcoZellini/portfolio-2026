<script setup lang="ts">
const links = [
  { label: 'GitHub', href: 'https://github.com/MarcoZellini' },
  { label: 'Email', href: 'mailto:zellinimarco@gmail.com' },
]
</script>

<template>
  <main class="page">
    <p class="eyebrow">Hi, I'm</p>
    <h1 class="title">Marco Zellini</h1>
    <p class="subtitle">Fullstack Web Developer</p>

    <p class="description">
      2+ years turning coffee into code. I build things with Vue and Laravel,
      and I'm always up for a bit of magic on the way.
    </p>

    <nav class="links">
      <a v-for="link in links" :key="link.label" :href="link.href" target="_blank" rel="noreferrer">
        {{ link.label }}
      </a>
    </nav>
  </main>
</template>
