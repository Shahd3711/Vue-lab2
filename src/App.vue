<script setup>
import { ref, computed } from 'vue'
import NavBar from '@/components/NavBar.vue'

const products = ref([
  {
    id: 1,
    name: 'Cozy Sneakers',
    description: 'High-quality sneakers that go with everything you wear.',
    image: 'https://images.unsplash.com/photo-1542291026-7eec264c27ff?auto=format&fit=crop&w=600&q=80',
    badge: 'NEW',
    price: 120,
    discount: 20,
    stock: 10,
    tags: ['Fashion', 'Casual', 'Sport'],
  },
  {
    id: 2,
    name: 'Running Shoes',
    description: 'Built for speed and comfort on any terrain.',
    image: 'https://images.unsplash.com/photo-1606107557195-0e29a4b5b4aa?auto=format&fit=crop&w=600&q=80',
    badge: '',
    price: 90,
    discount: 10,
    stock: 5,
    tags: ['Sport', 'Running'],
  },
  {
    id: 3,
    name: 'Casual Boots',
    description: 'Rugged boots for everyday adventures.',
    image: 'https://images.unsplash.com/photo-1638247025967-b4e38f787b76?auto=format&fit=crop&w=600&q=80',
    badge: 'SALE',
    price: 150,
    discount: 0,
    stock: 8,
    tags: ['Casual', 'Winter'],
  },
  {
    id: 4,
    name: 'Flip Flops',
    description: 'Light and breezy for sunny days.',
    image: 'https://images.unsplash.com/photo-1603487742131-4160ec999306?auto=format&fit=crop&w=600&q=80',
    badge: '',
    price: 30,
    discount: 50,
    stock: 20,
    tags: ['Summer', 'Casual'],
  },
])

// Bonus: total stock across all products for NavBar
const totalStock = computed(() =>
  products.value.reduce((sum, p) => sum + p.stock, 0)
)

// Handles 'buy' event emitted up from ProductDetails → ProductView → here
const handleBuy = (productId) => {
  const product = products.value.find((p) => p.id === productId)
  if (product && product.stock > 0) {
    product.stock--
  }
}
</script>

<template>
  <div class="min-h-screen bg-base-200">
    <div class="mx-auto flex min-h-screen max-w-6xl flex-col gap-8 px-4 py-6 md:px-8">

      <NavBar :total-stock="totalStock" />

      <main class="flex-1">
        <RouterView :products="products" @buy="handleBuy" />
      </main>

      <footer class="footer footer-center rounded-box bg-base-100 p-6 shadow">
        <aside>
          <p class="text-lg font-semibold">Shahooda's Shop ᥫ᭡</p>
          <p class="text-base-content/70">Made with love &amp; good taste</p>
        </aside>
      </footer>

    </div>
  </div>
</template>
