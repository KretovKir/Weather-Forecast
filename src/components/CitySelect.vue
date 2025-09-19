<script setup>
import { onMounted, ref } from 'vue';
import Button from './Button.vue'
import IconLocation from './IconLocation.vue';
import Input from './Input.vue'


const emit = defineEmits(['selectCity'])

let city = ref('Москва')

onMounted(()=>{
  emit('selectCity', city.value)
})

function select(){
  isEdit.value = false
  emit('selectCity', city.value)
}

let isEdit = ref(false)

function editing(){
  isEdit.value = true
}

function updateCity(newCity){
  city.value = newCity
  console.log(city)
}
</script>

<template>
  <div v-if="!isEdit">
    <Button class="btn" @click="editing">
      <IconLocation />
      <slot>Выбрать город</slot>
    </Button>
  </div>
  <div class="input-block" v-else="isEdit">
    <Input v-model="city"/>
    <Button @click="select">Сохранить</Button>
  </div>

  
  

</template>

<style scoped>
  .input-block{
    display: flex;
    align-items: center;
    gap: 12px;
    margin-top: 30px;
  }
  input{
    max-height: 25px
  }
</style>