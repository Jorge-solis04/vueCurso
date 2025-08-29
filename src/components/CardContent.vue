<template>
  <div class="Card_Content">
    <h1>Card Content</h1>
    <h2>Este es un componente de vue</h2>

    <CardButton />
  </div>
</template>

<script lang="ts" setup>
import CardButton from "./CardButton.vue";
</script>

<style scoped>
    .Card_Content{
        background-color: burlywood;
    }
</style>
