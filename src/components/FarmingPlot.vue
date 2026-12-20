<script setup>
defineProps(['combo'])
</script>

<template>
  <div class="plot">
    <img v-for="(crop, index) in combo" :key="index" :src="crop.icon" :alt="crop.name"/>
  </div>
</template>

<style scoped>
.plot {
  display: flex;
}

img {
  padding: 5px;
  flex: 1 1 0;
  min-width: 0;
  max-width: 50px;
}
</style>
