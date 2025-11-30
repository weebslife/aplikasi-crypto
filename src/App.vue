<template>
  <div class="app">

    <h2>Crypto Prices</h2>

    <button @click="fetchData" class="refresh-btn">Refresh</button>

    <div v-if="loading" class="info">Loading data...</div>
    <div v-if="error" class="error">{{ error }}</div>

    <div class="crypto-list" v-if="cryptos.length > 0">
      <div 
        class="card" 
        v-for="(c, i) in cryptos.slice(0, 10)" 
        :key="i"
      >
        <div class="row">
          <strong>Rank</strong>
          <span>{{ c.rank }}</span>
        </div>

        <div class="row">
          <strong>{{ c.name }}</strong>
          <span>{{ c.symbol }}</span>
        </div>

        <div class="row">
          <strong>USD</strong>
          <span>{{ c.price_usd }}</span>
        </div>
      </div>
    </div>

  </div>
</template>

<script setup>
import { ref } from "vue";
import axios from "axios";

const cryptos = ref([]);
const loading = ref(false);
const error = ref("");

const fetchData = async () => {
  loading.value = true;
  error.value = "";

  try {
    const url = "https://api.coinlore.net/api/tickers/";
    const res = await axios.get(url);

    cryptos.value = res.data.data;

  } catch (e) {
    error.value = "Gagal mengambil data!";
  } finally {
    loading.value = false;
  }
};
</script>

<style>
.app {
  max-width: 400px;
  margin: auto;
  padding: 20px;
  font-family: Arial;
}

.refresh-btn {
  background: #4285f4;
  color: black;
  padding: 10px 15px;
  border: none;
  border-radius: 6px;
  margin-bottom: 15px;
}

.crypto-list .card {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 12px;
  margin-bottom: 10px;
  background: #fef6d8;
  color: black;
}

.row {
  display: flex;
  justify-content: space-between;
  margin: 5px 0;
}

.info {
  color: #555;
}

.error {
  color: red;
}
</style>
