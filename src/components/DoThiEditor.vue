<!-- DoThiEditor.vue (Phiên bản cập nhật cho dự án vẽ đồ thị giống draw.io bằng VueJS) -->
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
      @edge-click="onEdgeClick"
      @node-click="onNodeClick"
      @pane-contextmenu="hideContextMenu"
      @pane-click="hideContextMenu"
      multi-selection-active
      snap-to-grid
      :snap-grid="[16, 16]"
    >
      <!-- Đăng ký custom node types -->
      <template #node-custom="nodeProps">
        <CustomNode v-bind="nodeProps" />
      </template>
      <template #node-rectangle="nodeProps">
        <RectangleNode v-bind="nodeProps" />
      </template>
      <template #node-ellipse="nodeProps">
        <EllipseNode v-bind="nodeProps" />
      </template>

      <!-- Minimap để xem tổng quan đồ thị -->
      <MiniMap />

      <!-- Nút điều khiển zoom/pan -->
      <Controls />

      <!-- Nền đồ thị (lưới chấm) -->
      <Background variant="dots" />

      <!-- Context menu cho edge -->
      <div
        v-if="contextMenu.visible && contextMenu.type === 'edge'"
        class="context-menu"
        :style="{ top: `${contextMenu.y}px`, left: `${contextMenu.x}px` }"
      >
        <button @click="deleteSelectedEdge">Xóa Edge</button>
        <button @click="changeEdgeColor('red')">Đổi Màu Đỏ</button>
        <button @click="changeEdgeColor('blue')">Đổi Màu Xanh Dương</button>
        <button @click="changeEdgeColor('green')">Đổi Màu Xanh Lá</button>
        <button @click="toggleEdgeDash">Chuyển Nét (Liền/Đứt)</button>
        <button @click="changeEdgeWidth(1)">Độ Dày 1px</button>
        <button @click="changeEdgeWidth(2)">Độ Dày 2px</button>
        <button @click="changeEdgeWidth(3)">Độ Dày 3px</button>
      </div>

      <!-- Context menu cho node -->
      <div
        v-if="contextMenu.visible && contextMenu.type === 'node'"
        class="context-menu"
        :style="{ top: `${contextMenu.y}px`, left: `${contextMenu.x}px` }"
      >
        <button @click="editNodeLabel">Chỉnh Sửa Nhãn</button>
        <button @click="changeNodeColor('lightblue')">Đổi Màu Xanh Nhạt</button>
        <button @click="changeNodeColor('lightgreen')">Đổi Màu Xanh Lá Nhạt</button>
        <button @click="changeNodeColor('lightyellow')">Đổi Màu Vàng Nhạt</button>
        <button @click="deleteSelectedNode">Xóa Node</button>
      </div>
    </VueFlow>

    <!-- Các nút tùy chỉnh để thêm elements -->
    <div class="controls-panel">
      <button @click="addNode('custom')">Thêm Nút Custom</button>
      <button @click="addNode('rectangle')">Thêm Hình Chữ Nhật</button>
      <button @click="addNode('ellipse')">Thêm Hình Elip</button>
      <button @click="saveDiagram">Lưu Đồ Thị (JSON)</button>
      <button @click="loadDiagram">Tải Đồ Thị (JSON)</button>
      <button @click="exportToSVG">Xuất SVG</button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import { VueFlow, MiniMap, Controls, Background, useVueFlow } from '@vue-flow/core';
import CustomNode from './CustomNode.vue';
import RectangleNode from './RectangleNode.vue';
import EllipseNode from './EllipseNode.vue';

const { removeEdges, removeNodes, getSelectedEdges, getSelectedNodes, updateEdge, updateNode } = useVueFlow();

// Khởi tạo nodes và edges với custom type
const nodes = ref([
  { id: '1', type: 'custom', label: 'Nút Bắt Đầu', position: { x: 250, y: 5 } },
  { id: '2', type: 'rectangle', label: 'Nút 2', position: { x: 100, y: 100 } },
]);

const edges = ref([
  { id: 'e1-2', source: '1', target: '2', animated: true, style: { stroke: 'black' } },
]);

// Context menu state
const contextMenu = ref({
  visible: false,
  x: 0,
  y: 0,
  type: null, // 'node' or 'edge'
  selectedId: null,
});

// Hàm thêm nút mới với loại shape, không tự động thêm edge
const addNode = (type = 'custom') => {
  const newId = (nodes.value.length + 1).toString();

  nodes.value.push({
    id: newId,
    type,
    label: `Nút ${newId}`,
    position: { x: Math.random() * 500, y: Math.random() * 500 },
  });
};

// Xử lý khi kéo thả nút
const onNodeDragStop = (event) => {
  console.log('Nút được kéo đến vị trí mới:', event.node.position);
};

// Xử lý kết nối cạnh mới
const onConnect = (params) => {
  edges.value.push({
    id: `e${params.source}-${params.target}-${params.sourceHandle || 'default'}-${params.targetHandle || 'default'}`,
    source: params.source,
    target: params.target,
    sourceHandle: params.sourceHandle,
    targetHandle: params.targetHandle,
    animated: true,
    style: { stroke: 'black' },
  });
  console.log('Kết nối mới:', params);
};

// Xử lý click trên edge để hiển thị context menu
const onEdgeClick = (event) => {
  contextMenu.value.visible = true;
  contextMenu.value.x = event.event.clientX;
  contextMenu.value.y = event.event.clientY;
  contextMenu.value.type = 'edge';
  contextMenu.value.selectedId = event.edge.id;
};

// Xử lý click trên node để hiển thị context menu
const onNodeClick = (event) => {
  contextMenu.value.visible = true;
  contextMenu.value.x = event.event.clientX;
  contextMenu.value.y = event.event.clientY;
  contextMenu.value.type = 'node';
  contextMenu.value.selectedId = event.node.id;
};

