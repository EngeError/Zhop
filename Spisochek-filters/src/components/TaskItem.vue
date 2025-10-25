<template>
 <div class="product-card">
     <header>
        <div><b>{{ props.product.name }}</b></div>
     </header>

     <main>
        
        <div>Описание: {{ props.product.desc }}</div>
        <slot></slot>
     </main>

    
 </div>
</template>

<script setup lang="ts">
 const props = defineProps<{
    product: { name: string; desc: string };
 }>();
 
</script>
<style>
  .product-card {
    display: flex;
    gap: 4px;
    flex-direction: column;
    border: 1px solid #ccc;
    padding: 12px;
    border-radius: 8px;
  }
</style>