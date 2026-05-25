<script setup>
import { onMounted, onUnmounted } from 'vue'
import CarouselBanner from '@/components/CarouselBanner.vue'
import ProductCard from '@/components/ProductCard.vue'

const props = defineProps({
  products: {
    type: Array,
    default: () => [],
  },
})

onMounted(() => {
  console.log(`HomeView mounted — ${props.products.length} products loaded`)
})

onUnmounted(() => {
  console.log('HomeView unmounted')
})
</script>

<template>
  <div class="space-y-8">
    <CarouselBanner />

    <section>
      <h2 class="text-2xl font-bold mb-4">Our Collection</h2>
      <div class="grid gap-5 sm:grid-cols-2 lg:grid-cols-4">
        <ProductCard
          v-for="product in products"
          :key="product.id"
          :product="product"
        />
      </div>
    </section>
  </div>
</template>
