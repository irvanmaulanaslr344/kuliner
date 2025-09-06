<template>
  <header>
    <!-- Alert: Tambah ke keranjang -->
    <div v-if="showAddAlert" class="custom-alert secondary" @click="showAddAlert = false">
      <a href="#" class="alert-link">Produk berhasil dimasukkan ke keranjang!</a>
      <span class="close-btn" @click="showAddAlert = false">&times;</span>
    </div>

    <!-- Alert: Pembelian berhasil -->
    <div v-if="showSuccessAlert" class="custom-alert success" @click="showSuccessAlert = false">
      <div class="alert-heading">Pembelian Sukses</div>
      <span class="close-btn" @click="showSuccessAlert = false">&times;</span>
    </div>

    <!-- Logo -->
    <div class="logo">Rasa Nusantara</div>

    <!-- Navbar -->
    <nav class="navbar">
      <div class="navbar-middle">
        <div class="hamburger" @click="toggleMenu">☰</div>
        <div class="nav-links" :class="{ open: isMenuOpen }">
          <a href="#">Home</a>
          <a href="#menu">Menu Makanan</a>
        </div>
      </div>

      <!-- Cart -->
      <div class="cart-container" @click.stop="toggleCart">
        <b-icon icon="bag-fill" style="color: #7952b3;"></b-icon>
        <span class="cart-label">Keranjang</span>
        <span v-if="cartItems.length" class="cart-badge">{{ cartItems.length }}</span>

        <div v-if="showCart" class="cart-dropdown">
          <template v-if="cartItems.length">
            <ul class="cart-items">
              <li v-for="(item, index) in cartItems" :key="index" class="cart-item">
                <div class="item-info">
                  <img :src="item.image" alt="product image" class="item-image" />
                  <div>
                    <p class="item-name">{{ item.name }}</p>
                    <p class="item-price">Rp {{ item.price.toLocaleString('id-ID') }}</p>
                  </div>
                </div>
                <div class="qty-controls">
                  <button @click.stop="decreaseQty(index)">-</button>
                  <span>x{{ item.qty }}</span>
                  <button @click.stop="increaseQty(index)">+</button>
                </div>
              </li>
            </ul>

            <div class="cart-total">
              <span>Total</span>
              <span>Rp {{ totalCart.toLocaleString('id-ID') }}</span>
            </div>

            <button class="btn-green" @click="buyItems">Beli Sekarang</button>
          </template>

          <template v-else>
            <p class="empty-cart">Keranjang kosong.</p>
          </template>
        </div>
      </div>
    </nav>
  </header>
</template>






<script>
import { EventBus } from '../event-bus';

export default {
  name: "Navbar",
  data() {
    return {
      showCart: false,
      isMenuOpen: false,
      checkout: false,
      cartItems: [],
      showAddAlert: false,
      showSuccessAlert: false
    };
  },
  computed: {
    totalCart() {
      return this.cartItems.reduce(
        (total, item) => total + item.price * (item.qty || 1),
        0
      );
    }
  },
  mounted() {
    EventBus.$on('add-to-cart', this.addToCart);
    document.addEventListener('click', this.handleClickOutside);
  },
  beforeDestroy() {
    EventBus.$off('add-to-cart', this.addToCart);
    document.removeEventListener('click', this.handleClickOutside);
  },
  methods: {
    handleClickOutside(event) {
      const cart = this.$el.querySelector('.cart-dropdown');
      if (cart && !cart.contains(event.target)) {
        this.showCart = false;
      }
    },
    toggleCart() {
      this.showCart = !this.showCart;
    },
    toggleMenu() {
      this.isMenuOpen = !this.isMenuOpen;
    },
    addToCart(item) {
      const existingItem = this.cartItems.find(p => p.name === item.name);
      if (existingItem) {
        existingItem.qty += 1;
      } else {
        this.cartItems.push({ ...item, qty: 1 });
      }
      this.showCart = true;
      this.showAddAlert = true;
      setTimeout(() => {
        this.showAddAlert = false;
      }, 3000);
    },
    increaseQty(index) {
      this.cartItems[index].qty++;
    },
    decreaseQty(index) {
      if (this.cartItems[index].qty > 1) {
        this.cartItems[index].qty--;
      } else {
        this.cartItems.splice(index, 1);
      }
    },
    buyItems() {
      if (!this.cartItems.length) return;

      this.showSuccessAlert = true;
      this.showCart = false;
      setTimeout(() => {
        this.showSuccessAlert = false;
      }, 3000);

      setTimeout(() => {
      this.cartItems = [];
      this.showCart = false;
      }, 300);
    },
    goToCheckout() {
      this.checkout = true;
      this.showCart = false;
    }
  }
};
</script>





<style scoped>
/* ========================
  LOGO & NAVIGATION
======================== */
.logo {
  font-weight: 700;
  font-size: 1.2rem;
  text-align: left;
  justify-content: left;
}

