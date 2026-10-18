<template>
  <div class="workspace-page">
    <header class="workspace-header">
      <p class="workspace-header__eyebrow">Ошибка 404</p>
      <h1>Страница не найдена</h1>
      <p class="workspace-header__description">
        Возможно, адрес введён неверно или страница была перемещена.
      </p>
    </header>

    <RouterLink class="workspace-link" to="/overview">Перейти к обзору</RouterLink>
  </div>
</template>

<script setup lang="ts">
import { RouterLink } from 'vue-router'
</script>
