<template>
  <div class="container">
    <div class="search-wrapper">
      <input
        type="text"
        v-model="searchQuery"
        placeholder="Cari menu..."
        class="search-input"
      />
    </div>

    <div class="tags">
      <span
        v-for="tag in tags"
        :key="tag"
        class="tag"
        :class="{ active: selectedTag === tag }"
        @click="selectTag(tag)"
      >
        {{ tag }}
      </span>
    </div>

    <section class="menu-grid">
      <div class="card" v-for="(item, index) in filteredItems" :key="index">
        <img :src="item.image" :alt="item.name" class="menu-image" />
        <div class="card-body">
          <div class="card-title-price">
            <h3>{{ item.name }}</h3>
            <span class="price">Rp {{ item.price.toLocaleString('id-ID') }}</span>
          </div>
          <p>{{ item.description }}</p>
          <div class="buttons">
           <button @click="addToCart(item)" class="btn-order">Pesan Sekarang</button>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
import { EventBus } from '../event-bus';
export default {
  name: "FoodGrid",
  data() {
    return {
      searchQuery: "",
      selectedTag: "Semua",
      tags: ["Semua", "Tradisional", "Modern", "Pedas", "Manis"],
      menuItems: [
        {
          name: "Rendang Sapi",
          category: "Tradisional",
          price: 25000,
          description: "Daging sapi dengan bumbu rempah khas Padang",
          image: require('../assets/RendangSapi.png')
        },
        {
          name: "Sate Ayam Madura",
          category: "Tradisional",
          price: 20000,
          description: "Sate ayam dengan bumbu kacang khas Madura",
          image: require('../assets/SateAyamMadura.png')
        },
        {
          name: "Nasi Goreng Kambing",
          category: "Tradisional",
          price: 19000,
          description: "Nasi goreng dengan daging kambing dan rempah khas",
          image: require('../assets/NasiGorengKambing.png')
        },
        {
          name: "Nasi Goreng",
          category: "Tradisional",
          price: 15000,
          description: "Nasi goreng biasa",
          image: require('../assets/NasiGoreng.png')
        },
        {
          name: "Nasi Goreng Komplit",
          category: "Tradisional",
          price: 25000,
          description: "Nasi goreng dengan toping komplit",
          image: require('../assets/NasiGorengKomplit.png')
        },
        {
          name: "Bakso Sapi",
          category: "Tradisional",
          price: 13000,
          description: "Bakso dengan daging sapi pilihan",
          image: require('../assets/BaksoSapi.png')
        },
        {
          name: "Indomie Aceh",
          category: "Modern",
          price: 22000,
          description: "Mie aceh",
          image: require('../assets/MieAceh.png')
        },
        {
          name: "Indomie Goreng",
          category: "Modern",
          price: 22000,
          description: "Indomie + Telur",
          image: require('../assets/IndomieGoreng.png')
        },
        {
          name: "Martabak Telur",
          category: "Tradisional",
          price: 13000,
          description: "Martabak telur biasa",
          image: require('../assets/MartabakTelur.png')
        },
        {
          name: "Soto",
          category: "Tradisional",
          price: 14000,
          description: "Soto Biasa",
          image: require('../assets/Soto.png')
        },
        {
          name: "Rawon",
          category: "Tradisional",
          price: 24000,
          description: "Rawon sapi hitam pakai keluak",
          image: require('../assets/Rawonsapihitam.png')
        },
        {
          name: "Ayam Betutu",
          category: "Tradisional",
          price: 18000,
          description: "Ayam Betutu",
          image: require('../assets/AyamBetutu.png')
        },
        {
          name: "Ayam Rica-rica ",
          category: "Pedas",
          price: 17000,
          description: "Ayam pedas khas Manado",
          image: require('../assets/AyamRicaRica.png')
        },
        {
          name: "Sambal Matah",
          category: "Pedas",
          price: 10000,
          description: "Sambal mentah Bali",
          image: require('../assets/SambalMatah.png')
        },
        {
          name: "Kerak Telor Pedas",
          category: "Pedas",
          price: 10000,
          description: "Kerak telor pedas",
          image: require('../assets/KerakTelor.png')
        },
        {
          name: "Nasi Goreng Carbonara",
          category: "Modern",
          price: 10000,
          description: "Nasi Goreng Carbonara",
          image: require('../assets/NasiGorengKarbonara.png')
        },
        {
          name: "Indomie Rendang",
          category: "Modern",
          price: 14000,
          description: "Mie Instan Kari Rendang",
          image: require('../assets/IndomieRendang.png')
        },
        {
          name: "Croissant Durian",
          category: "Manis",
          price: 16000,
          description: "Croissant Durian",
          image: require('../assets/CroissantDurian.png')
        },
        {
          name: "Es Cendol",
          category: "Manis",
          price: 6000,
          description: "Santan gula merah jelly hijau",
          image: require('../assets/EsCendol.png')
        },
        {
          name: "Es Teh",
          category: "Manis",
          price: 6000,
          description: "Es Teh Segar",
          image: require('../assets/EsTeh.png')
        },
        {
          name: "Es Kelapa Muda",
          category: "Manis",
          price: 8000,
          description: "Kelapa muda",
          image: require('../assets/EsKelapa.png')
        },
        {
          name: "Es Campur ",
          category: "Manis",
          price: 7000,
          description: "Mix buah-buahan sirup",
          image: require('../assets/Escampur.png')
        }
      ]
    };
  },
  computed: {
    filteredItems() {
      return this.menuItems.filter(item => {
        const matchSearch = item.name.toLowerCase().includes(this.searchQuery.toLowerCase());
        const matchTag = this.selectedTag === 'Semua' || item.category === this.selectedTag;
        return matchSearch && matchTag;
      });
    }
  },
methods: {
  selectTag(tag) {
    this.selectedTag = tag;
  },
  addToCart(item) {
    EventBus.$emit('add-to-cart', {
      name: item.name,
      price: item.price,
      qty: 1,
      image: item.image
    });
  }
}

};



