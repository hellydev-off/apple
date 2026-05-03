<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import * as THREE from 'three'
import { RectAreaLightUniformsLib } from 'three/addons/lights/RectAreaLightUniformsLib.js'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

RectAreaLightUniformsLib.init()

const canvasRef = ref(null)
let renderer, scene, camera, phoneGroup, animFrameId
let isScrolling = false
let scrollTimeout = null
const phoneState = { rotX: 0, rotY: 0, posX: 0, posY: 0, scale: 1 }

// Exposed so ColorsSection can change phone color
const bodyMaterial = ref(null)

function createScreenTexture() {
  const canvas = document.createElement('canvas')
  canvas.width = 512
  canvas.height = 1024
  const ctx = canvas.getContext('2d')

  const grad = ctx.createLinearGradient(0, 0, 0, 1024)
  grad.addColorStop(0, '#0a0a2e')
  grad.addColorStop(1, '#000010')
  ctx.fillStyle = grad
  ctx.fillRect(0, 0, 512, 1024)

  // Status bar time
  ctx.fillStyle = '#ffffff'
  ctx.font = 'bold 52px -apple-system, Arial'
  ctx.textAlign = 'center'
  ctx.fillText('9:41', 256, 110)

  // App icons grid
  const colors = [
    '#FF6B6B', '#4ECDC4', '#45B7D1', '#96CEB4',
    '#FFEAA7', '#DDA0DD', '#98D8C8', '#F7DC6F',
    '#BB8FCE', '#85C1E9', '#82E0AA', '#F1948A',
    '#AED6F1', '#A9DFBF', '#FAD7A0', '#D7BDE2',
    '#A3E4D7', '#F9E79F', '#FADBD8', '#D5E8D4',
  ]

  const cols = 4
  const rows = 5
  const iconSize = 72
  const startX = 48
  const startY = 200
  const gapX = (512 - startX * 2 - iconSize * cols) / (cols - 1)
  const gapY = 90

  colors.slice(0, cols * rows).forEach((color, i) => {
    const col = i % cols
    const row = Math.floor(i / cols)
    const x = startX + col * (iconSize + gapX)
    const y = startY + row * gapY
    const r = 18

    ctx.beginPath()
    ctx.moveTo(x + r, y)
    ctx.lineTo(x + iconSize - r, y)
    ctx.quadraticCurveTo(x + iconSize, y, x + iconSize, y + r)
    ctx.lineTo(x + iconSize, y + iconSize - r)
    ctx.quadraticCurveTo(x + iconSize, y + iconSize, x + iconSize - r, y + iconSize)
    ctx.lineTo(x + r, y + iconSize)
    ctx.quadraticCurveTo(x, y + iconSize, x, y + iconSize - r)
    ctx.lineTo(x, y + r)
    ctx.quadraticCurveTo(x, y, x + r, y)
    ctx.closePath()
    ctx.fillStyle = color
    ctx.fill()
  })

  // Dock background
  ctx.fillStyle = 'rgba(255,255,255,0.08)'
  const dockY = 920
  const dockH = 88
  ctx.beginPath()
  ctx.moveTo(32 + 20, dockY)
  ctx.lineTo(512 - 32 - 20, dockY)
  ctx.quadraticCurveTo(512 - 32, dockY, 512 - 32, dockY + 20)
  ctx.lineTo(512 - 32, dockY + dockH - 20)
  ctx.quadraticCurveTo(512 - 32, dockY + dockH, 512 - 32 - 20, dockY + dockH)
  ctx.lineTo(32 + 20, dockY + dockH)
  ctx.quadraticCurveTo(32, dockY + dockH, 32, dockY + dockH - 20)
  ctx.lineTo(32, dockY + 20)
  ctx.quadraticCurveTo(32, dockY, 32 + 20, dockY)
  ctx.closePath()
  ctx.fill()

  // Dock icons
  const dockColors = ['#4FC3F7', '#81C784', '#FFB74D', '#F06292']
  dockColors.forEach((color, i) => {
    const dockIconSize = 56
    const dockTotal = dockColors.length * dockIconSize + (dockColors.length - 1) * 16
    const startDockX = (512 - dockTotal) / 2
    const x = startDockX + i * (dockIconSize + 16)
    const y = dockY + (dockH - dockIconSize) / 2
    const r2 = 14
    ctx.beginPath()
    ctx.moveTo(x + r2, y)
    ctx.lineTo(x + dockIconSize - r2, y)
    ctx.quadraticCurveTo(x + dockIconSize, y, x + dockIconSize, y + r2)
    ctx.lineTo(x + dockIconSize, y + dockIconSize - r2)
    ctx.quadraticCurveTo(x + dockIconSize, y + dockIconSize, x + dockIconSize - r2, y + dockIconSize)
    ctx.lineTo(x + r2, y + dockIconSize)
    ctx.quadraticCurveTo(x, y + dockIconSize, x, y + dockIconSize - r2)
    ctx.lineTo(x, y + r2)
    ctx.quadraticCurveTo(x, y, x + r2, y)
    ctx.closePath()
    ctx.fillStyle = color
    ctx.fill()
  })

  return new THREE.CanvasTexture(canvas)
}

