<template>
  <h1>Form Component</h1>

  <form @submit.prevent="handleSubmit">
    <input type="text" v-model="form.nombre" />
    <input type="email" v-model="form.correo" />
    <button type="submit">Enviar</button>
  </form>
</template>

<script lang="ts" setup>
import { reactive } from "vue";

const form = reactive({
  nombre: "",
  correo: "",
});

const handleSubmit = () => {
    const plainForm = {...form}
  console.log(plainForm);
};
</script>

<style scoped></style>
