<template>
  <div class="application-shell">
    <aside class="sidebar" aria-label="Боковая панель">
      <div class="brand">
        <span class="brand__mark" aria-hidden="true"></span>
        <span class="brand__name">Growth Tracker</span>
      </div>

      <nav class="primary-navigation" aria-label="Основная навигация">
        <ul class="primary-navigation__list">
          <li>
            <RouterLink
              to="/overview"
              class="navigation-item"
              active-class="navigation-item--active"
            >
              Обзор
            </RouterLink>
          </li>
          <li>
            <RouterLink
              to="/projects"
              class="navigation-item"
              active-class="navigation-item--active"
            >
              Проекты
            </RouterLink>
          </li>
          <li>
            <RouterLink
              to="/hypotheses"
              class="navigation-item"
              active-class="navigation-item--active"
            >
              Гипотезы
            </RouterLink>
          </li>
          <li>
            <RouterLink
              to="/experiments"
              class="navigation-item"
              active-class="navigation-item--active"
            >
              Эксперименты
            </RouterLink>
          </li>
        </ul>
      </nav>
    </aside>

    <main class="workspace">
      <RouterView />
    </main>
  </div>
</template>

<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
</script>

<style scoped>
.application-shell {
  display: grid;
  grid-template-columns: 16rem minmax(0, 1fr);
  min-height: 100vh;
  min-height: 100svh;
  background: var(--color-app-background);
}

.sidebar {
  padding: var(--space-6) var(--space-4);
  border-right: var(--border-default);
  background: var(--color-surface);
}

.brand {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: 0 var(--space-2);
}

.brand__mark {
  width: 0.625rem;
  height: 0.625rem;
  flex: 0 0 auto;
  border-radius: var(--radius-full);
  background: var(--color-accent);
}

.brand__name {
  color: var(--color-text-primary);
  font-size: var(--font-size-base);
  font-weight: var(--font-weight-bold);
  letter-spacing: -0.02em;
}

.primary-navigation {
  margin-top: var(--space-8);
}

.primary-navigation__list {
  display: grid;
  gap: var(--space-1);
  margin: 0;
  padding: 0;
  list-style: none;
}

.navigation-item {
  display: flex;
  min-height: 2.75rem;
  align-items: center;
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-md);
  color: var(--color-text-secondary);
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-medium);
  text-decoration: none;
}

.navigation-item:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}

.navigation-item--active {
  background: var(--color-accent-subtle);
  color: var(--color-accent);
  font-weight: var(--font-weight-bold);
}

.workspace {
  min-width: 0;
  padding: clamp(var(--space-8), 5vw, var(--space-12));
}

@media (max-width: 48rem) {
  .application-shell {
    grid-template-columns: 13rem minmax(0, 1fr);
  }

  .sidebar {
    padding-inline: var(--space-3);
  }

  .workspace {
    padding: var(--space-8) var(--space-6);
  }
}

@media (max-width: 40rem) {
  .application-shell {
    grid-template-columns: minmax(0, 1fr);
    grid-template-rows: auto minmax(0, 1fr);
  }

  .sidebar {
    padding: var(--space-4);
    border-right: 0;
    border-bottom: var(--border-default);
  }

  .brand {
    margin-bottom: var(--space-4);
  }

  .primary-navigation {
    margin-top: 0;
  }

  .primary-navigation__list {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .navigation-item {
    min-height: 2.5rem;
    padding-inline: var(--space-2);
  }

  .workspace {
    padding: var(--space-8) var(--space-4);
  }
}
</style>
