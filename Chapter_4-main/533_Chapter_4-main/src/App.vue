<script setup>
import { ref } from 'vue'
import SelectableList from './components/ListComponent.vue'

const items = ref([
  { id: 1, name: 'Apple', selected: false },
  { id: 2, name: 'Banana', selected: false },
  { id: 3, name: 'Orange', selected: false },
])

function handleSelectionChange(payload) {
  console.log('Selection changed:', payload)
}
</script>

<template>
  <SelectableList
    v-model:items="items"
    title="My Shopping List"
    @selection-change="handleSelectionChange"
  />
</template>
