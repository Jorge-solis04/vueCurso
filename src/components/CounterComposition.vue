<template>
    <h1>{{ counter }}</h1>
    <button @click="addCounter">Click</button>
</template>
<!--Esta es la forma larga de declarar un componente sin setup-->

<!-- <script lang="ts">
    import { defineComponent, Ref, ref } from 'vue';
    export default defineComponent({
        name: "CounterComposition",
        setup(){
            let counter: Ref = ref(0);
            const addCounter = ():void => {
                counter.value++;
            };
            return {counter, addCounter}
        }
    })
</script> -->

<!--Esta es la version corta para declarar componentes-->

<script lang="ts" setup>
    import { Ref, ref } from 'vue';
    let counter: Ref = ref(0)
    const addCounter = () =>{
        counter.value++
    }
</script>