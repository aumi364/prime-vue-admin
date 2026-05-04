<script setup>
import { ref } from 'vue'
import { RouterLink, useRouter } from 'vue-router'
import Menubar from 'primevue/menubar'
import Button from 'primevue/button'

const router = useRouter()

const menuItems = ref([
  {
    label: 'Dashboard',
    icon: 'pi pi-home',
    command: () => router.push({ name: 'dashboard' }),
  },
  {
    label: 'Users',
    icon: 'pi pi-users',
    items: [
      {
        label: 'All users',
        icon: 'pi pi-list',
        command: () => router.push({ name: 'users' }),
      },
      {
        label: 'Roles',
        icon: 'pi pi-shield',
        command: () => router.push({ name: 'roles' }),
      },
    ],
  },
  {
    label: 'Reports',
    icon: 'pi pi-chart-bar',
    command: () => router.push({ name: 'reports' }),
  },
  {
    label: 'Settings',
    icon: 'pi pi-cog',
    command: () => router.push({ name: 'settings' }),
  },
])
</script>

<template>
  <div class="app-layout">
    <Menubar :model="menuItems" class="app-layout__menubar">
      <template #start>
        <RouterLink :to="{ name: 'dashboard' }" class="app-layout__brand">Admin</RouterLink>
      </template>
      <template #end>
        <div class="app-layout__toolbar-end">
          <Button icon="pi pi-bell" severity="secondary" text rounded aria-label="Notifications" />
          <Button icon="pi pi-user" severity="secondary" text rounded aria-label="Account" />
        </div>
      </template>
    </Menubar>

    <main class="app-layout__main">
      <slot />
    </main>

    <footer class="app-layout__footer">PrimeVue · sample layout</footer>
  </div>
</template>

<style lang="scss" scoped>
$footer-bg: var(--p-surface-0, #fff);
$border: var(--p-content-border-color, #e4e4e7);

.app-layout {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.app-layout__menubar {
  border-radius: 0;
  border-left: none;
  border-right: none;
  border-top: none;
}

.app-layout__toolbar-end {
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

.app-layout__brand {
  font-weight: 700;
  font-size: 1.125rem;
  letter-spacing: -0.02em;
  padding: 0 0.75rem;
  color: var(--p-primary-color);
  text-decoration: none;

  &:hover {
    text-decoration: underline;
  }
}

.app-layout__main {
  flex: 1;
  padding: 1.25rem 1rem 2rem;
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
}

.app-layout__footer {
  margin-top: auto;
  padding: 0.75rem 1rem;
  font-size: 0.8125rem;
  color: var(--p-text-muted-color, #71717a);
  text-align: center;
  border-top: 1px solid $border;
  background: $footer-bg;
}
</style>
