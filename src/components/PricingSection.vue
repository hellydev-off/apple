<script setup>
import { onMounted, ref } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

const sectionRef = ref(null)
const priceRef = ref(null)

const storageOptions = [
  { label: '256 GB', price: '$1,199' },
  { label: '512 GB', price: '$1,399' },
  { label: '1 TB', price: '$1,599' },
]

const activeIndex = ref(0)
const displayedPrice = ref(storageOptions[0].price)
const isAnimating = ref(false)

function selectStorage(index) {
  if (isAnimating.value || index === activeIndex.value) return
  isAnimating.value = true

  gsap.to(priceRef.value, {
    opacity: 0,
    y: -20,
    duration: 0.25,
    ease: 'power2.in',
    onComplete: () => {
      activeIndex.value = index
      displayedPrice.value = storageOptions[index].price
      gsap.fromTo(
        priceRef.value,
        { opacity: 0, y: 20 },
        {
          opacity: 1,
          y: 0,
          duration: 0.3,
          ease: 'power2.out',
          onComplete: () => { isAnimating.value = false },
        }
      )
    },
  })
}

onMounted(() => {
  const tl = gsap.timeline({
    scrollTrigger: {
      trigger: sectionRef.value,
      start: 'top 80%',
      toggleActions: 'play none none reverse',
    },
  })

  tl.from(sectionRef.value.querySelectorAll('.animate-in'), {
    opacity: 0,
    y: 30,
    stagger: 0.12,
    duration: 0.7,
    ease: 'power2.out',
  })
})
</script>

<template>
  <section id="section-pricing" ref="sectionRef" class="pricing-section">
    <div class="pricing-content">
      <h2 class="pricing-title animate-in">iPhone 17 Pro Max</h2>

      <p ref="priceRef" class="pricing-price animate-in">From {{ displayedPrice }}</p>

      <div class="storage-toggle animate-in">
        <button
          v-for="(opt, i) in storageOptions"
          :key="opt.label"
          :class="['storage-btn', { active: activeIndex === i }]"
          @click="selectStorage(i)"
        >
          {{ opt.label }}
        </button>
      </div>

      <div class="pricing-buttons animate-in">
        <a href="https://www.apple.com/shop/buy-iphone" target="_blank" rel="noopener" class="btn-buy">Buy</a>
        <a href="https://www.apple.com/shop/compare/phones" target="_blank" rel="noopener" class="btn-compare">Compare models</a>
      </div>

      <p class="fine-print animate-in">
        Prices include taxes. Free delivery in 1–3 business days.
      </p>
    </div>
  </section>
</template>

<style scoped>
.pricing-section {
  height: 100vh;
  position: relative;
  z-index: 2;
  display: flex;
  align-items: center;
  justify-content: center;
}

.pricing-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 28px;
  padding: 0 5%;
}

.pricing-title {
  font-size: clamp(36px, 5vw, 56px);
  font-weight: 600;
  color: #fff;
  margin: 0;
  letter-spacing: -0.02em;
}

.pricing-price {
  font-size: clamp(28px, 4vw, 48px);
  font-weight: 300;
  color: rgba(255, 255, 255, 0.7);
  margin: 0;
}

.storage-toggle {
  display: flex;
  gap: 0;
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 980px;
  overflow: hidden;
}

.storage-btn {
  background: transparent;
  color: rgba(255, 255, 255, 0.6);
  border: none;
  padding: 10px 24px;
  font-size: 15px;
  font-family: 'Inter', sans-serif;
  cursor: none;
  transition: background 0.2s, color 0.2s;
}

.storage-btn.active {
  background: #fff;
  color: #000;
  font-weight: 500;
}

.storage-btn:not(.active):hover {
  color: #fff;
}

.pricing-buttons {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
  justify-content: center;
}

.btn-buy {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: #fff;
  color: #000;
  border: none;
  border-radius: 980px;
  height: 56px;
  min-width: 240px;
  font-size: 19px;
  font-weight: 500;
  font-family: 'Inter', sans-serif;
  text-decoration: none;
  cursor: none;
  transition: opacity 0.2s, transform 0.2s;
}

.btn-buy:hover {
  opacity: 0.85;
  transform: scale(1.02);
}

.btn-compare {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: transparent;
  color: #fff;
  border: 1px solid rgba(255, 255, 255, 0.4);
  border-radius: 980px;
  height: 56px;
  min-width: 240px;
  font-size: 19px;
  font-weight: 400;
  font-family: 'Inter', sans-serif;
  text-decoration: none;
  cursor: none;
  transition: border-color 0.2s, transform 0.2s;
}

.btn-compare:hover {
  border-color: #fff;
  transform: scale(1.02);
}

.fine-print {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.35);
  margin: 0;
}

@media (max-width: 768px) {
  .btn-buy,
  .btn-compare {
    min-width: unset;
    width: 100%;
  }
  .pricing-buttons {
    width: 100%;
    flex-direction: column;
  }
}
</style>
