<template>
    <p>Enviado correctamente</p>
</template>

<script lang="ts">
    import { defineComponent } from 'vue';
    export default defineComponent({
        name: "ClassBind",
        setup(){
            let hasError = false
            return hasError
        }
    })
</script>

<style>
    .Danger{
        color: red;
    }
</style>