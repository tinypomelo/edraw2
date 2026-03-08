<!-- RectangleNode.vue -->
<template>
  <div class="rectangle-node">
    {{ label }}
  </div>
</template>

<script setup>
defineProps({
  label: String
});
</script>

<style scoped>
.rectangle-node {
  background: lightgreen;
  padding: 10px;
  border: 1px solid green;
  border-radius: 0;
}
</style>