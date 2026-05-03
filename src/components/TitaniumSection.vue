<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

const sectionRef = ref(null)
const labelRef = ref(null)
const headingRef = ref(null)
const subRef = ref(null)
const bodyRef = ref(null)

function splitChars(el) {
  if (!el) return []
  const text = el.textContent
  el.textContent = ''
  return text.split('').map(ch => {
    const span = document.createElement('span')
    span.textContent = ch === ' ' ? ' ' : ch
    span.style.display = 'inline-block'
    el.appendChild(span)
    return span
  })
}

onMounted(() => {
  const chars = splitChars(headingRef.value)

  const tl = gsap.timeline({
    scrollTrigger: {
      trigger: sectionRef.value,
      start: 'top 80%',
      toggleActions: 'play none none reverse',
    },
  })

  tl.from(labelRef.value, { opacity: 0, y: 20, duration: 0.6, ease: 'power2.out' })
    .from(chars, {
      opacity: 0,
      y: 80,
      rotateX: -90,
      stagger: 0.04,
      duration: 0.6,
      ease: 'power3.out',
    }, '-=0.2')
    .from(subRef.value, { opacity: 0, y: 24, duration: 0.7, ease: 'power2.out' }, '-=0.2')
    .from(bodyRef.value, { opacity: 0, y: 20, duration: 0.6, ease: 'power2.out' }, '-=0.3')
})
</script>

<template>
  <section id="section-titanium" ref="sectionRef" class="titanium-section">
    <div class="titanium-content">
      <p ref="labelRef" class="section-label">DESIGN</p>
      <h2 ref="headingRef" class="titanium-heading">Titanium.</h2>
      <p ref="subRef" class="titanium-sub">The strongest material<br>ever in an iPhone.</p>
      <p ref="bodyRef" class="titanium-body">
        Aerospace-grade Grade 5 titanium.<br>
        20% lighter. 30% stronger.
      </p>
    </div>
  </section>
</template>

<style scoped>
.titanium-section {
  height: 100vh;
  position: relative;
  z-index: 2;
  display: flex;
  align-items: center;
  padding: 0 10%;
}

.titanium-content {
  max-width: 50%;
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.section-label {
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.15em;
  color: rgba(255, 255, 255, 0.5);
  margin: 0;
}

.titanium-heading {
  font-size: clamp(56px, 8vw, 96px);
  font-weight: 600;
  letter-spacing: -0.04em;
  color: #fff;
  margin: 0;
  line-height: 1;
  perspective: 600px;
}

.titanium-sub {
  font-size: clamp(20px, 2.5vw, 28px);
  font-weight: 300;
  color: rgba(255, 255, 255, 0.8);
  line-height: 1.4;
  margin: 0;
}

.titanium-body {
  font-size: 17px;
  color: rgba(255, 255, 255, 0.55);
  line-height: 1.6;
  margin: 0;
}

@media (max-width: 768px) {
  .titanium-section {
    align-items: flex-start;
    padding: 120px 5% 0;
  }
  .titanium-content {
    max-width: 100%;
  }
}
</style>
