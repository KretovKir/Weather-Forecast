<script setup>
import Error from './Error.vue';
import IconCloud from './weather/IconCloud.vue'
import IconRain from './weather/IconRain.vue';
import DayCard from './DayCard.vue';
import CitySelect from './CitySelect.vue';
import Stat from './Stat.vue';
import { computed, inject, ref } from 'vue';


const {dayData} = defineProps(['dayData'])

const data = inject('data')
const error = inject('error')
const city = inject('city')
const cardIndex = inject('cardIndex')
const API_ENTRY = inject('API_ENTRY')






async function getCity(newCity){
  city.value = newCity
  const params = new URLSearchParams({
    q: city.value,
    key: '20250abe5b0d461bb5a95321250509',
    days: 3,
    lang: 'ru'
  })
  
  const request = await fetch(`${API_ENTRY}/forecast.json?${params.toString()}`)
  if(request.status != 200){
    error.value = await request.json()
    error.value = error.value.error.message
    data.value=null
    return
  }
  data.value = await request.json()
  error.value = null

  
  

}



let computedData = computed(()=>{
  if(!data.value){
    return []
  }
  else{
    return[
    {
      title: 'Влажность',
      stat: data.value.forecast.forecastday[cardIndex.value].day.avghumidity + ' %'
    },
    {
      title: 'Вероятность осадков',
      stat: data.value.forecast.forecastday[cardIndex.value].day.daily_chance_of_rain + ' %'
    },
    {
      title: 'Ветер',
      stat: data.value.forecast.forecastday[cardIndex.value].day.avgvis_km + ' км/ч'
    }
  ]
  }
  
})


console.log(cardIndex.value)

</script>

<template>
  <div class="main-section">

    <Error :error="error"/>

    <Stat v-for='item in computedData' v-bind="item"/>    
    <div class="days" v-if="data">
      <DayCard  v-for="(item, i) in data.forecast.forecastday" 
      :date="new Date(item.date)"
      :weatherCode="item.day.condition.code"
      :temp="item.day.avgtemp_c"
      :size="54"
      :is-active="cardIndex == i"
      @click="() => ( cardIndex = i)"
      />

    </div>


    <CitySelect @selectCity="getCity"/>
  </div>
</template>

<style scoped>
  .main-section{
    
    background-color: #222831;
    border-radius: 0 25px 25px 0;
    display: flex;
    flex-direction: column;
    padding: 60px 50px;
    height: 626px

  }

  .city-title{
    color: #fff;
    margin-bottom: 30px
  }

  .days{
    display: flex;
    gap: 10px;
    margin-bottom: 30px
  }
</style>