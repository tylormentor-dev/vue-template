<script setup>
defineProps({
    title: String,
    chef: String,
    price: String
})
</script>

<template>
    <div>
        <h2> {{ title }}</h2>
        <h2> {{ chef }}</h2>
        <h2> {{ price }}</h2>
    </div>
</template>

<style scoped>

</style>
