<template>
  <div class="editor-container">
    <VueFlow
      v-model:nodes="nodes"
      v-model:edges="edges"
      :default-viewport="{ zoom: 1, x: 0, y: 0 }"
      :min-zoom="0.2"
      :max-zoom="4"
      fit-view-on-init
      @node-drag-stop="onNodeDragStop"
      @connect="onConnect"
    >
      <!-- Minimap để xem tổng quan đồ thị -->
      <MiniMap />

      <!-- Nút điều khiển zoom/pan -->
      <Controls />

      <!-- Nền đồ thị (lưới chấm) -->
      <Background variant="dots" />
    </VueFlow>

    <!-- Các nút tùy chỉnh để thêm elements -->
    <div class="controls-panel">
      <button @click="addNode">Thêm Nút Mới</button>
      <button @click="saveDiagram">Lưu Đồ Thị (JSON)</button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { VueFlow, MiniMap, Controls, Background } from '@vue-flow/core';

// Khởi tạo nodes và edges
const nodes = ref([
  { id: '1', type: 'input', label: 'Nút Bắt Đầu', position: { x: 250, y: 5 } },
  { id: '2', label: 'Nút 2', position: { x: 100, y: 100 } },
]);

const edges = ref([
  { id: 'e1-2', source: '1', target: '2', animated: true },
]);

// Hàm thêm nút mới
const addNode = () => {
  const newId = (nodes.value.length + 1).toString();
  nodes.value.push({
    id: newId,
    label: `Nút ${newId}`,
    position: { x: 100, y: 100 },
  });
};

// Xử lý khi kéo thả nút
const onNodeDragStop = (event) => {
  console.log('Nút được kéo đến vị trí mới:', event.node.position);
};

// Xử lý kết nối cạnh mới
const onConnect = (params) => {
  edges.value.push({
    id: `e${params.source}-${params.target}`,
    source: params.source,
    target: params.target,
    animated: true,
  });
};

// Lưu đồ thị dưới dạng JSON (có thể mở rộng để export PNG/XML)
const saveDiagram = () => {
  const diagramData = { nodes: nodes.value, edges: edges.value };
  console.log('Dữ liệu đồ thị:', JSON.stringify(diagramData));
  // Ở đây bạn có thể dùng thư viện như FileSaver để tải file JSON
};
</script>

<style scoped>
.editor-container {
  height: 100vh;
  width: 100vw;
  position: relative;
}
.controls-panel {
  position: absolute;
  top: 10px;
  left: 10px;
  z-index: 10;
}
button {
  margin-right: 10px;
  padding: 8px 16px;
  background-color: #007bff;
  color: white;
  border: none;
  cursor: pointer;
}
</style>