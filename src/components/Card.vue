<script setup>
defineProps({
    imageUrl: String,
    title: String,
    price: Number,
    isAdded: Boolean,
    isFavorite: Boolean,
    onClickFavorite: Function,
    onClickCart: Function,
})

</script>

<template>
  <div class="sneaker-card">
    <img :src="!isFavorite ? '/like-1.svg' : '/like-2.svg'" alt="Like" class="sneaker-card__like" @click="onClickFavorite"/>
    <img :src="imageUrl" alt="Sneaker" class="sneaker-card__image" />
    <p class="sneaker-card__title">{{ title }}</p>
    <div class="sneaker-card__bottom">
      <div class="sneaker-card__price">
        <span>Цена:</span>
        <b>{{ price }} руб.</b>
      </div>
      <img :src="!isAdded ? '/plus.svg' : '/checked.svg'" alt="Add to cart" class="sneaker-card__add" />
    </div>
  </div>
</template>

<style scoped>
.sneaker-card {
  position: relative;
  border: 1px solid #f3f3f3;
  border-radius: 40px;
  padding: 30px;
  width: 210px;
  cursor: pointer;
  transition: box-shadow 0.2s ease-in-out, transform 0.2s ease-in-out;
  display: flex;
  flex-direction: column;
}

.sneaker-card:hover {
  box-shadow: 0 20px 30px rgba(0, 0, 0, 0.06);
  transform: translateY(-5px);
}

.sneaker-card__like {
  position: absolute;
  top: 30px;
  left: 30px;
  cursor: pointer;
}

.sneaker-card__image {
  width: 100%;
}

.sneaker-card__title {
  font-size: 14px;
  margin-top: 15px;
  margin-bottom: 15px;
}

.sneaker-card__bottom {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: auto;
}

.sneaker-card__price {
  display: flex;
  flex-direction: column;
}

.sneaker-card__price span {
  color: #bdbdbd;
  font-size: 12px;
  text-transform: uppercase;
}

.sneaker-card__price b {
  font-size: 14px;
}

.sneaker-card__add {
  cursor: pointer;
}
</style>