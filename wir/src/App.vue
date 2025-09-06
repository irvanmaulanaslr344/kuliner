<template>
  <div>
    <Navbar />
     <HeroSection />
         <!-- <SearchFilter /> -->
          <MenuSection />
            <FoodGrid />
  </div>
</template>

<script>
import Navbar from './components/navbar.vue'
import HeroSection from './components/HeroSection.vue'
// import SearchFilter from './components/SearchFilter.vue'
import MenuSection from './components/MenuSection.vue'
import FoodGrid from './components/FoodGrid.vue'
export default {
  components: {
    Navbar,
     HeroSection,
      // SearchFilter,
       MenuSection,
       FoodGrid
  }
}
</script>


<style>
body {
  margin: 0;
  padding: 0;
  font-family: 'Poppins', sans-serif;
  background-color: #f3f4f6;
  color: #111;
}
</style>