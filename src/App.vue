<template>
  <div>
    <Header />
    <main class="main">
      <Sidebar />
      <Content />
    </main>
  </div>
</template>

<script setup>
import Header from './components/Header.vue'
import Sidebar from './components/Sidebar.vue'
import Content from './components/Content.vue'
</script>


<style scoped lang="scss">
.main {
  display: grid;
  grid-template-columns: 280px 1fr;
  gap: 36px;
  margin-top: 36px;
}

@media (max-width: 575px) {
  .main {
    grid-template-columns: 1fr;
  }
}
</style>