function buildPhone() {
  phoneGroup = new THREE.Group()

  // Determine if mobile for lower quality
  const isMobile = window.innerWidth < 768
  const segments = isMobile ? 4 : 8

  // Dynamically import RoundedBoxGeometry
  const { RoundedBoxGeometry } = THREE

  // Main body
  const bodyGeo = new THREE.BoxGeometry(1.8, 3.8, 0.18)
  const mat = new THREE.MeshPhysicalMaterial({
    color: new THREE.Color('#1a1a1a'),
    metalness: 0.95,
    roughness: 0.05,
    reflectivity: 1,
    clearcoat: 1,
    clearcoatRoughness: 0.05,
  })
  bodyMaterial.value = mat
  const body = new THREE.Mesh(bodyGeo, mat)
  body.castShadow = true
  phoneGroup.add(body)

  // Screen glass
  const screenGlassGeo = new THREE.BoxGeometry(1.6, 3.4, 0.01)
  const screenGlassMat = new THREE.MeshPhysicalMaterial({
    color: new THREE.Color('#050510'),
    metalness: 0,
    roughness: 0,
    transmission: 0.3,
    transparent: true,
    opacity: 0.95,
  })
  const screenGlass = new THREE.Mesh(screenGlassGeo, screenGlassMat)
  screenGlass.position.z = 0.095
  phoneGroup.add(screenGlass)

  // Screen content texture
  const screenTexture = createScreenTexture()
  const screenGeo = new THREE.PlaneGeometry(1.55, 3.35)
  const screenMat = new THREE.MeshBasicMaterial({ map: screenTexture })
  const screen = new THREE.Mesh(screenGeo, screenMat)
  screen.position.z = 0.105
  phoneGroup.add(screen)

  // Dynamic Island
  const diGeo = new THREE.CapsuleGeometry(0.065, 0.22, 8, 16)
  const diMat = new THREE.MeshBasicMaterial({ color: 0x000000 })
  const dynamicIsland = new THREE.Mesh(diGeo, diMat)
  dynamicIsland.rotation.z = Math.PI / 2
  dynamicIsland.position.set(0, 1.55, 0.11)
  phoneGroup.add(dynamicIsland)

  // Camera bump (back)
  const bumpGeo = new THREE.CylinderGeometry(0.28, 0.28, 0.06, 32)
  const bumpMat = new THREE.MeshPhysicalMaterial({
    color: new THREE.Color('#141414'),
    metalness: 0.95,
    roughness: 0.1,
    clearcoat: 0.8,
  })
  const cameraBump = new THREE.Mesh(bumpGeo, bumpMat)
  cameraBump.rotation.x = Math.PI / 2
  cameraBump.position.set(-0.52, 1.3, -0.12)
  phoneGroup.add(cameraBump)

  // Camera lenses
  const lensPositions = [
    [-0.52, 1.45, -0.15],
    [-0.65, 1.22, -0.15],
    [-0.39, 1.22, -0.15],
  ]
  lensPositions.forEach(pos => {
    const lensGeo = new THREE.CylinderGeometry(0.07, 0.07, 0.04, 32)
    const lensMat = new THREE.MeshPhysicalMaterial({
      color: new THREE.Color('#111111'),
      metalness: 1,
      roughness: 0.05,
    })
    const lens = new THREE.Mesh(lensGeo, lensMat)
    lens.rotation.x = Math.PI / 2
    lens.position.set(...pos)
    phoneGroup.add(lens)

    // Lens glass
    const lensGlassGeo = new THREE.CircleGeometry(0.055, 32)
    const lensGlassMat = new THREE.MeshPhysicalMaterial({
      color: new THREE.Color('#1a2a4a'),
      metalness: 0,
      roughness: 0,
      transmission: 0.5,
      transparent: true,
    })
    const lensGlass = new THREE.Mesh(lensGlassGeo, lensGlassMat)
    lensGlass.position.set(pos[0], pos[1], pos[2] - 0.02)
    phoneGroup.add(lensGlass)
  })

  // Side buttons (right)
  const btnMat = new THREE.MeshPhysicalMaterial({
    color: new THREE.Color('#2a2a2a'),
    metalness: 0.95,
    roughness: 0.05,
  })
  const btnPositions = [
    [0.925, 0.8, 0],
    [0.925, 0.4, 0],
    [0.925, 0.0, 0],
  ]
  btnPositions.forEach(pos => {
    const btnGeo = new THREE.BoxGeometry(0.04, 0.2, 0.06)
    const btn = new THREE.Mesh(btnGeo, btnMat)
    btn.position.set(...pos)
    phoneGroup.add(btn)
  })

  // Volume button (left)
  const volGeo = new THREE.BoxGeometry(0.04, 0.35, 0.06)
  const vol = new THREE.Mesh(volGeo, btnMat)
  vol.position.set(-0.925, 0.5, 0)
  phoneGroup.add(vol)

  // Silent switch (left)
  const silentGeo = new THREE.BoxGeometry(0.04, 0.16, 0.05)
  const silent = new THREE.Mesh(silentGeo, btnMat)
  silent.position.set(-0.925, 1.0, 0)
  phoneGroup.add(silent)

  scene.add(phoneGroup)
}

