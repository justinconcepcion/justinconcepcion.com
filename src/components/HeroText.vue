<script setup lang="ts">
import { ref, onMounted } from 'vue';

const lines = ['Backend Engineer.', 'Photographer.'];
const visibleLines = ref<number[]>([]);

onMounted(() => {
  lines.forEach((_, i) => {
    setTimeout(() => {
      visibleLines.value.push(i);
    }, 400 + i * 300);
  });
});
</script>

<template>
  <div class="space-y-2">
    <h1
      v-for="(line, i) in lines"
      :key="i"
      class="text-4xl sm:text-5xl md:text-7xl font-bold tracking-tight transition-all duration-700 ease-out"
      :class="
        visibleLines.includes(i)
          ? 'opacity-100 translate-y-0'
          : 'opacity-0 translate-y-4'
      "
      :style="{ color: i === 0 ? 'var(--color-stone-300)' : 'var(--color-accent)' }"
    >
      {{ line }}
    </h1>
  </div>
</template>
