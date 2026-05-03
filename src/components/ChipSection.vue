<script setup>
import { onMounted, ref } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

const sectionRef = ref(null)
const labelRef = ref(null)
const headingRef = ref(null)
const subtextRef = ref(null)

function splitChars(el) {
  if (!el) return []
  const text = el.textContent
  el.textContent = ''
  return text.split('').map(ch => {
    const span = document.createElement('span')
    span.textContent = ch === ' ' ? ' ' : ch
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
      stagger: 0.06,
      duration: 0.8,
      ease: 'power3.out',
    }, '-=0.2')
    .from(subtextRef.value, { opacity: 0, y: 24, duration: 0.7, ease: 'power2.out' }, '-=0.2')
})
</script>

<template>
  <section id="section-chip" ref="sectionRef" class="chip-section">
    <div class="orb" />
    <div class="chip-content">
      <p ref="labelRef" class="section-label">CHIP</p>
      <h2 ref="headingRef" class="chip-heading">A19 Pro.</h2>
      <p ref="subtextRef" class="chip-subtext">
        3nm process. 40% faster GPU.<br>
        Next-generation NPU for Apple Intelligence.
      </p>
    </div>
  </section>
</template>

<style scoped>
.chip-section {
  height: 100vh;
  position: relative;
  z-index: 2;
  display: flex;
  align-items: center;
  justify-content: center;
  background: radial-gradient(ellipse at center, rgba(99, 102, 241, 0.08) 0%, transparent 70%);
  overflow: hidden;
}

.orb {
  position: absolute;
  width: 600px;
  height: 600px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(99, 102, 241, 0.15), transparent 70%);
  z-index: -1;
  animation: pulse 4s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); opacity: 0.5; }
  50% { transform: scale(1.1); opacity: 1; }
}

.chip-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 24px;
  padding: 0 5%;
}

.section-label {
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.15em;
  color: rgba(255, 255, 255, 0.5);
  margin: 0;
}

.chip-heading {
  font-size: clamp(80px, 12vw, 160px);
  font-weight: 800;
  letter-spacing: -0.05em;
  background: linear-gradient(135deg, #fff 0%, rgba(255, 255, 255, 0.4) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin: 0;
  line-height: 1;
  perspective: 600px;
}

.chip-subtext {
  font-size: 19px;
  color: rgba(255, 255, 255, 0.65);
  line-height: 1.6;
  max-width: 600px;
  margin: 0;
}
</style>
