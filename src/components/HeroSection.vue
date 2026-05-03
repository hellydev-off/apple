<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import { gsap } from 'gsap'

const titleRef = ref(null)
const subtitleRef = ref(null)
const buttonsRef = ref(null)
const scrollIndicatorRef = ref(null)

let scrollIndicatorAnim = null

function scrollToPricing() {
  document.getElementById('section-pricing')?.scrollIntoView({ behavior: 'smooth' })
}

function scrollToNext() {
  document.getElementById('section-titanium')?.scrollIntoView({ behavior: 'smooth' })
}

function hideScrollIndicator() {
  if (scrollIndicatorRef.value) {
    gsap.to(scrollIndicatorRef.value, { opacity: 0, duration: 0.3 })
  }
  window.removeEventListener('scroll', hideScrollIndicator)
}

onMounted(() => {
  gsap.from(titleRef.value, {
    opacity: 0,
    y: 30,
    duration: 0.8,
    ease: 'power2.out',
    delay: 1.2,
  })
  gsap.from(subtitleRef.value, {
    opacity: 0,
    y: 20,
    duration: 0.8,
    ease: 'power2.out',
    delay: 1.5,
  })
  gsap.from(buttonsRef.value, {
    opacity: 0,
    y: 20,
    duration: 0.8,
    ease: 'power2.out',
    delay: 1.8,
  })

  // Scroll indicator pulse
  gsap.set(scrollIndicatorRef.value, { opacity: 0 })
  scrollIndicatorAnim = gsap.to(scrollIndicatorRef.value, {
    opacity: 1,
    duration: 1,
    delay: 2.5,
    ease: 'power2.inOut',
    yoyo: true,
    repeat: -1,
    repeatDelay: 0.5,
  })

  window.addEventListener('scroll', hideScrollIndicator, { once: true, passive: true })
})

onUnmounted(() => {
  scrollIndicatorAnim?.kill()
  window.removeEventListener('scroll', hideScrollIndicator)
})
</script>

<template>
  <section id="section-hero" class="hero-section">
    <div class="hero-content">
      <h1 ref="titleRef" class="hero-title">iPhone 17 Pro Max</h1>
      <p ref="subtitleRef" class="hero-subtitle">Titanium. Intelligence. Pro.</p>
      <div ref="buttonsRef" class="hero-buttons">
        <button class="btn-primary" @click="scrollToPricing">Buy</button>
        <button class="btn-secondary" @click="scrollToNext">Learn more ↓</button>
      </div>
    </div>

    <div ref="scrollIndicatorRef" class="scroll-indicator">
      <span class="scroll-text">Scroll to explore</span>
      <div class="chevron">
        <svg width="16" height="10" viewBox="0 0 16 10" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path d="M1 1L8 8L15 1" stroke="rgba(255,255,255,0.6)" stroke-width="1.5" stroke-linecap="round"/>
        </svg>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero-section {
  height: 100vh;
  position: relative;
  z-index: 2;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-top: 160px;
}

.hero-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 20px;
}

.hero-title {
  font-size: clamp(48px, 7vw, 80px);
  font-weight: 600;
  letter-spacing: -0.03em;
  color: #fff;
  line-height: 1.05;
  margin: 0;
}

.hero-subtitle {
  font-size: clamp(28px, 4vw, 48px);
  font-weight: 300;
  color: rgba(255, 255, 255, 0.7);
  margin: 0;
}

.hero-buttons {
  display: flex;
  gap: 16px;
  margin-top: 12px;
  flex-wrap: wrap;
  justify-content: center;
}

.btn-primary {
  background: #fff;
  color: #000;
  border: none;
  border-radius: 980px;
  padding: 14px 32px;
  font-size: 17px;
  font-weight: 500;
  font-family: 'Inter', sans-serif;
  cursor: none;
  transition: opacity 0.2s, transform 0.2s;
}

.btn-primary:hover {
  opacity: 0.85;
  transform: scale(1.02);
}

.btn-secondary {
  background: transparent;
  color: #fff;
  border: 1px solid rgba(255, 255, 255, 0.5);
  border-radius: 980px;
  padding: 14px 32px;
  font-size: 17px;
  font-weight: 400;
  font-family: 'Inter', sans-serif;
  cursor: none;
  transition: border-color 0.2s, transform 0.2s;
}

.btn-secondary:hover {
  border-color: #fff;
  transform: scale(1.02);
}

.scroll-indicator {
  position: absolute;
  bottom: 40px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.scroll-text {
  font-size: 12px;
  font-weight: 400;
  color: rgba(255, 255, 255, 0.5);
  letter-spacing: 0.08em;
}

.chevron {
  animation: bounce 1.5s ease-in-out infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(4px); }
}

@media (max-width: 768px) {
  .hero-buttons {
    flex-direction: column;
    width: 100%;
    padding: 0 24px;
  }
  .btn-primary,
  .btn-secondary {
    width: 100%;
    text-align: center;
  }
}
</style>
