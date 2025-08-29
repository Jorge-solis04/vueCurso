<template>
  <h1>contador</h1>
  <h2>{{ counter }}</h2>

  <button @click="addCounter">Click Me</button>
</template>

<script lang="ts">
import { defineComponent } from "vue";
export default defineComponent({
  name: "CounterOptionApi",
  data() {
    let counter = 0;
    return { counter };
  },
  methods: {
    addCounter() {
      this.counter++;
    },
  },
});
</script>

<style></style>
