<script setup>
import { onMounted, onUnmounted } from 'vue'

defineProps({
  totalStock: {
    type: Number,
    default: 0,
  },
})

onMounted(() => {
  console.log('NavBar mounted')
})

onUnmounted(() => {
  console.log('NavBar unmounted')
})
</script>

<template>
  <header class="rounded-box bg-base-100 shadow">
    <nav class="navbar">
      <div class="flex-1">
        <RouterLink to="/" class="btn btn-ghost text-xl normal-case">
          Shahooda's Shop ᥫ᭡
        </RouterLink>
      </div>

      <div class="flex-none items-center gap-2">
        <!-- Bonus: live stock counter -->
        <div class="badge badge-primary badge-lg gap-1 hidden sm:flex">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 13V6a2 2 0 00-2-2H6a2 2 0 00-2 2v7m16 0v5a2 2 0 01-2 2H6a2 2 0 01-2-2v-5m16 0h-2.586a1 1 0 00-.707.293l-2.414 2.414a1 1 0 01-.707.293h-3.172a1 1 0 01-.707-.293l-2.414-2.414A1 1 0 006.586 13H4" />
          </svg>
          {{ totalStock }} in stock
        </div>

        <!-- Mobile dropdown -->
        <div class="dropdown dropdown-end md:hidden">
          <label tabindex="0" class="btn btn-ghost btn-circle">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
          </label>
          <ul tabindex="0" class="menu menu-sm dropdown-content z-[1] mt-3 w-52 rounded-box bg-base-100 p-2 shadow">
            <li><RouterLink to="/">Home</RouterLink></li>
            <li><RouterLink to="/product/1">Products</RouterLink></li>
            <li><RouterLink to="/about">About</RouterLink></li>
          </ul>
        </div>

        <!-- Desktop links -->
        <ul class="menu menu-horizontal hidden gap-1 px-1 md:flex">
          <li><RouterLink to="/">Home</RouterLink></li>
          <li><RouterLink to="/product/1">Products</RouterLink></li>
          <li><RouterLink to="/about">About</RouterLink></li>
        </ul>
      </div>
    </nav>
  </header>
</template>
