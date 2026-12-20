<script setup>
import { crops } from './../scripts/data.js'
</script>

<template>
  <div class="table-overlay">
    <table class="table table-striped">
      <thead>
        <tr>
          <th>Crop</th>
          <th>Name</th>
          <th>Growth</th>
          <th>Compost</th>
          <th>Manure</th>
          <th>Season</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="crop in crops" :key="crop.name">
          <td><img :src="crop.icon" :alt="crop.name" /></td>
          <td>{{ crop.name }}</td>
          <td>{{ crop.growth }}</td>
          <td>{{ crop.compost }}</td>
          <td>{{ crop.manure }}</td>
          <td>{{ crop.seasons.join(', ') }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
  .table-overlay {
    position: fixed;
    inset: 69px 0 0 0;
    overflow: scroll;
    padding: 1rem;
    backdrop-filter: blur(10px);
  }

  th,
  td {
    border-radius: 6px;
    padding: 8px;
    text-align: center;
    border: 1px solid grey;
    background: white;
  }
</style>
