<template>
  <main class="page">
    <div class="content">
      <h1>Growth Tracker</h1>
      <p>Рабочее пространство маркетинговых экспериментов</p>
    </div>
  </main>
</template>

<style scoped>
:global(*) {
  box-sizing: border-box;
}

:global(body) {
  margin: 0;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  color: #202938;
  background: #f7f8fa;
}

.page {
  display: grid;
  min-height: 100vh;
  place-items: center;
  padding: 2rem;
}

.content {
  max-width: 40rem;
  text-align: center;
}

h1 {
  margin: 0 0 0.75rem;
  font-size: clamp(2rem, 5vw, 3rem);
  letter-spacing: -0.04em;
}

p {
  margin: 0;
  color: #647084;
  font-size: 1.125rem;
  line-height: 1.6;
}
</style>
