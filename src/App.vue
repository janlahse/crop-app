<script setup>
import { ref } from 'vue'
import SeasonMenu from './components/SeasonMenu.vue'
import FarmingPlot from './components/FarmingPlot.vue'
import { allCombos } from './scripts/allCombos.js'
import { filterSeason, filterCrops } from './scripts/functions.js'
import CropMenu from '@/components/CropMenu.vue'
import CropTable from '@/components/CropTable.vue'

const seasons = ref(['Autumn'])
const currentCrops = ref([])
//if (localStorage.getItem("darkMode") == undefined) localStorage.setItem("darkMode", false); else  localStorage.setItem("darkMode", true);
const darkMode = ref(localStorage.getItem("darkMode"))
const showTable = ref(false)

function changeSeasons(clickedSeason) {
  if (seasons.value.includes(clickedSeason)) {
    const index = seasons.value.indexOf(clickedSeason)
    if (index > -1) {
      seasons.value.splice(index, 1)
    }
  } else {
    seasons.value.push(clickedSeason)
  }
}

function changeCrops(clickedCrop) {
  if (currentCrops.value.includes(clickedCrop)) {
    const index = currentCrops.value.indexOf(clickedCrop)
    if (index > -1) {
      currentCrops.value.splice(index, 1)
    }
  } else {
    currentCrops.value.push(clickedCrop)
  }
}

function toggleDarkmode() {
  darkMode.value = !darkMode.value
  if (localStorage.getItem("darkMode")) localStorage.removeItem("darkMode")
  else localStorage.setItem("darkMode", true)
}

function toggleShowTable() {
  showTable.value = !showTable.value
  document.documentElement.classList.toggle("no-scroll")
}

function scrollToTop() {
  window.scrollTo({
    top: 0,
    behavior: "smooth",
  });
}
</script>

<template>
  <div :class="darkMode ? 'body dark' : 'body'">
    <header>
      <h1 @click="scrollToTop">Crop App</h1>
      <nav class="header-nav">
        <button
          class="button"
          @click="toggleShowTable"
        >
          {{ showTable ? "Hide Table" : "Show Table" }}
        </button>
        <button
          class="button"
          @click="toggleDarkmode"
        >
          {{ darkMode ? "Light" : "Dark" }}
        </button>
      </nav>
    </header>
    <main>
      <SeasonMenu :currentSeasons="seasons" @clickSeason="(season) => changeSeasons(season)" />

      <CropMenu :currentCrops="currentCrops" @clickCrop="(crop) => changeCrops(crop)" />

      <div>
        <FarmingPlot
          v-for="(combo, index) in filterCrops(filterSeason(allCombos, seasons), currentCrops)"
          :key="index"
          :combo="combo"
        />
      </div>
    </main>
    <CropTable v-if="showTable"/>
  </div>
</template>

<style>
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
}

* {
  font-family: 'Trebuchet MS', Arial, sans-serif;
}

header {
  position: fixed;
  inset: 0 0 auto 0;
  z-index: 2;
  display: flex;
  gap: 20px;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
  border-bottom: 1px solid grey;
}

h1 {
  cursor: pointer;
}

.header-nav {
  display: flex;
  gap: 10px;
}

main {
  margin-top: 69px;
}

.body {
  min-height: 100vh;
  padding: 20px;
  color: #222;
  header {
    background-color: white;
  }

  &.dark {
    color: white;
    background-color: #222;

    header, td, th {
      background-color: #222;
    }
  }
}

header, main > * {
  margin-bottom: 20px;
}

.button {
  background-color: white;
  border: 2px solid #222;
  border-radius: 50px;
  padding: 5px 10px;
  font-size: 1em;
  font-family: inherit;
  font-weight: bold;
  transition: 0.2s;

  &:hover {
    cursor: pointer;
  }
}

.button {
  color: #222;

  &.active {
    color: white;
    background-color: #222;
  }
}

.body.dark .button {
  color: white;
  background-color: #222;

  &.active {
    color: #222;
    background-color: white;
  }
}

.no-scroll {
  overflow: hidden;
  height: 100%;
}
</style>
