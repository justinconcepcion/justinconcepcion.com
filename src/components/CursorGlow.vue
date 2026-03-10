<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue';

const x = ref(0);
const y = ref(0);
const visible = ref(false);

function onMouseMove(e: MouseEvent) {
  x.value = e.clientX;
  y.value = e.clientY;
  visible.value = true;
}

function onMouseLeave() {
  visible.value = false;
}

onMounted(() => {
  document.addEventListener('mousemove', onMouseMove);
  document.addEventListener('mouseleave', onMouseLeave);
});

onUnmounted(() => {
  document.removeEventListener('mousemove', onMouseMove);
  document.removeEventListener('mouseleave', onMouseLeave);
});
</script>

<template>
  <div
    v-if="visible"
    class="pointer-events-none fixed inset-0 z-50 transition-opacity duration-300"
    :style="{
      background: `radial-gradient(600px circle at ${x}px ${y}px, rgba(245, 158, 11, 0.06), transparent 40%)`,
    }"
    aria-hidden="true"
  />
</template>
