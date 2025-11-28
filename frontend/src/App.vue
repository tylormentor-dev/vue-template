<script setup>
import { RouterLink, RouterView } from 'vue-router'
import HelloWorld from './components/LessonCard.vue'
import LessonsView from './views/LessonsView.vue';
</script>

<template>
  <header>
    <div class="wrapper">
      <nav>
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/about">About</RouterLink>
      </nav>
    </div>
    <h2>Cooking with Tylor</h2>
    <LessonsView />
  </header>

  <RouterView />
</template>

<style scoped>

</style>
