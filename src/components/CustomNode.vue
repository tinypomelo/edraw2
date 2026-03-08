<template>
  <div style="padding: 10px; background: white; border: 1px solid black; border-radius: 5px; width: 150px; text-align: center;">
    {{ props.label }}
    <!-- Handles trên top: left, center (target), right -->
    <Handle id="top-left" type="target" position="top" style="left: 25%; background: black;" />
    <Handle id="top-center" type="target" position="top" style="background: black;" />
    <Handle id="top-right" type="source" position="top" style="left: 75%; background: black;" />

    <!-- Handles dưới bottom: left, center (source), right -->
    <Handle id="bottom-left" type="target" position="bottom" style="left: 25%; background: black;" />
    <Handle id="bottom-center" type="source" position="bottom" style="background: black;" />
    <Handle id="bottom-right" type="source" position="bottom" style="left: 75%; background: black;" />

    <!-- Handles bên left: top, center (target), bottom -->
    <Handle id="left-top" type="target" position="left" style="top: 25%; background: black;" />
    <Handle id="left-center" type="target" position="left" style="background: black;" />
    <Handle id="left-bottom" type="source" position="left" style="top: 75%; background: black;" />

    <!-- Handles bên right: top, center (source), bottom -->
    <Handle id="right-top" type="target" position="right" style="top: 25%; background: black;" />
    <Handle id="right-center" type="source" position="right" style="background: black;" />
    <Handle id="right-bottom" type="source" position="right" style="top: 75%; background: black;" />
  </div>
</template>

<script setup>
import { Handle } from '@vue-flow/core';
const props = defineProps({
  label: String
});
</script>