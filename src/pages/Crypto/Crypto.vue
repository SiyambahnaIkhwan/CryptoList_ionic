<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="light">
        <ion-title>Crypto Prices</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">

      <!-- Refresh Button -->
      <div class="refresh-wrapper">
        <ion-button color="primary" @click="fetchData">
          Refresh
        </ion-button>
      </div>

      <!-- Table List -->
      <div class="crypto-container">
        <div
          class="crypto-row"
          v-for="coin in coins"
          :key="coin.id"
        >
          <div class="cell rank">
            <span class="label">Rank</span>
            <span class="value">{{ coin.rank }}</span>
          </div>

          <div class="cell name">
            <span class="label">{{ coin.name }}</span>
            <span class="symbol">{{ coin.symbol }}</span>
          </div>

          <div class="cell currency">
            <span class="label">USD</span>
          </div>

          <div class="cell price">
            <span class="price-value">{{ coin.price_usd }}</span>
          </div>
        </div>
      </div>

    </ion-content>
  </ion-page>
</template>

<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";

const coins = ref([]);

async function fetchData() {
  try {
    const res = await axios.get("https://api.coinlore.net/api/tickers/");
    coins.value = res.data.data;
  } catch (e) {
    console.error("API Error:", e);
  }
}

onMounted(() => {
  fetchData();
});
</script>

<style scoped>
/* =============================
   Wrapper Layout
   ============================= */
.refresh-wrapper {
  display: flex;
  justify-content: center;
  margin-bottom: 16px;
}

/* =============================
   Crypto List Container
   ============================= */
.crypto-container {
  width: 100%;
  border-radius: 10px;
  overflow: hidden;
}

/* =============================
   Row Styling (like mini-table)
   ============================= */
.crypto-row {
  display: grid;
  grid-template-columns: 60px 1fr 50px 90px;
  background: #fff7d6; /* Warna kuning seperti contoh */
  border-bottom: 1px solid #d1c08f;
  padding: 10px;
  align-items: center;
}

/* =============================
   Cell Text Styling
   ============================= */
.cell {
  display: flex;
  flex-direction: column;
}

.label {
  font-size: 12px;
  color: #5c5b5b;
}

.value,
.symbol {
  font-weight: bold;
  font-size: 20px;
}

.price-value {
  font-size: 20px;
  font-weight: bold;
  text-align: right;
}

/* Rank Column */
.rank .value {
  font-size: 22px;
}

/* Name Column */
.name .symbol {
  font-size: 22px;
}

.crypto-row:last-child {
  border-bottom: none;
}
</style>
