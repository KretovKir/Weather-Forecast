<script setup>
import { ref } from 'vue';

const emits = defineEmits(['choiceCity'])
const props = defineProps(['city'])

const model = defineModel()

</script>
<template>
  <div>
    <input class="input"  v-model="model" placeholder="Введите город"/>
  </div>
  
</template>
<style scoped>
  .input{
    width: 260px;
    min-height: 53px;
    background-color: var(--background-color);
    border-radius: 10px;
    padding: 10px 15px;
    font-family: 'Montserrat';
    font-weight: 400;
    font-size: 18px;
    line-height: 100%;
    letter-spacing: 0%;
    border: none;
    color: var(--placeholder-light)
  }
</style>