<template>
  <div class="cart-item">
    <img src="/sneakers/sneakers-1.jpg" alt="Sneaker" class="cart-item__image" />
    <div class="cart-item__details">
      <p class="cart-item__title">Мужские Кроссовки Nike Blazer Mid Suede</p>
      <b class="cart-item__price">12 999 руб.</b>
    </div>
    <img src="/close.svg" alt="Remove" class="cart-item__remove" />
  </div>
</template>

<script setup>
// В будущем здесь можно будет определить props для данных товара
</script>

<style scoped>
.cart-item {
  display: flex;
  align-items: center;
  gap: 20px;
  border: 1px solid #f3f3f3;
  border-radius: 20px;
  padding: 20px;
  margin-bottom: 20px;
}

.cart-item__image {
  width: 70px;
  height: 70px;
}

.cart-item__details {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.cart-item__title {
  font-size: 14px;
  line-height: 16px;
  margin: 0;
}

.cart-item__price {
  font-size: 14px;
  font-weight: bold;
}

.cart-item__remove {
  opacity: 0.4;
  cursor: pointer;
  transition: opacity 0.15s ease-in-out;
}

.cart-item__remove:hover {
  opacity: 1;
}
</style>