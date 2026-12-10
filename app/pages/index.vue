```vue
<script setup>
const products = [
  { id: 1, title: 'Wireless Headphones', price: 299, emoji: '🎧', category: 'Electronics' },
  { id: 2, title: 'Smart Watch', price: 499, emoji: '⌚', category: 'Accessories' },
  { id: 3, title: 'Modern Backpack', price: 199, emoji: '🎒', category: 'Fashion' },
  { id: 4, title: 'Running Shoes', price: 349, emoji: '👟', category: 'Sports' }
]
</script>

<template>
  <div class="min-h-screen bg-slate-50">
    <section class="bg-gradient-to-r from-indigo-700 to-violet-600 text-white px-8 py-20 rounded-3xl">
      <p class="uppercase tracking-widest text-indigo-200 mb-4">Welcome to Fake Store</p>
      <h1 class="text-5xl font-extrabold mb-5">Find your next favorite thing.</h1>
      <p class="text-lg text-indigo-100 mb-8">Discover products you'll love at prices you'll enjoy.</p>
      <NuxtLink to="/products" class="bg-white text-indigo-700 px-7 py-3 rounded-xl font-bold hover:bg-indigo-50">
        Shop Now →
      </NuxtLink>
    </section>

    <section class="px-8 py-14">
      <div class="flex justify-between items-center mb-8">
        <h2 class="text-3xl font-bold text-slate-800">Featured Products</h2>
        <NuxtLink to="/products" class="text-indigo-600 font-semibold">View all →</NuxtLink>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
        <NuxtLink v-for="product in products" :key="product.id"
          :to="`/products/${product.id}`"
          class="bg-white rounded-2xl p-6 shadow-sm hover:shadow-xl transition">
          <div class="bg-slate-100 rounded-xl h-40 flex items-center justify-center text-6xl mb-5">
            {{ product.emoji }}
          </div>
          <p class="text-sm text-slate-400">{{ product.category }}</p>
          <h3 class="font-bold text-lg mt-1">{{ product.title }}</h3>
          <p class="text-indigo-600 font-extrabold mt-3">{{ product.price }} DH</p>
        </NuxtLink>
      </div>
    </section>
  </div>
</template>
```