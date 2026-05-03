<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import { gsap } from 'gsap'

const navRef = ref(null)
const scrolled = ref(false)

function scrollToPricing() {
  document.getElementById('section-pricing')?.scrollIntoView({ behavior: 'smooth' })
}

function onScroll() {
  scrolled.value = window.scrollY > 20
}

onMounted(() => {
  window.addEventListener('scroll', onScroll, { passive: true })
  gsap.from(navRef.value, {
    opacity: 0,
    y: -20,
    duration: 0.8,
    ease: 'power2.out',
    delay: 2.3,
  })
})

onUnmounted(() => {
  window.removeEventListener('scroll', onScroll)
})
</script>

<template>
  <nav ref="navRef" :class="['navbar', { scrolled }]">
    <div class="nav-left">
      <svg width="18" height="18" viewBox="0 0 18 18" fill="white" xmlns="http://www.w3.org/2000/svg">
        <path d="M12.63 9.12c.02-1.97 1.62-2.93 1.69-2.97-0.92-1.35-2.35-1.53-2.86-1.55-1.22-.12-2.38.72-3 .72-.62 0-1.57-.7-2.58-.68-1.33.02-2.56.78-3.24 1.97-1.38 2.39-.35 5.93 1 7.87.66.96 1.45 2.03 2.48 1.99 1-.04 1.38-.64 2.59-.64 1.21 0 1.55.64 2.6.62 1.07-.02 1.75-0.97 2.4-1.94.76-1.11 1.07-2.18 1.09-2.24-.02-.01-2.09-.8-2.11-3.15zM10.69 3.37c.55-.67.92-1.59.82-2.52-.79.03-1.75.53-2.32 1.19-.51.58-.95 1.52-.83 2.42.88.07 1.77-.45 2.33-1.09z"/>
      </svg>
    </div>

    <div class="nav-center">iPhone 17 Pro Max</div>

    <div class="nav-right">
      <span class="nav-price">From $1,199</span>
      <button class="nav-buy-btn" @click="scrollToPricing">Buy</button>
    </div>
  </nav>
</template>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 52px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 32px;
  z-index: 100;
  background: rgba(0, 0, 0, 0);
  border-bottom: 1px solid rgba(255, 255, 255, 0);
  transition:
    background 0.4s ease,
    border-color 0.4s ease,
    backdrop-filter 0.4s ease;
}

.navbar.scrolled {
  background: rgba(0, 0, 0, 0.8);
  border-bottom-color: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
}

.nav-left svg {
  display: block;
}

.nav-center {
  font-size: 14px;
  font-weight: 400;
  letter-spacing: 0.02em;
  color: #fff;
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
}

.nav-right {
  display: flex;
  align-items: center;
  gap: 16px;
}

.nav-price {
  font-size: 14px;
  color: rgba(255, 255, 255, 0.8);
}

.nav-buy-btn {
  background: #fff;
  color: #000;
  border: none;
  border-radius: 980px;
  padding: 7px 18px;
  font-size: 13px;
  font-weight: 500;
  font-family: 'Inter', sans-serif;
  cursor: none;
  transition: opacity 0.2s;
}

.nav-buy-btn:hover {
  opacity: 0.85;
}

@media (max-width: 768px) {
  .nav-center {
    display: none;
  }
  .nav-price {
    display: none;
  }
  .navbar {
    padding: 0 20px;
  }
}
</style>
