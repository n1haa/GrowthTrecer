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
            <span class="navigation-item navigation-item--active" aria-current="page">
              Обзор
            </span>
          </li>
          <li><span class="navigation-item">Проекты</span></li>
          <li><span class="navigation-item">Гипотезы</span></li>
          <li><span class="navigation-item">Эксперименты</span></li>
        </ul>
      </nav>
    </aside>

    <main id="overview" class="workspace">
      <header class="workspace-header">
        <p class="workspace-header__eyebrow">Обзор</p>
        <h1>Рабочее пространство</h1>
        <p class="workspace-header__description">
          Управляйте маркетинговыми гипотезами и экспериментами в одном месте
        </p>
      </header>

      <section class="setup-state" aria-labelledby="setup-state-title">
        <span class="setup-state__marker" aria-hidden="true"></span>
        <div>
          <h2 id="setup-state-title">Рабочее пространство пока не настроено</h2>
          <p>
            После настройки здесь появится информация о проектах, гипотезах и экспериментах.
          </p>
        </div>
      </section>
    </main>
  </div>
</template>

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

.workspace-header {
  max-width: 52rem;
}

.workspace-header__eyebrow {
  margin: 0 0 var(--space-2);
  color: var(--color-accent);
  font-size: var(--font-size-xs);
  font-weight: var(--font-weight-bold);
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

h1 {
  margin: 0;
  color: var(--color-text-primary);
  font-size: var(--font-size-display);
  font-weight: var(--font-weight-bold);
  letter-spacing: -0.04em;
  line-height: var(--line-height-tight);
}

.workspace-header__description {
  max-width: 42rem;
  margin: var(--space-4) 0 0;
  color: var(--color-text-secondary);
  font-size: var(--font-size-base);
  line-height: var(--line-height-body);
}

.setup-state {
  display: flex;
  max-width: 52rem;
  align-items: flex-start;
  gap: var(--space-4);
  margin-top: var(--space-12);
  padding: var(--space-6);
  border: var(--border-default);
  border-radius: var(--radius-lg);
  background: var(--color-surface);
}

.setup-state__marker {
  width: 0.625rem;
  height: 0.625rem;
  flex: 0 0 auto;
  margin-top: 0.375rem;
  border-radius: var(--radius-full);
  background: var(--color-accent-subtle);
  outline: 1px solid var(--color-border);
}

.setup-state h2 {
  margin: 0;
  color: var(--color-text-primary);
  font-size: var(--font-size-base);
  font-weight: var(--font-weight-bold);
  line-height: var(--line-height-tight);
}

.setup-state p {
  margin: var(--space-2) 0 0;
  color: var(--color-text-secondary);
  font-size: var(--font-size-sm);
  line-height: var(--line-height-body);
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

  .setup-state {
    gap: var(--space-3);
    margin-top: var(--space-8);
    padding: var(--space-4);
  }
}
</style>
