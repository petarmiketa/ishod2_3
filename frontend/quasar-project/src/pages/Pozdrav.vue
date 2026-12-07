<template>

<q-page class="q-pa-md flex flex-center">
    <q-card style="width: 100%; max-width: 400px">
      <q-card-section>
        <div class="text-h6">Unos i pozdrav</div>
      </q-card-section>

      <q-card-section class="q-gutter-md">
        <q-input
          v-model="ime"
          label="Unesite vaše ime"
          outlined
          clearable
        />

        <q-btn
          label="Pozdrav"
          color="primary"
          class="full-width"
          @click="prikaziPozdrav"
        />
      </q-card-section>

      <q-card-section v-if="poruka" class="bg-blue-1 text-primary">
        <div class="text-subtitle1">{{ poruka }}</div>
      </q-card-section>
    </q-card>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'


const ime = ref('')
const poruka = ref('')


const prikaziPozdrav = () => {
  if (ime.value && ime.value.trim() !== '') {
    poruka.value = `Pozdrav, ${ime.value.trim()}!`
  } else {
    poruka.value = 'Molimo prvo unesite svoje ime.'
  }
}

</script>