function setupLights() {
  const ambient = new THREE.AmbientLight(0xffffff, 0.3)
  scene.add(ambient)

  const dirLight1 = new THREE.DirectionalLight(0xffffff, 1.5)
  dirLight1.position.set(5, 5, 5)
  dirLight1.castShadow = true
  scene.add(dirLight1)

  const dirLight2 = new THREE.DirectionalLight(0x4488ff, 0.8)
  dirLight2.position.set(-3, 2, -5)
  scene.add(dirLight2)

  const pointLight = new THREE.PointLight(0xffffff, 0.5)
  pointLight.position.set(0, 0, 3)
  scene.add(pointLight)

  const rectLight = new THREE.RectAreaLight(0xffffff, 2, 4, 4)
  rectLight.position.set(0, 3, 2)
  rectLight.lookAt(0, 0, 0)
  scene.add(rectLight)

  const spotLight = new THREE.SpotLight(0xffffff, 1)
  spotLight.position.set(-5, 5, 5)
  spotLight.angle = 0.3
  scene.add(spotLight)
}

function setupScrollAnimations() {
  // Page load entry animation
  gsap.set(phoneGroup.position, { y: -5 })
  gsap.set(phoneGroup.rotation, { y: Math.PI })
  gsap.set(phoneGroup.scale, { x: 0.8, y: 0.8, z: 0.8 })

  gsap.to(phoneGroup.position, {
    y: 0,
    duration: 2,
    ease: 'power3.out',
    delay: 0.3,
  })
  gsap.to(phoneGroup.rotation, {
    y: 0,
    duration: 2,
    ease: 'power3.out',
    delay: 0.3,
  })
  gsap.to(phoneGroup.scale, {
    x: 1, y: 1, z: 1,
    duration: 2,
    ease: 'power3.out',
    delay: 0.3,
  })

  // Section 1 → 2
  ScrollTrigger.create({
    trigger: '#section-titanium',
    start: 'top bottom',
    end: 'bottom top',
    scrub: 1.5,
    onUpdate: (self) => {
      const p = self.progress
      phoneGroup.rotation.y = p * Math.PI * 0.3
      phoneGroup.position.x = p * 1.5
      phoneGroup.position.y = p * 0.3
      isScrolling = true
      clearTimeout(scrollTimeout)
      scrollTimeout = setTimeout(() => { isScrolling = false }, 150)
    },
  })

  // Section 2 → 3
  ScrollTrigger.create({
    trigger: '#section-camera',
    start: 'top bottom',
    end: 'bottom top',
    scrub: 1.5,
    onUpdate: (self) => {
      const p = self.progress
      phoneGroup.rotation.y = Math.PI * 0.3 + p * Math.PI * 0.7
      phoneGroup.position.x = 1.5 - p * 2.5
      phoneGroup.scale.setScalar(1 + p * 0.1)
      isScrolling = true
      clearTimeout(scrollTimeout)
      scrollTimeout = setTimeout(() => { isScrolling = false }, 150)
    },
  })

  // Section 3 → 4
  ScrollTrigger.create({
    trigger: '#section-display',
    start: 'top bottom',
    end: 'bottom top',
    scrub: 1.5,
    onUpdate: (self) => {
      const p = self.progress
      phoneGroup.rotation.y = Math.PI + p * Math.PI
      phoneGroup.rotation.x = p * -0.2
      phoneGroup.position.x = -1 + p
      phoneGroup.scale.setScalar(1.1 + p * 0.2)
      isScrolling = true
      clearTimeout(scrollTimeout)
      scrollTimeout = setTimeout(() => { isScrolling = false }, 150)
    },
  })

  // Section 4 → 5
  ScrollTrigger.create({
    trigger: '#section-chip',
    start: 'top bottom',
    end: 'bottom top',
    scrub: 1.5,
    onUpdate: (self) => {
      const p = self.progress
      phoneGroup.rotation.x = -0.2 + p * 0.6
      phoneGroup.scale.setScalar(1.3 - p * 0.4)
      phoneGroup.position.y = p * -0.5
      isScrolling = true
      clearTimeout(scrollTimeout)
      scrollTimeout = setTimeout(() => { isScrolling = false }, 150)
    },
  })

  // Section 5 → 6
  ScrollTrigger.create({
    trigger: '#section-colors',
    start: 'top bottom',
    end: 'bottom top',
    scrub: 1.5,
    onUpdate: (self) => {
      const p = self.progress
      phoneGroup.rotation.y = Math.PI * 2 + p * Math.PI * 0.5
      phoneGroup.scale.setScalar(0.9 + p * 0.1)
      phoneGroup.position.x = p * -0 + (1 - p) * 0
      phoneGroup.position.y = -0.5 + p * 0.5
      phoneGroup.rotation.x = 0.4 - p * 0.4
      isScrolling = true
      clearTimeout(scrollTimeout)
      scrollTimeout = setTimeout(() => { isScrolling = false }, 150)
    },
  })
}

