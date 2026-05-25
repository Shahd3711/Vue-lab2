<script setup>
import { onMounted, onUnmounted } from 'vue'

onMounted(() => {
  console.log('AboutView mounted')
})

onUnmounted(() => {
  console.log('AboutView unmounted')
})
</script>

<template>
  <div class="card bg-base-100 shadow-xl">
    <div class="card-body gap-6 max-w-2xl mx-auto w-full py-12">
      <h1 class="text-4xl font-bold">About Us</h1>

      <div class="divider"></div>

      <div class="space-y-4">
        <div class="flex flex-wrap gap-2">
          <div class="badge badge-outline badge-lg">ITI — Information Technology Institute</div>
          <div class="badge badge-primary badge-lg">VueJS Course — Day 2</div>
        </div>

        <p class="text-base-content/80 text-lg leading-relaxed">
          Welcome to <strong>Shahooda's Shop ᥫ᭡</strong> — a curated collection of
          shoes built with love and Vue 3. This project is a multi-page SPA created
          as Lab 2 of the VueJS course at ITI, demonstrating Vue Router, lifecycle
          hooks, props &amp; emits, and component composition patterns.
        </p>

        <p class="text-base-content/80 leading-relaxed">
          From cozy everyday sneakers to rugged boots and everything in between,
          we believe great footwear is the foundation of every outfit — and every
          great Vue app starts with a solid component architecture.
        </p>
      </div>

      <div class="divider"></div>

      <div class="stats shadow">
        <div class="stat">
          <div class="stat-title">Products</div>
          <div class="stat-value text-primary">4</div>
          <div class="stat-desc">In our collection</div>
        </div>
        <div class="stat">
          <div class="stat-title">Views</div>
          <div class="stat-value text-secondary">3</div>
          <div class="stat-desc">Home, Product, About</div>
        </div>
        <div class="stat">
          <div class="stat-title">Components</div>
          <div class="stat-value">4</div>
          <div class="stat-desc">NavBar, Carousel, Card, Details</div>
        </div>
      </div>

      <RouterLink to="/" class="btn btn-primary btn-wide self-start">
        ← Back to Shop
      </RouterLink>
    </div>
  </div>
</template>
