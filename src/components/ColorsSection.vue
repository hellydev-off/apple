<script setup>
import { onMounted, ref } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

const sectionRef = ref(null)
const labelRef = ref(null)
const line1Ref = ref(null)
const line2Ref = ref(null)
const swatchesRef = ref(null)

const colors = [
  { name: 'Natural', hex: '#b5a898' },
  { name: 'Black', hex: '#3d3d3d' },
  { name: 'White', hex: '#f0ede8' },
  { name: 'Desert', hex: '#c4a882' },
  { name: 'Indigo', hex: '#4b5d8a' },
]

const hoveredColor = ref(null)

function selectColor(hex) {
  if (window.__setPhoneColor) {
    window.__setPhoneColor(hex)
  }
}

onMounted(() => {
  const swatches = swatchesRef.value?.querySelectorAll('.swatch-wrap') || []

  const tl = gsap.timeline({
    scrollTrigger: {
      trigger: sectionRef.value,
      start: 'top 80%',
      toggleActions: 'play none none reverse',
    },
  })

  tl.from(labelRef.value, { opacity: 0, y: 20, duration: 0.6, ease: 'power2.out' })
    .from(line1Ref.value, { opacity: 0, x: -80, duration: 0.7, ease: 'power3.out' }, '-=0.2')
    .from(line2Ref.value, { opacity: 0, x: 80, duration: 0.7, ease: 'power3.out' }, '-=0.5')
    .from(swatches, {
      opacity: 0,
      y: 40,
      scale: 0.8,
      stagger: { each: 0.1, ease: 'power2.out' },
      duration: 0.6,
      ease: 'back.out(1.7)',
    }, '-=0.2')
})
</script>

<template>
  <section id="section-colors" ref="sectionRef" class="colors-section">
    <div class="colors-content">
      <p ref="labelRef" class="section-label">COLORS</p>

      <div class="heading-wrap">
        <h2 ref="line1Ref" class="colors-line">Five shades</h2>
        <h2 ref="line2Ref" class="colors-line">of titanium.</h2>
      </div>

      <div ref="swatchesRef" class="swatches">
        <div
          v-for="color in colors"
          :key="color.hex"
          class="swatch-wrap"
          @mouseenter="hoveredColor = color.hex"
          @mouseleave="hoveredColor = null"
          @click="selectColor(color.hex)"
        >
          <div
            class="swatch"
            :style="{ background: color.hex }"
          />
          <span class="swatch-label" :class="{ visible: hoveredColor === color.hex }">
            {{ color.name }}
          </span>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.colors-section {
  height: 100vh;
  position: relative;
  z-index: 2;
  display: flex;
  align-items: center;
  justify-content: center;
}

.colors-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 48px;
  padding: 0 5%;
}

.section-label {
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.15em;
  color: rgba(255, 255, 255, 0.5);
  margin: 0;
}

.heading-wrap {
  display: flex;
  flex-direction: column;
  gap: 0;
}

.colors-line {
  font-size: clamp(48px, 7vw, 88px);
  font-weight: 600;
  letter-spacing: -0.03em;
  color: #fff;
  margin: 0;
  line-height: 1.1;
}

.swatches {
  display: flex;
  gap: 24px;
  justify-content: center;
  flex-wrap: wrap;
}

.swatch-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  cursor: none;
}

.swatch {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  border: 2px solid transparent;
  transition: border-color 0.2s, transform 0.2s;
}

.swatch-wrap:hover .swatch {
  border-color: rgba(255, 255, 255, 0.4);
  transform: scale(1.08);
}

.swatch-label {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.6);
  opacity: 0;
  transition: opacity 0.2s;
  white-space: nowrap;
}

.swatch-label.visible {
  opacity: 1;
}

@media (max-width: 768px) {
  .swatch {
    width: 48px;
    height: 48px;
  }
}
</style>
