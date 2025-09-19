<script setup>

</script>
<template> 
  <button class="btn">
    <slot name="icon"/>
    <slot></slot>
  </button>
</template>

<style scoped> 
  .btn{
    display: flex;
    justify-content: center;
    align-items: center;
    border: none;
    background: linear-gradient(90deg,rgba(144, 217, 224, 1) 90%, rgba(84, 96, 230, 1) 100%);
    color: #fff;
    font-family: sans-serif;
    padding: 24px;
    border-radius: 12px;
    width: 100%;
    height: 53px;
    gap: 10px;
    font-family: 'Montserrat', sans-serif;
    font-weight: 600;
  }


</style>