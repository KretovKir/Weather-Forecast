<script setup>
import IconCloud from './weather/IconCloud.vue';
import IconRain from './weather/IconRain.vue';
import IconSun from './weather/IconSun.vue';
import IconFog from './weather/IconFog.vue';
import { computed } from 'vue';

const {weatherCode, icon, date, temp, isActive} = defineProps({
  weatherCode: Number,
  icon: String,
  date: Date,
  temp: Number,
  isActive: Boolean
})

const iconColor = computed(() => { return isActive ? '#000' : '#fff'})

console.log(iconColor)
</script>

<template>
  <div class="DayCard" :class="{active: isActive}" >
    <div class="DayCard__icon">
      <IconSun v-if = "weatherCode >= 1000 && weatherCode < 1003" size="54" :color="iconColor"/>
      <IconCloud v-if = "weatherCode >= 1003 && weatherCode < 1009" size="54" :color="iconColor"/>
      <IconRain v-if = "weatherCode >= 1009 && weatherCode < 1030" size="54" :color="iconColor"/>
      <IconFog v-if = "weatherCode >= 1030" size="54" :color="iconColor"/>
    </div>
    
    <span>{{ date.toLocaleDateString('ru-RU', {weekday: "short"}) }}</span>
    <span>{{ temp }}°C</span>
  </div>
</template>

<style scoped>
  .DayCard{
    background-color: #4e4e4e83;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    gap: 15px;
    border-radius: 24px;
    max-width: 104px;
    padding: 20px 24px;
    color: #fff;
    font-size: 18px;
    font-weight: 400;
    cursor: pointer
  }

  .DayCard:not(.active):hover{
    background-color: #69696983;
  }

  .active{
    background-color: #fff;
    color: #000
  }
  
  
</style>