// Ẩn context menu
const hideContextMenu = () => {
  contextMenu.value.visible = false;
  contextMenu.value.type = null;
};

// Xóa edge được chọn qua menu
const deleteSelectedEdge = () => {
  if (contextMenu.value.selectedId && contextMenu.value.type === 'edge') {
    removeEdges([{ id: contextMenu.value.selectedId }]);
    hideContextMenu();
  }
};

// Đổi màu edge
const changeEdgeColor = (color) => {
  if (contextMenu.value.selectedId && contextMenu.value.type === 'edge') {
    const edgeId = contextMenu.value.selectedId;
    const currentEdge = edges.value.find(e => e.id === edgeId);
    if (currentEdge) {
      const newStyle = { ...(currentEdge.style || {}), stroke: color };
      updateEdge(currentEdge, { ...currentEdge, style: newStyle });
    }
    hideContextMenu();
  }
};

// Toggle nét đứt/liền
const toggleEdgeDash = () => {
  if (contextMenu.value.selectedId && contextMenu.value.type === 'edge') {
    const edgeId = contextMenu.value.selectedId;
    const currentEdge = edges.value.find(e => e.id === edgeId);
    if (currentEdge) {
      const currentStyle = currentEdge.style || {};
      const isDashed = currentStyle.strokeDasharray === '5,5';
      const newStyle = { ...currentStyle, strokeDasharray: isDashed ? undefined : '5,5' };
      updateEdge(currentEdge, { ...currentEdge, style: newStyle });
    }
    hideContextMenu();
  }
};

// Đổi độ dày edge
const changeEdgeWidth = (width) => {
  if (contextMenu.value.selectedId && contextMenu.value.type === 'edge') {
    const edgeId = contextMenu.value.selectedId;
    const currentEdge = edges.value.find(e => e.id === edgeId);
    if (currentEdge) {
      const newStyle = { ...(currentEdge.style || {}), strokeWidth: width };
      updateEdge(currentEdge, { ...currentEdge, style: newStyle });
    }
    hideContextMenu();
  }
};

// Chỉnh sửa label node
const editNodeLabel = () => {
  if (contextMenu.value.selectedId && contextMenu.value.type === 'node') {
    const newLabel = prompt('Nhập nhãn mới:');
    if (newLabel) {
      const nodeId = contextMenu.value.selectedId;
      const currentNode = nodes.value.find(n => n.id === nodeId);
      if (currentNode) {
        updateNode(currentNode, { ...currentNode, label: newLabel });
      }
    }
    hideContextMenu();
  }
};

// Đổi màu node (áp dụng cho style)
const changeNodeColor = (color) => {
  if (contextMenu.value.selectedId && contextMenu.value.type === 'node') {
    const nodeId = contextMenu.value.selectedId;
    const currentNode = nodes.value.find(n => n.id === nodeId);
    if (currentNode) {
      const newStyle = { ...(currentNode.style || {}), backgroundColor: color };
      updateNode(currentNode, { ...currentNode, style: newStyle });
    }
    hideContextMenu();
  }
};

// Xóa node được chọn
const deleteSelectedNode = () => {
  if (contextMenu.value.selectedId && contextMenu.value.type === 'node') {
    removeNodes([{ id: contextMenu.value.selectedId }]);
    hideContextMenu();
  }
};

// Xử lý phím Delete để xóa selected edges hoặc nodes
const handleKeyDown = (event) => {
  if (event.key === 'Delete') {
    const selectedEdges = getSelectedEdges.value;
    const selectedNodes = getSelectedNodes.value;
    if (selectedEdges.length > 0) {
      removeEdges(selectedEdges);
    }
    if (selectedNodes.length > 0) {
      removeNodes(selectedNodes);
    }
  }
};

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown);
});

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown);
});

// Lưu đồ thị dưới dạng JSON
const saveDiagram = () => {
  const diagramData = { nodes: nodes.value, edges: edges.value };
  const blob = new Blob([JSON.stringify(diagramData)], { type: 'application/json' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = 'diagram.json';
  a.click();
  URL.revokeObjectURL(url);
};

// Tải đồ thị từ JSON
const loadDiagram = () => {
  const input = document.createElement('input');
  input.type = 'file';
  input.accept = 'application/json';
  input.onchange = (e) => {
    const file = e.target.files[0];
    if (file) {
      const reader = new FileReader();
      reader.onload = (event) => {
        const data = JSON.parse(event.target.result);
        nodes.value = data.nodes;
        edges.value = data.edges;
      };
      reader.readAsText(file);
    }
  };
  input.click();
};

// Xuất đồ thị dưới dạng SVG (sử dụng thư viện vue-flow để export)
const exportToSVG = () => {
  // Giả sử VueFlow có hỗ trợ export, hoặc sử dụng DOM to SVG
  const svgElement = document.querySelector('.vue-flow__pane'); // Lấy pane
  if (svgElement) {
    const svgData = new XMLSerializer().serializeToString(svgElement);
    const blob = new Blob([svgData], { type: 'image/svg+xml' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'diagram.svg';
    a.click();
    URL.revokeObjectURL(url);
  }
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
.context-menu {
  position: fixed;
  background: white;
  border: 1px solid #ccc;
  padding: 10px;
  z-index: 1000;
  box-shadow: 0 2px 10px rgba(0,0,0,0.2);
}
.context-menu button {
  display: block;
  width: 100%;
  text-align: left;
  background: none;
  color: black;
  padding: 5px;
  border: none;
  cursor: pointer;
}
.context-menu button:hover {
  background: #f0f0f0;
}
</style>