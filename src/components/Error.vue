<script setup>
  const props = defineProps({
    error: String
  })
</script>

<template>
  <div v-if="props.error" class="error-msg">
    {{ props.error }}
  </div>

</template>

<style scoped>
  .error-msg{
    background-color: #444343a4;
    color: #fff;
    display: flex;
    justify-content: center;
    align-items: center;
    margin-top: -60px;
    padding: 24px;
    border-radius: 0 0 24px 24px;
    margin-bottom: 60px
  }
</style>