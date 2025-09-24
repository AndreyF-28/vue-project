<script setup>
import { onMounted, reactive, ref, watch, provide } from 'vue';
import axios from 'axios';

import Header from './components/Header.vue' 
import CardList from './components/CardList.vue';
import Drawer from './components/Drawer.vue';


const items = ref([])

const filters = reactive({
  sortBy: 'title',
  searchQuery: ''
})

const onChangeSelect = event => {
  filters.sortBy = event.target.value
  console.log(filters.sortBy);
  
}

const onChangeSelectSearch = event => {
  filters.searchQuery = event.target.value
}

const fetchFavorites = async () => {
  try {
    const {data} = await axios.get('https://1387f224220d2891.mokky.dev/favorites')
    
    items.value = items.value.map(item => {
      const favorites = data.find(favorite => favorite.parentId === item.id)

      if (!favorites) {
        return item
      }

      return {
        ...item,
        isFavorite: true,
        favoriteId: favorites.id
      }
    })
    
  } catch (error) {
    console.error('Error fetching favorites:', error);
  }
}

const fetchItems = async () => {
  const params = {
    sortBy: filters.sortBy
  }

  if (filters.searchQuery) {
    params.title = `*${filters.searchQuery}*`
  }

  try {
    const {data} = await axios.get(`https://1387f224220d2891.mokky.dev/items`, {
      params
    })
    
    items.value = data.map(obj => ({
      ...obj,
      isFavorite: false,
      isAdded: false
    }))
    
  } catch (error) {
    console.error('Error sorting data:', error);
  }
}

const addToFavorite = (item) => {

  item.isFavorite = !item.isFavorite

  console.log(item);
  
}

onMounted(async () => {
  await fetchItems()
  await fetchFavorites()
})

watch(filters, fetchItems)

provide('addToFavorite', addToFavorite)

</script>

<template>
  <!-- <Drawer/> -->
  <div class="container"> 
    <Header />

    <div class="search-section">
      <h1>Все кроссовки</h1>
      <div class="controls-wrapper">
        <select @change="onChangeSelect" class="sort-select">
          <option value="name">По названию</option>
          <option value="price">По цене (дешевые)</option>
          <option value="-price">По цене (дорогие)</option>
        </select>
        <div class="search-input-wrapper">
          <img src="/search.svg" alt="Search Icon">
          <input @input="onChangeSelectSearch" placeholder="Поиск..." />
        </div>
      </div>
    </div>

    <CardList :items="items"/>
  </div>

</template>

<style scoped>
.search-section {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 40px 0;
  padding: 0 50px;
}

.search-section h1 {
  font-size: 32px;
  font-weight: bold;
  margin: 0;
}

.controls-wrapper {
  display: flex;
  align-items: center;
  gap: 15px;
}

.sort-select {
  border: 1px solid #f3f3f3;
  border-radius: 10px;
  padding: 11px 15px;
  outline: none;
  cursor: pointer;
  font-size: 14px;
}

.search-input-wrapper {
  position: relative;
}

.search-input-wrapper input {
  border: 1px solid #f3f3f3;
  border-radius: 10px;
  padding: 12px 15px 12px 40px; /* Отступ слева для иконки */
  width: 250px;
  outline: none;
  transition: border-color 0.2s ease-in-out;
}

.search-input-wrapper input:focus {
  border-color: #d1d1d1;
}

.search-input-wrapper img {
  position: absolute;
  left: 14px;
  top: 50%;
  transform: translateY(-50%);
  opacity: 0.4;
}
</style>