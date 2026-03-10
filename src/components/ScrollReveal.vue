<script setup lang="ts">
import { ref, onMounted } from 'vue';

const el = ref<HTMLElement | null>(null);
const isVisible = ref(false);

onMounted(() => {
  if (!el.value) return;

  const observer = new IntersectionObserver(
    ([entry]) => {
      if (entry.isIntersecting) {
        isVisible.value = true;
        observer.disconnect();
      }
    },
    { threshold: 0.1 }
  );

  observer.observe(el.value);
});
</script>

<template>
  <div
    ref="el"
    class="transition-all duration-700 ease-out"
    :class="isVisible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-8'"
  >
    <slot />
  </div>
</template>
