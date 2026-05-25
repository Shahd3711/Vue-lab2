<script setup>
import { computed, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  product: {
    type: Object,
    required: true,
  },
})

const emit = defineEmits(['buy'])

const discountedPrice = computed(() => {
  if (!props.product.price) return 0
  if (props.product.discount === 0) return props.product.price
  return (props.product.price * (1 - props.product.discount / 100)).toFixed(2)
})

const formattedPrice = computed(() =>
  new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' }).format(discountedPrice.value)
)

const originalPrice = computed(() =>
  new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' }).format(props.product.price)
)

const stockLabel = computed(() =>
  props.product.stock > 0 ? `${props.product.stock} in stock` : 'Out of Stock'
)

const stockClass = computed(() =>
  props.product.stock > 0 ? 'badge-success' : 'badge-error'
)

const handleBuy = () => {
  emit('buy', props.product.id)
}

onMounted(() => {
  console.log('ProductDetails mounted')
})

onUnmounted(() => {
  console.log('ProductDetails unmounted')
})
</script>

<template>
  <article class="space-y-5">
    <div class="flex flex-wrap items-center gap-2">
      <h1 class="text-3xl font-bold md:text-4xl">{{ product.name }}</h1>
      <span
        v-if="product.badge"
        class="badge badge-lg font-bold"
        :class="product.badge === 'SALE' ? 'badge-error' : 'badge-primary'"
      >
        {{ product.badge }}
      </span>
    </div>

    <p class="text-base-content/80 text-lg">{{ product.description }}</p>

    <div class="flex flex-wrap gap-2">
      <span
        v-for="tag in product.tags"
        :key="tag"
        class="badge badge-outline"
      >
        #{{ tag }}
      </span>
    </div>

    <div class="flex flex-wrap items-end gap-3">
      <p class="text-3xl font-bold text-primary">{{ formattedPrice }}</p>
      <p v-if="product.discount > 0" class="text-lg line-through text-base-content/50">
        {{ originalPrice }}
      </p>
      <span v-if="product.discount > 0" class="badge badge-accent font-bold">
        -{{ product.discount }}% off
      </span>
    </div>

    <div>
      <span class="badge badge-lg" :class="stockClass">{{ stockLabel }}</span>
    </div>

    <button
      class="btn btn-primary btn-wide"
      :disabled="product.stock === 0"
      @click="handleBuy"
    >
      {{ product.stock === 0 ? 'Out of Stock' : 'Buy Now 🛍️' }}
    </button>
  </article>
</template>
