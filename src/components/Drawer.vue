<script setup>
import CartItem from './CartItem.vue';
</script>

<template>
  <div class="drawer"></div>
  <div class="drawer-cart">
    <div class="drawer-cart_header">
      <svg
        width="16"
        height="14"
        viewBox="0 0 16 14"
        fill="none"
        xmlns="http://www.w3.org/2000/svg"
      >
        <path
          d="M1 7H14.7143"
          stroke="black"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
        />
        <path
          d="M8.71436 1L14.7144 7L8.71436 13"
          stroke="black"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
        />
      </svg>
      <h2>Корзина</h2>
    </div>

    <div class="cart-items-list">
      <CartItem/>
      <CartItem/>
      <CartItem/>
      <CartItem/>
    </div>

    <div class="cart-summary">
      <div class="cart-summary__item">
        <span>Итого:</span>
        <div class="cart-summary__spacer"></div>
        <b>21 498 руб.</b>
      </div>
      <div class="cart-summary__item">
        <span>Налог 5%:</span>
        <div class="cart-summary__spacer"></div>
        <b>1074 руб.</b>
      </div>
      <button class="order-button">
        Оформить заказ
        <img src="/arrow-next.svg" alt="Order">
      </button>
    </div>
  </div>
</template>



<style>
.drawer {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100vh;
  background-color: rgb(0, 0, 0, 0.6);
  z-index: 10;
}

.drawer-cart {
  position: fixed;
  top: 0;
  right: 0;
  width: 400px;
  height: 94vh;
  background-color: white;
  z-index: 11;
  padding: 30px;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.2);
  display: flex;
  flex-direction: column;
}

.cart-items-list {
  flex: 1;
  overflow-y: auto;
  margin-top: 30px;
}

.drawer-cart_header{
    display: flex;
    align-items: center;
    justify-content: flex-start;
    gap: 8px
}

.drawer-cart_header h2 {
    color: black
}

.drawer-cart_header svg {
    transform: rotate(180deg);
    cursor: pointer;
}

.cart-summary {
  display: flex;
  flex-direction: column;
  gap: 20px;
  margin-top: 20px;
}

.cart-summary__item {
  display: flex;
  align-items: flex-end;
  gap: 8px;
}

.cart-summary__spacer {
  flex: 1;
  border-bottom: 1px dashed #dfdfdf;
  position: relative;
  bottom: 4px;
}

.order-button {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
  width: 100%;
  padding: 18px;
  background-color: #9DD558;
  border: none;
  border-radius: 18px;
  color: white;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s ease-in-out;
}

.order-button:hover {
  background-color: #84c046;
}

.order-button:active {
  background-color: #76ac3e;
}

.order-button img {
  position: relative;
  top: -1px;
}

</style>