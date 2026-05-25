<script setup>
import { onMounted, onUnmounted } from 'vue'

onMounted(() => {
  console.log('CarouselBanner mounted')
})

onUnmounted(() => {
  console.log('CarouselBanner unmounted')
})

const slides = [
  {
    id: 1,
    image: 'https://images.unsplash.com/photo-1542291026-7eec264c27ff?auto=format&fit=crop&w=1200&q=80',
    title: 'Step Into Style',
    subtitle: 'New arrivals just dropped — shop the freshest kicks.',
  },
  {
    id: 2,
    image: 'https://images.unsplash.com/photo-1606107557195-0e29a4b5b4aa?auto=format&fit=crop&w=1200&q=80',
    title: 'Run Further',
    subtitle: 'Performance shoes built for every terrain.',
  },
  {
    id: 3,
    image: 'https://images.unsplash.com/photo-1638247025967-b4e38f787b76?auto=format&fit=crop&w=1200&q=80',
    title: 'Boots Season',
    subtitle: 'Rugged, stylish, and ready for adventure.',
  },
]
</script>

<template>
  <div class="carousel w-full rounded-box overflow-hidden shadow-xl">
    <div
      v-for="slide in slides"
      :key="slide.id"
      :id="`slide${slide.id}`"
      class="carousel-item relative w-full"
    >
      <img
        :src="slide.image"
        :alt="slide.title"
        class="w-full object-cover h-72 md:h-96"
      />

      <!-- Overlay text -->
      <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent flex flex-col justify-end p-8">
        <h2 class="text-white text-3xl font-bold">{{ slide.title }}</h2>
        <p class="text-white/80 mt-1">{{ slide.subtitle }}</p>
      </div>

      <!-- Prev / Next arrows -->
      <div class="absolute left-5 right-5 top-1/2 flex -translate-y-1/2 transform justify-between">
        <a
          :href="`#slide${slide.id === 1 ? slides.length : slide.id - 1}`"
          class="btn btn-circle btn-sm opacity-80"
        >❮</a>
        <a
          :href="`#slide${slide.id === slides.length ? 1 : slide.id + 1}`"
          class="btn btn-circle btn-sm opacity-80"
        >❯</a>
      </div>
    </div>
  </div>
</template>