</script>

<style scoped>
.search-input {
  width: 100%;
  max-width: 400px;
  min-width: 300px;
  margin: 0 auto 2rem;
  padding: 0.75rem 1rem;
  border: 1px solid #ccc;
  border-radius: 20px;
  font-size: 1rem;
  display: block;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

.menu-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1rem; 
  padding: 2rem;
  max-width: 1200px;
  margin: auto;
}

.card {
  background-color: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 10px rgba(0,0,0,0.05);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  position: relative;
  max-width: 300px; 
}

.menu-image {
  width: 100%;
  height: 150px;
  object-fit: cover;
}

.card-body {
  padding: 1rem;
  display: flex;
  flex-direction: column;
  flex-grow: 1;
}

.card-title-price {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  align-items: flex-start;
  gap: 0.25rem;
}

.card-title-price h3 {
  font-size: 1rem;
  font-weight: 600;
}

.price {
  font-weight: bold;
  color: #e63946;
}

.card-body p {
  font-size: 0.9rem;
  margin: 0.5rem 0;
}

.buttons {
  margin-top: auto;
  display: flex;
  justify-content: flex-end;
}

.btn-order {
  background-color: #e63946;
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  text-decoration: none;
  font-size: 0.85rem;
}

.tags {
  display: flex;
  justify-content: center;
  gap: 0.5rem;
  flex-wrap: wrap;
  margin-bottom: 1rem;
}

.tag {
  padding: 0.5rem 1rem;
  border-radius: 20px;
  cursor: pointer;
  font-size: 0.9rem;
  background-color: #eee;
  transition: background-color 0.3s;
}

.tag.active {
  background-color: #e63946;
  color: white;
}

@media (max-width: 600px) {
  .menu-grid {
    grid-template-columns: 1fr;
    gap: 1rem;
    justify-content: center;
    text-align: center;
  }

  .search-input {
    min-width: 100%;
  }

  .card {
    width: 100%;
    max-width: 300px;
    margin: 0 auto; 
  }
}
</style>


