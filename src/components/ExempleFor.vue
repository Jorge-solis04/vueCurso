<template>
    <ul>
        <li v-for="country in countries" v-bind:key="country.code">{{ country.name }} </li>
    </ul>
</template>

<script setup lang="ts">
import {ref, Ref} from 'vue';

interface ICountry{
    code: string,
    name: string
}

let countries:Ref<Array<ICountry>> = ref([
    {
        code: "es",
        name: "spain"
    },
    {
        code: "en",
        name: "UK"
    },
    {
        code: "fr",
        name: "france"
    },
    {
        code: "it",
        name: "italy"
    },
    {
        code: "pt",
        name: "portugal"
    },
])

</script>

<style>
</style>