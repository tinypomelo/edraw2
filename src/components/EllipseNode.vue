<!-- EllipseNode.vue -->
<template>
  <div class="ellipse-node">
    {{ label }}
  </div>
</template>

<script setup>
defineProps({
  label: String
});
</script>

<style scoped>
.ellipse-node {
  background: lightyellow;
  padding: 10px;
  border: 1px solid yellow;
  border-radius: 50%;
}
</style>