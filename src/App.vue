<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Help someone check a suspicious profile</h1>
    <p>A helper's page for sitting with a victim and checking a photo together.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <p><small>Be gentle; victims are often embarrassed.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
