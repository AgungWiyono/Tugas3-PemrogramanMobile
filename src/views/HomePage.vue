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
        <ul>
          <li v-for="item in records" :key="item.symbol">
            {{item.symbol}} {{item.name}} {{item.rank}} {{item.price_usd}}
          </li>
        </ul>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { IonContent, IonHeader, IonPage, IonTitle, IonToolbar } from '@ionic/vue';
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
      console.log(resp)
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
  console.log("Reloading");
  getData();
};

reloadData();

</script>

<style scoped>
#container {
  text-align: center;
  
  position: absolute;
  left: 0;
  right: 0;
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
