<script setup>
import { onMounted, onUnmounted, ref } from 'vue'

const outerRef = ref(null)
const dotRef = ref(null)

let mouse = { x: -100, y: -100 }
let pos = { x: -100, y: -100 }
let rafId = null
let isHoveringButton = false
let isHoveringHeading = false

function lerp(a, b, t) {
  return a + (b - a) * t
}

function loop() {
  pos.x = lerp(pos.x, mouse.x, 0.15)
  pos.y = lerp(pos.y, mouse.y, 0.15)

  if (outerRef.value) {
    outerRef.value.style.transform = `translate(${pos.x - 20}px, ${pos.y - 20}px) ${isHoveringButton ? 'scale(2.5)' : isHoveringHeading ? 'scale(3)' : 'scale(1)'}`
    if (isHoveringButton) {
      outerRef.value.style.background = 'rgba(255,255,255,0.1)'
      outerRef.value.style.borderColor = 'white'
    } else if (isHoveringHeading) {
      outerRef.value.style.background = 'transparent'
      outerRef.value.style.borderColor = 'rgba(255,255,255,0.3)'
    } else {
      outerRef.value.style.background = 'transparent'
      outerRef.value.style.borderColor = 'rgba(255,255,255,0.5)'
    }
  }
  if (dotRef.value) {
    dotRef.value.style.transform = `translate(${mouse.x - 3}px, ${mouse.y - 3}px) scale(${isHoveringButton ? 0 : 1})`
  }

  rafId = requestAnimationFrame(loop)
}

function onMouseMove(e) {
  mouse.x = e.clientX
  mouse.y = e.clientY
}

function onMouseOver(e) {
  const el = e.target
  if (el.matches('button, a, [data-cursor-button]')) {
    isHoveringButton = true
    isHoveringHeading = false
  } else if (el.matches('h1, h2, h3, [data-cursor-heading]')) {
    isHoveringHeading = true
    isHoveringButton = false
  }
}

function onMouseOut(e) {
  const el = e.target
  if (el.matches('button, a, [data-cursor-button], h1, h2, h3, [data-cursor-heading]')) {
    isHoveringButton = false
    isHoveringHeading = false
  }
}

onMounted(() => {
  window.addEventListener('mousemove', onMouseMove)
  document.addEventListener('mouseover', onMouseOver)
  document.addEventListener('mouseout', onMouseOut)
  loop()
})

onUnmounted(() => {
  window.removeEventListener('mousemove', onMouseMove)
  document.removeEventListener('mouseover', onMouseOver)
  document.removeEventListener('mouseout', onMouseOut)
  cancelAnimationFrame(rafId)
})
</script>

<template>
  <div ref="outerRef" class="cursor-outer" />
  <div ref="dotRef" class="cursor-dot" />
</template>

<style scoped>
.cursor-outer {
  position: fixed;
  top: 0;
  left: 0;
  width: 40px;
  height: 40px;
  border: 1px solid rgba(255, 255, 255, 0.5);
  border-radius: 50%;
  pointer-events: none;
  z-index: 9999;
  transition:
    background 0.2s,
    border-color 0.2s,
    transform 0.08s;
  will-change: transform;
}

.cursor-dot {
  position: fixed;
  top: 0;
  left: 0;
  width: 6px;
  height: 6px;
  background: #fff;
  border-radius: 50%;
  pointer-events: none;
  z-index: 9999;
  transition: transform 0.15s;
  will-change: transform;
}

@media (max-width: 768px) {
  .cursor-outer,
  .cursor-dot {
    display: none;
  }
}
</style>
