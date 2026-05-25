<script setup>
import { onMounted, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

onMounted(() => {
  console.log('NotFoundView mounted')
})

onUnmounted(() => {
  console.log('NotFoundView unmounted')
})
</script>

<template>
  <div class="card bg-base-100 shadow-xl">
    <div class="card-body items-center text-center py-20 gap-6">
      <p class="text-8xl">👟</p>
      <h1 class="text-5xl font-bold">404</h1>
      <p class="text-xl text-base-content/70">Oops — we couldn't find that page.</p>
      <RouterLink to="/" class="btn btn-primary btn-wide">
        ← Back to Home
      </RouterLink>
    </div>
  </div>
</template>
