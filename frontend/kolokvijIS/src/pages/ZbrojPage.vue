<template>
    <q-page class="q-pa-md">
        <div class="text-h4 q-mb-md">Zbroj</div>

        <div class="q-gutter-md" style="max-width: 350px;">
            <q-input v-model.number="broj1" type="number" label="Prvi broj" outlined />
            <q-input v-model.number="broj2" type="number" label="Drugi broj" outlined />

            <q-btn label="Zbroji" color="primary" @click="zbroji" />
        </div>
    </q-page>
</template>

<script setup>
import { ref } from 'vue'

const broj1 = ref (0)
const broj2 = ref (0)

function zbroji() {
    const rezultat = Number(broj1.value) + Number(broj2.value)
    console.log('Zbroj:', rezultat +1)
}
</script>

