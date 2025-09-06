<template>
  <section class="hero" :style="{ backgroundImage: `url(${currentImage})` }">
    <div class="overlay">
      <h1>Surga Kuliner di Ujung Lidah</h1>
      <p>Temukan cita rasa asli Indonesia dalam setiap gigitan.</p>
      <p>Jelajahi ribuan menu, dari Sabang sampai Merauke!</p>
      <div class="buttons">
        <a href="#menu" class="btn-menu">Jelajahi Menu</a>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  data() {
    return {
      images: [
        require('@/assets/mieGoreng.jpeg'),
        require('@/assets/nasiGoreng.jpg'),
        require('@/assets/sateAyam.jpg'),
        require('@/assets/bakso.png'),
      ],
      currentImageIndex: 0,
      currentImage: ''
    };
  },
  mounted() {
    this.currentImage = this.images[this.currentImageIndex];
    setInterval(() => {
      this.currentImageIndex = (this.currentImageIndex + 1) % this.images.length;
      this.currentImage = this.images[this.currentImageIndex];
    }, 4000);
  }
};
</script>

<style scoped>
.hero {
  color: white;
  text-align: center;
  padding: 5rem 1rem;
  background-size: cover;
  background-position: center;
  position: relative;
  transition: background-image 1s ease-in-out;
}
.overlay {
  background-color: none;
   padding: 3rem 1rem;
}

.hero h1 {
  font-size: 2rem;
  margin-bottom: 1rem;
}
.hero p {
  font-size: 1rem;
  margin-bottom: 0.5rem;
}
.buttons {
  margin-top: 2rem;
  display: flex;
  justify-content: center;
  gap: 1rem;
  flex-wrap: wrap;
}
.buttons a {
  padding: 0.7rem 1.5rem;
  border-radius: 50px;
  text-decoration: none;
  font-weight: bold;
  color: white;
}
.btn-menu {
  background-color: #e63946;
}
@media (min-width: 600px) {
  .hero h1 {
    font-size: 2.5rem;
  }
}
</style>
