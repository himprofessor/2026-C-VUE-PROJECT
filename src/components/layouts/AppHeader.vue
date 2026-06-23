<template>
    <header>
        <nav>
            <router-link v-for="menu in menuItems" to="/" :key="menu.path">{{ menu.name }}</router-link>
        </nav>
    </header>
</template>

<script setup>
import { ref } from 'vue';

const menuItems = ref([
    {path: "/", name:"Home"},
    {path: "/about", name:"About us"},
    {path: "/contact", name:"Contact us"},
])
</script>

<style lang="scss" scoped>

</style>