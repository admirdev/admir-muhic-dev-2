<template>
  <div id="app">
    <TheNavbar />
    <div>
      <router-view />
    </div>
  </div>
</template>

<script setup>
import TheNavbar from "./components/bars/TheNavbar.vue";

defineOptions({
  name: "App",
});
</script>
