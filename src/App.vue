<script setup>
import SiteHeader from "./components/SiteHeader.vue";
import HeroSection from "./components/HeroSection.vue";
import SocialPost from "./components/SocialPost.vue";
import SiteFooter from "./components/SiteFooter.vue";
</script>

<template>
  <div class="app">
    <SiteHeader />
    <main>
      <HeroSection />
      <SocialPost />
    </main>
    <SiteFooter />
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

main {
  flex: 1;
  max-width: 800px;
  width: 100%;
  margin: 0 auto;
  padding: 0 24px;
}
</style>
