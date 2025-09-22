<script setup>

</script>

<template>
  <div class="header_menu">
    <div class="header_menu-item">
      <img src="/cart.svg" alt="cart"/>
      <span>123</span>
    </div>
    <div class="header_menu-item">
      <img src="/heart.svg" alt="heart">
      <span>Закладки</span>
    </div>
  </div>
</template>

<style scoped>
.header_menu {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
  border-bottom: 1px solid #ccc;
  padding: 30px;
}

.header_menu-item {
  display: flex;
  align-items: center;
  cursor: pointer;
  gap: 5px
}
</style>
