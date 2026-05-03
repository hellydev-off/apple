<script setup>
import CustomCursor from './components/CustomCursor.vue'
import NavBar from './components/NavBar.vue'
import PhoneModel from './components/PhoneModel.vue'
import HeroSection from './components/HeroSection.vue'
import TitaniumSection from './components/TitaniumSection.vue'
import CameraSection from './components/CameraSection.vue'
import DisplaySection from './components/DisplaySection.vue'
import ChipSection from './components/ChipSection.vue'
import ColorsSection from './components/ColorsSection.vue'
import PricingSection from './components/PricingSection.vue'
</script>

<template>
  <div class="app-root">
    <CustomCursor />
    <NavBar />
    <PhoneModel />
    <main>
      <HeroSection />
      <TitaniumSection />
      <CameraSection />
      <DisplaySection />
      <ChipSection />
      <ColorsSection />
      <PricingSection />
    </main>
  </div>
</template>

<style>
.app-root {
  width: 100%;
  background: #000;
}

main {
  position: relative;
  z-index: 2;
}
</style>
