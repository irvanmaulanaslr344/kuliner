<template>
  <section class="search-filter">
    <input type="text" class="search-box" placeholder="Cari makanan favorit..." />
    <div class="tags">
      <span class="tag active">Semua</span>
      <span class="tag inactive">Tradisional</span>
      <span class="tag inactive">Modern</span>
      <span class="tag inactive">Pedas</span>
      <span class="tag inactive">Manis</span>
    </div>
  </section>
</template>

<style scoped>
.search-filter {
  padding: 2rem 1rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  align-items: center;
}

.search-box {
  padding: 0.8rem 1.5rem;
  border: 1px solid #ccc;
  border-radius: 30px;
  width: 90%;
  max-width: 400px;
  font-size: 1rem;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  justify-content: center;
}

.tag {
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-weight: 500;
  cursor: pointer;
}
.active {
  background-color: #e63946;
  color: white;
}
.inactive {
  background-color: #e0e0e0;
  color: black;
}

@media (min-width: 768px) {
  .search-filter {
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
    max-width: 1000px;
    margin: 0 auto;
  }
}
</style>

