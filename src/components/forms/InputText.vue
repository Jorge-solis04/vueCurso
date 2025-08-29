<template>
  <div>
    <label for="id"> {{ label }}</label>
    <label> :id="id"</label>
  </div>
</template>

<script lang="ts" setup>
import { defineProps } from "vue";

const props = defineProps<{
  label: string;
  modelValue: string;
  id?: string;
}>();
</script>
