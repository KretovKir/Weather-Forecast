<script setup>
  const props = defineProps(['title', 'stat'])
</script>

<template >
  <div class="stat-row">
    <h2>{{ props.title }}</h2>
    <span>{{ props.stat }}</span>
  </div>

</template>

<style scoped> 
  .stat-row{
    color: #fff;
    width: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .stat-title{
    font-size: 28px;
    font-weight: 600
  }

  .stat-value{
    font-size: 28px;
    font-weight: 400;
  }
</style>