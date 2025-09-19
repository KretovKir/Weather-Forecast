<script setup>
import { computed, isProxy, onMounted, provide, ref, toHandlerKey } from 'vue';

import ForecastPanel from './components/ForecastPanel.vue';
import StatPanel from './components/StatPanel.vue';

const API_ENTRY = "https://api.weatherapi.com/v1"

let data = ref()
let error = ref()
let city = ref()
let cardIndex = ref(0)


console.log(data.value)



provide('data', data)
provide('error', error)
provide('city', city)
provide('cardIndex', cardIndex)
provide('API_ENTRY', API_ENTRY)







</script>

<template>
  <div class="forecast-app">
    <ForecastPanel v-if='data' :day-data="data.forecast.forecastday[cardIndex]"/>
    <StatPanel/>
  </div>
  
</template>

<style scoped>

  .forecast-app{
    font-family: "Montserrat", sans-serif;
    display: flex;
    align-items: center
  }
  
</style>
