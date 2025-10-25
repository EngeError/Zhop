<template>
 <div>
   
   <PriceRange @updatePrice="setPriceRange" />
   

    <div class="products">
      <ProductCard v-for="product in filteredProducts" :key="product.id"
      :product="product">
      
      </ProductCard>
    </div>

   
 </div>
</template>

<script setup lang="ts">
 import { ref, computed } from "vue";

 import ProductCard from "./components/TaskItem.vue";

 const products = [
    { id: 1, name: "Атжумания", price: 0, desc: "20 подходов"},
    { id: 2, name: "Прэсс", price: 0, desc: "20 подходов" },
    { id: 3, name: "Подтягивания", price: 0, desc: "20 подходов" },
    { id: 4, name: "Бегит", price: 0, desc: "10 км" },
 ];

 const priceFilter = ref({ min: 0, max: 25000 });
  function setPriceRange(priceRange: { min: number; max: number }) {
    priceFilter.value.min = priceRange.min;
    priceFilter.value.max = priceRange.max;
 }

 const filteredProducts = computed(() => {
    return products.filter(
      (product) => product.price >= priceFilter.value.min && product.price <=
      priceFilter.value.max
    );
 });

 const productsCount = computed(() => {
   return `${filteredProducts.value.length} из ${products.length}`
 });
</script>
<style>
 .products {
    display: flex;
    gap: 16px;
    flex-direction: column;
 }
</style>