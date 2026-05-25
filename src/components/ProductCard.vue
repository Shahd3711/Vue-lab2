<script setup>
import { computed, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  product: {
    type: Object,
    required: true,
  },
})

const discountedPrice = computed(() => {
  if (props.product.discount === 0) return props.product.price
  return (props.product.price * (1 - props.product.discount / 100)).toFixed(2)
})

const formattedPrice = computed(() =>
  new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' }).format(discountedPrice.value)
)

const stockClass = computed(() =>
  props.product.stock > 0 ? 'badge-success' : 'badge-error'
)

const stockLabel = computed(() =>
  props.product.stock > 0 ? `${props.product.stock} left` : 'Out of stock'
)

onMounted(() => {
  console.log(`ProductCard mounted — ${props.product.name}`)
})

onUnmounted(() => {
  console.log(`ProductCard unmounted — ${props.product.name}`)
})
</script>

<template>
  <article class="card h-full bg-base-100 shadow-md transition hover:shadow-xl hover:-translate-y-1 duration-200">
    <figure class="aspect-video overflow-hidden bg-base-200 relative">
      <img
        :src="product.image"
        :alt="product.name"
        class="h-full w-full object-cover"
        loading="lazy"
      />
      <span
        v-if="product.badge"
        class="badge badge-primary absolute top-2 left-2 font-bold"
        :class="product.badge === 'SALE' ? 'badge-error' : 'badge-primary'"
      >
        {{ product.badge }}
      </span>
    </figure>

    <div class="card-body gap-2">
      <h3 class="card-title text-lg">{{ product.name }}</h3>

      <div class="flex flex-wrap gap-1">
        <span
          v-for="tag in product.tags"
          :key="tag"
          class="badge badge-outline badge-sm"
        >
          #{{ tag }}
        </span>
      </div>

      <div class="card-actions mt-auto items-center justify-between pt-2">
        <div>
          <span class="text-lg font-semibold">{{ formattedPrice }}</span>
          <span v-if="product.discount > 0" class="ml-2 text-sm line-through text-base-content/50">
            ${{ product.price }}
          </span>
          <div class="mt-1">
            <span class="badge badge-sm" :class="stockClass">{{ stockLabel }}</span>
          </div>
        </div>

        <RouterLink :to="{ name: 'product', params: { id: product.id } }">
          <button class="btn btn-sm btn-primary" :disabled="product.stock === 0">
            View Product
          </button>
        </RouterLink>
      </div>
    </div>
  </article>
</template>
