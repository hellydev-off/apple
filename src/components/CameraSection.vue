<script setup>
import { onMounted, ref } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

const sectionRef = ref(null)
const labelRef = ref(null)
const headingRef = ref(null)
const pillsRef = ref(null)
const bodyRef = ref(null)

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
  const pills = pillsRef.value?.querySelectorAll('.pill') || []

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
    .from(pills, {
      opacity: 0,
      x: 60,
      stagger: 0.1,
      duration: 0.6,
      ease: 'power2.out',
    }, '-=0.2')
    .from(bodyRef.value, { opacity: 0, y: 20, duration: 0.6, ease: 'power2.out' }, '-=0.2')
})
</script>

<template>
  <section id="section-camera" ref="sectionRef" class="camera-section">
    <div class="camera-content">
      <p ref="labelRef" class="section-label">CAMERA</p>
      <h2 ref="headingRef" class="camera-heading">48 MP.</h2>

      <div ref="pillsRef" class="pills">
        <div class="pill">
          <!-- Camera lens icon -->
          <svg class="pill-icon" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="12" cy="12" r="9"/>
            <circle cx="12" cy="12" r="4"/>
            <circle cx="12" cy="12" r="1" fill="currentColor"/>
          </svg>
          <span>Main 48 MP · f/1.78 aperture</span>
        </div>
        <div class="pill">
          <!-- Zoom / telescope icon -->
          <svg class="pill-icon" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="11" cy="11" r="7"/>
            <line x1="21" y1="21" x2="16.65" y2="16.65"/>
            <line x1="11" y1="8" x2="11" y2="14"/>
            <line x1="8" y1="11" x2="14" y2="11"/>
          </svg>
          <span>Telephoto · 12× optical zoom</span>
        </div>
        <div class="pill">
          <!-- Moon / night icon -->
          <svg class="pill-icon" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/>
          </svg>
          <span>Night mode on all lenses</span>
        </div>
      </div>

      <p ref="bodyRef" class="camera-body">
        A pro three-camera system.<br>
        Shoots like a cinema camera.
      </p>
    </div>
  </section>
</template>

<style scoped>
.camera-section {
  height: 100vh;
  position: relative;
  z-index: 2;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  padding: 0 10%;
}

.camera-content {
  max-width: 50%;
  display: flex;
  flex-direction: column;
  gap: 24px;
  text-align: right;
  align-items: flex-end;
}

.section-label {
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.15em;
  color: rgba(255, 255, 255, 0.5);
  margin: 0;
}

.camera-heading {
  font-size: clamp(72px, 10vw, 128px);
  font-weight: 700;
  letter-spacing: -0.04em;
  color: #fff;
  margin: 0;
  line-height: 1;
  perspective: 600px;
}

.pills {
  display: flex;
  flex-direction: column;
  gap: 12px;
  align-items: flex-end;
}

.pill {
  display: flex;
  align-items: center;
  gap: 10px;
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 980px;
  padding: 12px 24px;
  font-size: 15px;
  color: rgba(255, 255, 255, 0.85);
  white-space: nowrap;
}

.pill-icon {
  flex-shrink: 0;
  color: rgba(255, 255, 255, 0.7);
}

.camera-body {
  font-size: 17px;
  color: rgba(255, 255, 255, 0.55);
  line-height: 1.6;
  margin: 0;
}

@media (max-width: 768px) {
  .camera-section {
    justify-content: flex-start;
    align-items: flex-start;
    padding: 120px 5% 0;
  }
  .camera-content {
    max-width: 100%;
    text-align: left;
    align-items: flex-start;
  }
  .pills {
    align-items: flex-start;
  }
  .pill {
    white-space: normal;
  }
}
</style>
