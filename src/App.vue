<script setup lang="ts">
import ContactForm from './components/ContactForm.vue'
import FilterableList from './components/FilterableList.vue'

const frenchCities = [
  'Paris',
  'Lyon',
  'Marseille',
  'Bordeaux',
  'Lille',
  'Nantes',
  'Strasbourg',
  'Toulouse',
]
</script>

<template>
  <main>
    <h2>Filterable List</h2>
    <FilterableList :items="frenchCities" />

    <h2>Contact Form</h2>
    <ContactForm />
  </main>
</template>

<style scoped></style>
