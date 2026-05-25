<script setup>
import { ref, onMounted, onUnmounted, watch } from 'vue'
import ProductDetails from '@/components/ProductDetails.vue'
import ProductCard from '@/components/ProductCard.vue'

const props = defineProps({
  productId: {
    type: Number,
    required: true,
  },
  products: {
    type: Array,
    default: () => [],
  },
})

const emit = defineEmits(['buy'])

const featuredProduct = ref({})
const relatedProducts = ref([])

const getPageData = () => {
  featuredProduct.value = props.products.find((p) => p.id === props.productId)
  relatedProducts.value = props.products.filter((p) => p.id !== props.productId)
}

// Relay buy event up to App.vue
const handleBuy = (productId) => {
  emit('buy', productId)
}

onMounted(() => {
  getPageData()
  console.log(`ProductView mounted for ID: ${props.productId}`)
})

onUnmounted(() => {
  console.log('ProductView unmounted')
})

// Re-run when productId changes (navigating product → product)
watch(() => props.productId, getPageData, { immediate: false })
</script>

<template>
  <div class="space-y-8">
    <!-- Product not found -->
    <div v-if="!featuredProduct" class="alert alert-error">
      <span>Product not found.</span>
    </div>

    <template v-else>
      <!-- Hero section: image + details -->
      <section class="card bg-base-100 shadow-xl">
        <div class="card-body gap-6 lg:flex-row lg:items-center">
          <figure class="overflow-hidden rounded-box border border-base-300 bg-base-200 lg:min-h-[400px] lg:w-1/2">
            <img
              :src="featuredProduct.image"
              :alt="featuredProduct.name"
              class="h-full w-full object-cover"
              loading="lazy"
            />
          </figure>

          <div class="lg:w-1/2">
            <ProductDetails
              :product="featuredProduct"
              @buy="handleBuy"
            />
          </div>
        </div>
      </section>

      <!-- Related products -->
      <section class="rounded-box bg-base-100 p-5 shadow-xl md:p-6">
        <header class="mb-4 flex items-center justify-between">
          <h2 class="text-2xl font-bold">You Might Also Love</h2>
          <span class="badge badge-neutral">{{ relatedProducts.length }} items</span>
        </header>

        <div class="grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
          <ProductCard
            v-for="product in relatedProducts"
            :key="product.id"
            :product="product"
          />
        </div>
      </section>
    </template>
  </div>
</template>
