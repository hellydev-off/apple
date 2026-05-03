<script setup>
import { onMounted, ref } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

const sectionRef = ref(null)
const labelRef = ref(null)
const line1Ref = ref(null)
const line2Ref = ref(null)
const statsRef = ref(null)
const ruleRef = ref(null)

const stats = [
  { value: 2000, suffix: ' nits', label: 'peak brightness', display: ref('0') },
  { value: 120, suffix: ' Hz', label: 'ProMotion', display: ref('0') },
  { value: 1, suffix: ' mm', label: 'Always‑On display', display: ref('0') },
]

function animateCounter(statObj, duration = 1.5) {
  const obj = { val: 0 }
  gsap.to(obj, {
    val: statObj.value,
    duration,
    ease: 'power2.out',
    onUpdate() {
      statObj.display.value = Math.round(obj.val).toLocaleString('en-US')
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

  tl.from(labelRef.value, { opacity: 0, y: 20, duration: 0.6, ease: 'power2.out' })
    .from(line1Ref.value, { opacity: 0, x: -80, duration: 0.7, ease: 'power3.out' }, '-=0.2')
    .from(line2Ref.value, { opacity: 0, x: 80, duration: 0.7, ease: 'power3.out' }, '-=0.5')

  // Stats counter
  ScrollTrigger.create({
    trigger: statsRef.value,
    start: 'top 85%',
    onEnter: () => {
      stats.forEach(s => animateCounter(s))
      gsap.from(statsRef.value.querySelectorAll('.stat-item'), {
        opacity: 0,
        y: 30,
        stagger: 0.15,
        duration: 0.7,
        ease: 'power2.out',
      })
    },
    once: true,
  })

  // Rule expand
  ScrollTrigger.create({
    trigger: ruleRef.value,
    start: 'top 90%',
    onEnter: () => {
      gsap.fromTo(ruleRef.value, { width: '0%' }, { width: '100%', duration: 1.2, ease: 'power2.inOut' })
    },
    once: true,
  })
})
</script>

<template>
  <section id="section-display" ref="sectionRef" class="display-section">
    <div class="display-content">
      <p ref="labelRef" class="section-label">DISPLAY</p>

      <div class="heading-wrap">
        <h2 ref="line1Ref" class="display-line">Super Retina</h2>
        <h2 ref="line2Ref" class="display-line">XDR Pro.</h2>
      </div>

      <div ref="ruleRef" class="rule" />

      <div ref="statsRef" class="stats-row">
        <div v-for="(stat, i) in stats" :key="i" class="stat-item">
          <span class="stat-number">{{ stat.display.value }}{{ stat.suffix }}</span>
          <span class="stat-label">{{ stat.label }}</span>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.display-section {
  height: 100vh;
  position: relative;
  z-index: 2;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.display-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 32px;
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

.display-line {
  font-size: clamp(48px, 7vw, 88px);
  font-weight: 600;
  letter-spacing: -0.03em;
  color: #fff;
  margin: 0;
  line-height: 1.1;
}

.rule {
  height: 1px;
  background: rgba(255, 255, 255, 0.1);
  width: 0%;
  max-width: 600px;
}

.stats-row {
  display: flex;
  gap: 64px;
  justify-content: center;
  flex-wrap: wrap;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.stat-number {
  font-size: clamp(48px, 6vw, 72px);
  font-weight: 700;
  color: #fff;
  line-height: 1;
}

.stat-label {
  font-size: 14px;
  color: rgba(255, 255, 255, 0.5);
  font-weight: 400;
}

@media (max-width: 768px) {
  .stats-row {
    gap: 32px;
  }
}
</style>
