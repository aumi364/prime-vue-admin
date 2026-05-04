<script setup>
import { ref } from 'vue'
import Card from 'primevue/card'
import DataTable from 'primevue/datatable'
import Column from 'primevue/column'
import Tag from 'primevue/tag'

const roles = ref([
  { name: 'Administrator', key: 'admin', users: 3 },
  { name: 'Editor', key: 'editor', users: 12 },
  { name: 'Viewer', key: 'viewer', users: 48 },
])
</script>

<template>
  <div class="page-view">
    <h1 class="page-view__title">Roles</h1>
    <p class="page-view__lead">Static sample data for a roles table.</p>

    <Card>
      <template #title>Role directory</template>
      <template #content>
        <DataTable :value="roles" striped-rows table-style="min-width: 20rem">
          <Column field="name" header="Role" />
          <Column field="key" header="Key">
            <template #body="slotProps">
              <Tag :value="slotProps.data.key" severity="secondary" />
            </template>
          </Column>
          <Column field="users" header="Users" />
        </DataTable>
      </template>
    </Card>
  </div>
</template>

<style lang="scss" scoped>
.page-view {
  &__title {
    margin: 0 0 0.5rem;
    font-size: 1.5rem;
    font-weight: 600;
    letter-spacing: -0.02em;
  }

  &__lead {
    margin: 0 0 1.25rem;
    font-size: 0.9375rem;
    color: var(--p-text-muted-color, #52525b);
  }
}
</style>
