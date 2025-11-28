<template>
    <h1>Cooking Lessons:</h1>

    <LessonCard 
    v-for="lesson in lessons"
    :key="lesson.id"
    :title="lesson.class"
    :chef="lesson.chef"
    :price="lesson.price"
    />
</template>

<script setup>
import {ref} from 'vue'
import LessonCard from '@/components/LessonCard.vue';

const lessons = ref([
    {
        id: 1,
        title: "Pasta Making",
        chef: "Tylor",
        price: "R2000"
    },
    {
        id: 2,
        title: "Sushi Making",
        chef: "Mentor",
        price: "R4000"
    }
])
</script>

<style>

</style>