function animate() {
  animFrameId = requestAnimationFrame(animate)
  if (!isScrolling && phoneGroup) {
    phoneGroup.rotation.y += 0.003
  }
  renderer.render(scene, camera)
}

function onResize() {
  const w = window.innerWidth
  const h = window.innerHeight
  camera.aspect = w / h
  camera.updateProjectionMatrix()
  renderer.setSize(w, h)
}

onMounted(() => {
  if (window.innerWidth < 768) return // skip Three.js on mobile

  const canvas = canvasRef.value
  renderer = new THREE.WebGLRenderer({
    canvas,
    antialias: true,
    alpha: true,
  })
  renderer.setSize(window.innerWidth, window.innerHeight)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, window.innerWidth < 768 ? 1 : 2))
  renderer.toneMapping = THREE.ACESFilmicToneMapping
  renderer.toneMappingExposure = 1.2
  renderer.outputColorSpace = THREE.SRGBColorSpace
  renderer.shadowMap.enabled = true
  renderer.shadowMap.type = THREE.PCFSoftShadowMap

  scene = new THREE.Scene()

  camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 100)
  camera.position.set(0, 0, 6)

  setupLights()
  buildPhone()
  setupScrollAnimations()
  animate()

  window.addEventListener('resize', onResize)

  // Expose color change function globally
  window.__setPhoneColor = (hex) => {
    if (bodyMaterial.value) {
      bodyMaterial.value.color.set(hex)
    }
  }
})

onUnmounted(() => {
  cancelAnimationFrame(animFrameId)
  window.removeEventListener('resize', onResize)
  ScrollTrigger.getAll().forEach(t => t.kill())
  renderer?.dispose()
})
</script>

<template>
  <canvas
    ref="canvasRef"
    class="phone-canvas"
  />
</template>

<style scoped>
.phone-canvas {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
  pointer-events: none;
}

@media (max-width: 768px) {
  .phone-canvas {
    display: none;
  }
}
</style>
