<!--
    V-IF/V-ELSE = Solo pinta la condicion que se cumple, la que no se cumple la elimana totalmente del DOM

    v-show  = Aunque es un funcionamiento practicamente igual al if/else, cuando la condicion no se cumple, solo aplica un display=none, pero sigue estando en el DOM
-->

<!--EJEMPLO CON V-IF/V-ELSE-->

<template>
    <h1 v-if="age<18">Eres menor de edad</h1>
    <h1 v-else>Eres mayor de edad</h1>
</template>

<!--EJEMPLO CON V-SHOW-->

<!-- <template>
    <h1 v-show="age<18">Eres menor de edad</h1>
    <h1 v-show="age>18">Eres mayor de edad</h1>
</template> -->

<!--forma de declrar con Composition API -->
<!-- <script lang="ts">
    import { defineComponent } from 'vue';
    export default defineComponent({
        name: "ExampleSelective",
        setup() {
            let age = 10 
            return {age}
        }
    })
</script> -->

<!--Esta forma de setup es la mas simple-->

<!--Forma de declarar con abreviatura SETUP-->
<script lang="ts" setup>
    let age = 19
</script>

<style scoped></style>
