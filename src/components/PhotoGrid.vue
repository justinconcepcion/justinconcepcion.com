<script setup lang="ts">
import { onMounted, ref } from 'vue';

export interface Photo {
  src: string;
  alt: string;
  width: number;
  height: number;
}

const props = defineProps<{
  photos: Photo[];
}>();

const lightboxOpen = ref(false);
const currentIndex = ref(0);

function openLightbox(index: number) {
  currentIndex.value = index;
  lightboxOpen.value = true;
  document.body.style.overflow = 'hidden';
}

function closeLightbox() {
  lightboxOpen.value = false;
  document.body.style.overflow = '';
}

function next() {
  currentIndex.value = (currentIndex.value + 1) % props.photos.length;
}

function prev() {
  currentIndex.value = (currentIndex.value - 1 + props.photos.length) % props.photos.length;
}

function onKeydown(e: KeyboardEvent) {
  if (!lightboxOpen.value) return;
  if (e.key === 'Escape') closeLightbox();
  if (e.key === 'ArrowRight') next();
  if (e.key === 'ArrowLeft') prev();
}

onMounted(() => {
  document.addEventListener('keydown', onKeydown);
});
</script>

<template>
  <!-- Masonry Grid -->
  <div class="columns-1 sm:columns-2 lg:columns-3 gap-4 space-y-4">
    <div
      v-for="(photo, i) in photos"
      :key="i"
      class="break-inside-avoid cursor-pointer group"
      @click="openLightbox(i)"
    >
      <div class="relative overflow-hidden rounded-lg">
        <img
          :src="photo.src"
          :alt="photo.alt"
          :width="photo.width"
          :height="photo.height"
          class="w-full h-auto object-cover transition-transform duration-500 group-hover:scale-105"
          loading="lazy"
        />
        <div class="absolute inset-0 bg-charcoal/0 group-hover:bg-charcoal/20 transition-all duration-300" />
      </div>
    </div>
  </div>

  <!-- Lightbox -->
  <Teleport to="body">
    <div
      v-if="lightboxOpen"
      class="fixed inset-0 z-[100] bg-charcoal/95 backdrop-blur-sm flex items-center justify-center"
      @click.self="closeLightbox"
    >
      <button
        class="absolute top-6 right-6 text-stone-400 hover:text-stone-300 text-2xl z-10"
        @click="closeLightbox"
        aria-label="Close lightbox"
      >
        &times;
      </button>

      <button
        class="absolute left-4 top-1/2 -translate-y-1/2 text-stone-400 hover:text-stone-300 text-3xl z-10 px-3 py-2"
        @click="prev"
        aria-label="Previous photo"
      >
        &#8249;
      </button>

      <img
        :src="photos[currentIndex].src"
        :alt="photos[currentIndex].alt"
        class="max-h-[85vh] max-w-[90vw] object-contain"
      />

      <button
        class="absolute right-4 top-1/2 -translate-y-1/2 text-stone-400 hover:text-stone-300 text-3xl z-10 px-3 py-2"
        @click="next"
        aria-label="Next photo"
      >
        &#8250;
      </button>

      <p class="absolute bottom-6 left-1/2 -translate-x-1/2 text-stone-500 text-sm font-mono">
        {{ currentIndex + 1 }} / {{ photos.length }}
      </p>
    </div>
  </Teleport>
</template>
