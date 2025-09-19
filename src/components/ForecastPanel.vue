<script setup>
import { computed, inject } from 'vue';
import IconLocation from './IconLocation.vue';
import IconSun from './weather/IconSun.vue';
import IconCloud from './weather/IconCloud.vue';
import IconRain from './weather/IconRain.vue';
import IconFog from './weather/IconFog.vue';

let city = inject('city')

const {dayData} = defineProps({
  dayData: Object
})



const weatherCode = computed(()=>{
  return dayData.day.condition.code
})
</script>

<template>
  <div class="wrapper">
    <div class="weather-date">
      
       <h2> {{ new Date(dayData.date).toLocaleDateString('ru-RU', {weekday: "long"}) }} </h2>
       <span class="date">{{ new Date(dayData.date).toLocaleDateString('ru-RU', {day: "numeric", month:'long', year: 'numeric'}) }}</span>
       <div class="location">
        <IconLocation :size="27"/>
        <span class="location__city">{{ city }} </span>
       </div>
    </div>
    <div class="weather-forecast">
      <IconSun v-if = "weatherCode >= 1000 && weatherCode < 1003" size="95"/>
      <IconCloud v-if = "weatherCode >= 1003 && weatherCode < 1009" size="95"/>
      <IconRain v-if = "weatherCode >= 1009 && weatherCode < 1030" size="95"/>
      <IconFog v-if = "weatherCode >= 1030"  :color="iconColor" size="95"/>
      <span class="forecast__temperature">
        {{ dayData.day.avgtemp_c }}
      </span>
      <span> {{ dayData.day.condition.text }}</span>
      
    </div>
  </div>

</template>

<style scoped>
  .wrapper{
    width: 500px;
    height: 666px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    background-image: url('');
    background: linear-gradient(152.19deg, rgba(136, 235, 239, 0.7) -0.04%, rgba(83, 91, 230, 0.8) 100%), url('../assets/icons/sun.png');
    border-radius: 24px;
    padding: 60px 24px;
    font-family: sans-serif;
    color: white

  }

  .weather-date{
    display: flex;
    flex-direction: column;
    gap: 12px
  }

  h2{
    font-weight: 700;
    font-size: 37px;
    line-height: 100%;
    letter-spacing: 0%;
    text-transform: capitalize;
  }

  .location{
    display: flex;
    align-items: center;
    gap: 10px
  }

  .location__city{
    font-weight: 600;
    font-size: 20px;
    line-height: 100%;
    letter-spacing: 0%;
  }

  .date{
    font-weight: 500;
    font-size: 22px;
    line-height: 100%;
    letter-spacing: 0%;
  }

  .weather-forecast{
    display: flex;
    flex-direction: column;
    gap: 12px
  }

  .forecast__temperature{
    font-weight: 700;
    font-style: Bold;
    font-size: 50px;
    line-height: 100%;
    letter-spacing: 0%;
  }
</style>