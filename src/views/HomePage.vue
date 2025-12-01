<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>Tugas 3 - Coin Lore</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Tugas 3 - Coin Lore</ion-title>
        </ion-toolbar>
      </ion-header>

      <div id="container">
        <ion-button color="primary" @click="reloadData()">Reload Data</ion-button>
        <ion-list>
          <ion-item v-for="item in records" :key="item.symbol">
              <div class="data-col">
                <div class="header-text">Rank </div>
                <div class="data-text">{{item.rank}}</div>
              </div>
              <div class="data-col">
                <div class="header-text">{{item.name}}</div>
                <div class="data-text">{{item.symbol}}</div>
              </div>
              <div class="data-col-40">
                <div class="header-text">USD</div>
                <div class="data-text">{{item.price_usd}}</div>
              </div>
          </ion-item>
        </ion-list>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
  import { IonContent, IonHeader, IonPage, IonTitle, IonToolbar, IonButton, IonList } from '@ionic/vue';
  import {ref} from 'vue';
  import axios from 'axios';

  interface BitCoin{
    rank: number,
    symbol: string,
    name: string,
    price_usd: number,
  }

  const records  = ref<BitCoin[]>([]);
  records.value = []

  const getData = async() =>{
    axios.get("https://api.coinlore.net/api/tickers/")
      .then((resp) =>{
        const resultData: BitCoin[] = []
        for (const item of resp.data.data.slice(0,10)){
          resultData.push({
            rank: item.rank,
            symbol: item.symbol,
            name: item.name,
            price_usd: item.price_usd,
          })
        }

        records.value = resultData
      })
      .catch(() =>{
        alert("Gagal mengambil data")
      })
  };

  const reloadData = () =>{
    getData();
  };

  reloadData();
</script>

<style scoped>
.header-text{
  font-size: 10pt;
}

.data-text{
  font-size: 16pt;
}

.data-col{
  background-color: #fff2cc;
  flex: 0 0 30%;
}

.data-col-40{
  background-color: #fff2cc;
  flex: 1 0 40%;
}

#container {
  text-align: center;
  
  position: absolute;
  left: 10px;
  right: 10px;
  top: 50%;
  transform: translateY(-50%);
}

#container strong {
  font-size: 20px;
  line-height: 26px;
}

#container p {
  font-size: 16px;
  line-height: 22px;
  
  color: #8c8c8c;
  
  margin: 0;
}

#container a {
  text-decoration: none;
}
</style>
