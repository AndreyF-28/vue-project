<script setup>
import Card from "./Card.vue";

defineProps({
    items: Array
})

</script>

<template>
  <div class="card-list_grid">
    <Card
      v-for="item in items"
      :key="item.id"
      :imageUrl="item.imageUrl"
      :title="item.title"
      :price="item.price"
      :isAdded="false"
      :isFavorite="false"
    />
  </div>
</template>

<style scoped>
.card-list_grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 30px;
  padding: 40px 50px;
}
</style>
