<template>
  <div class="home">
    <Hero />
    <Projects />
  </div>
</template>

<script setup lang="ts">
import Hero from '../components/Hero.vue';
import Projects from '../components/Projects.vue';
// 首页组件
</script>

<style scoped>
.home {
  background-color: #0a0a0a;
  min-height: 100vh;
}
</style>