<!--
React equivalent: useState (search query) + useMemo (filtered items)
-->

<script setup lang="ts">
import { computed, ref } from 'vue'

const props = defineProps<{
  items: string[]
}>()

const searchQuery = ref('')

const filteredItems = computed(() => {
  const normalizedQuery = searchQuery.value.trim().toLowerCase()
  if (normalizedQuery.length === 0) return props.items

  return props.items.filter((item) =>
    item.toLowerCase().includes(normalizedQuery),
  )
})
</script>

<template>
  <section class="filterable-list">
    <label class="field">
      <span class="label">Search</span>
      <input
        v-model="searchQuery"
        class="input"
        type="search"
        inputmode="search"
        autocomplete="off"
        placeholder="Type to filter..."
      />
    </label>

    <p v-if="filteredItems.length === 0" class="empty">
      No results found
    </p>

    <ul v-else class="list">
      <li v-for="(item, index) in filteredItems" :key="`${index}-${item}`" class="item">
        {{ item }}
      </li>
    </ul>
  </section>
</template>

<style scoped>
.filterable-list {
  display: grid;
  gap: 12px;
}

.field {
  display: grid;
  gap: 6px;
}

.label {
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.02em;
  opacity: 0.8;
}

.input {
  border: 1px solid color-mix(in oklab, currentColor 16%, transparent);
  border-radius: 10px;
  padding: 10px 12px;
  background: color-mix(in oklab, currentColor 4%, transparent);
}

.input:focus {
  outline: 2px solid color-mix(in oklab, currentColor 20%, transparent);
  outline-offset: 2px;
}

.empty {
  margin: 0;
  opacity: 0.75;
}

.list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: grid;
  gap: 8px;
}

.item {
  border: 1px solid color-mix(in oklab, currentColor 14%, transparent);
  border-radius: 10px;
  padding: 10px 12px;
  background: color-mix(in oklab, currentColor 3%, transparent);
}
</style>
