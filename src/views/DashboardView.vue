<script setup>
import Panel from 'primevue/panel'
import Tag from 'primevue/tag'
import Divider from 'primevue/divider'
import Card from 'primevue/card'
import Button from 'primevue/button'
import { useRouter } from 'vue-router'

const router = useRouter()
</script>

<template>
  <div class="page-view">
    <h1 class="page-view__title">Dashboard</h1>

    <div class="page-view__grid">
      <Panel header="Overview" toggleable class="page-view__panel">
        <p class="page-view__text">
          Sample admin shell: top navigation uses
          <Tag value="Menubar" severity="info" class="page-view__tag" />
          with Vue Router for each section.
        </p>
        <Divider />
        <p class="page-view__text">
          Open <strong>Users</strong> from the menu to try the sample form, or explore Reports and Settings.
        </p>
      </Panel>

      <Card>
        <template #title>Quick links</template>
        <template #content>
          <div class="page-view__actions">
            <Button label="Users" icon="pi pi-users" @click="router.push({ name: 'users' })" />
            <Button
              label="Reports"
              icon="pi pi-chart-bar"
              severity="secondary"
              outlined
              @click="router.push({ name: 'reports' })"
            />
            <Button
              label="Settings"
              icon="pi pi-cog"
              severity="secondary"
              outlined
              @click="router.push({ name: 'settings' })"
            />
          </div>
        </template>
      </Card>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.page-view {
  &__title {
    margin: 0 0 1.25rem;
    font-size: 1.5rem;
    font-weight: 600;
    letter-spacing: -0.02em;
  }

  &__grid {
    display: grid;
    gap: 1.5rem;

    @media (min-width: 900px) {
      grid-template-columns: 1.1fr 0.9fr;
      align-items: start;
    }
  }

  &__text {
    margin: 0;
    font-size: 0.9375rem;
    color: var(--p-text-muted-color, #52525b);
    line-height: 1.55;
  }

  &__tag {
    vertical-align: middle;
    margin: 0 0.25rem;
  }

  &__actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
  }
}
</style>