.logo::before {
  content: "🍽 ";
  margin-right: 0.3rem;
}

.navbar {
  display: flex;
  padding: 1rem;
  background-color: #f8f8f8;
  position: relative;
  flex-wrap: nowrap;
}

.navbar-middle {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.nav-links {
  display: flex;
  gap: 1rem;
  align-items: center;
}

.nav-links a {
  text-decoration: none;
  color: #333;
  font-weight: 500;
}

.hamburger {
  display: none;
  font-size: 1.5rem;
  cursor: pointer;
  justify-content: left;
  text-align: left;
}


/* ========================
  CART
======================== */
.cart-container {
  position: absolute;
  top: 1rem;
  right: 1rem;
  cursor: pointer;
  display: flex;
  align-items: center;
}

.cart-label {
  margin-left: 0.3rem;
  font-weight: 500;
}

.cart-badge {
  background: #e63946;
  color: white;
  border-radius: 50%;
  font-size: 0.7rem;
  padding: 0.2rem 0.5rem;
  position: absolute;
  top: -5px;
  right: -10px;
}

.cart-dropdown {
  position: absolute;
  top: 2.5rem;
  right: 0;
  background: white;
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
  border-radius: 8px;
  padding: 1rem;
  min-width: 200px;
  z-index: 9999;
  max-height: 400px;
  overflow-y: auto;
  transition: all 0.3s ease;
}

.cart-items {
  max-height: 250px;
  overflow-y: auto;
  margin: 1rem 0;
  padding: 0;
  list-style: none;
}

.cart-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 0;
  border-bottom: 1px solid #eee;
}

.item-info {
  display: flex;
  gap: 10px;
  align-items: center;
}

.item-image {
  width: 40px;
  height: 40px;
  object-fit: cover;
  border-radius: 8px;
}

.item-price {
  font-size: 12px;
  color: gray;
}

.qty-controls button {
  padding: 4px 8px;
  background: #eee;
  border: none;
  border-radius: 4px;
}

.cart-total {
  display: flex;
  justify-content: space-between;
  font-weight: bold;
  margin-top: 1rem;
  border-top: 1px solid #ddd;
  padding-top: 0.5rem;
}

.btn-green {
  display: block;
  width: 100%;
  background-color: #16a34a;
  color: white;
  padding: 10px;
  font-size: 16px;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  margin-top: 1rem;
  transition: background-color 0.3s ease;
}

.btn-green:hover {
  background-color: #15803d;
}


/* ========================
  ALERTS
======================== */
.custom-alert {
  position: fixed;
  top: 20px;
  right: 20px;
  min-width: 250px;
  padding: 1rem;
  border-radius: 6px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  z-index: 9999;
  color: #333;
  font-size: 0.9rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.5rem;
  animation: slideIn 0.3s ease;
}

.custom-alert a.alert-link {
  color: inherit;
  text-decoration: none;
}

.custom-alert .alert-heading {
  font-weight: bold;
  font-size: 1rem;
  margin-right: auto;
  justify-content: center;
}

.custom-alert .close-btn {
  cursor: pointer;
  margin-left: 10px;
  font-size: 1.2rem;
  font-weight: bold;
  color: #888;
}

.custom-alert .close-btn:hover {
  color: #000;
}

.custom-alert.secondary {
  background-color: #f2f2f2;
  border-left: 5px solid #6c757d;
}

.custom-alert.success {
  background-color: #d4edda;
  border-left: 5px solid #28a745;
}

.custom-alert.danger {
  background-color: #f8d7da;
  border-left: 5px solid #dc3545;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateX(30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}


/* ========================
  FORM & INPUT
======================== */
.input {
  width: 100%;
  padding: 0.5rem;
  border-radius: 0.5rem;
  border: 1px solid #ccc;
  margin-bottom: 0.5rem;
}


/* ========================
  ANIMASI TRANSISI
======================== */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter,
.fade-leave-to {
  opacity: 0;
}

.empty-cart {
  text-align: center;
  padding: 2rem 1rem;
  color: #888;
  font-style: italic;
}



/* ========================
  RESPONSIVE
======================== */
@media (max-width: 768px) {
  .nav-links {
    display: none;
    flex-direction: column;
    align-items: flex-start;
    background: white;
    width: 100%;
    position: absolute;
    top: 100%;
    left: 0;
    padding: 1rem;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    z-index: 999;
  }

  .nav-links.open {
    display: flex;
  }

  .hamburger {
    display: block;
  }

  nav {
    flex-direction: column;
    align-items: flex-start;
    padding: 1rem;
  }

  .nav-links a,
  .cart-container {
    padding: 0.5rem 0;
  }
}

@media (min-width: 769px) {
  .nav-links {
    display: flex;
    gap: 1rem;
    align-items: center;
  }
}
</style>
