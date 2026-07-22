<script setup lang="ts">
import Navbar from "./components/Navbar.vue";
</script>

<template>
  <!--Navbar-->
  <Navbar />
  <!--Page Routed-->
  <main class="page__content">
    <router-view />
  </main>
</template>
