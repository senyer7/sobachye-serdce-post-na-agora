<template>
  <header class="header">
    <div class="header-inner">
      <span class="logo">Агора</span>
      <nav class="nav">
        <a href="#post">Пост</a>
        <a href="#about">О проекте</a>
      </nav>
    </div>
  </header>
</template>

<style scoped>
.header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(250, 250, 250, 0.85);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid #e8e8e8;
}

.header-inner {
  max-width: 800px;
  margin: 0 auto;
  padding: 16px 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  font-family: "Unbounded", sans-serif;
  font-weight: 700;
  font-size: 1.25rem;
  letter-spacing: -0.02em;
  color: #1a1a1a;
}

.nav {
  display: flex;
  gap: 24px;
}

.nav a {
  text-decoration: none;
  color: #666;
  font-size: 0.875rem;
  font-weight: 545;
  transition: color 0.2s;
}

.nav a:hover {
  color: #1a1a1a;
}
</style>
