<!-- CustomEdge.vue -->
<template>
  <BezierEdge
    :id="id"
    :source-x="sourceX"
    :source-y="sourceY"
    :target-x="targetX"
    :target-y="targetY"
    :source-position="sourcePosition"
    :target-position="targetPosition"
    :style="style"
    :animated="animated"
  />
</template>

<script setup>
import { BezierEdge } from '@vue-flow/core';

defineProps({
  id: String,
  sourceX: Number,
  sourceY: Number,
  targetX: Number,
  targetY: Number,
  sourcePosition: String,
  targetPosition: String,
  style: Object,
  animated: Boolean
});
</script>