<script setup>
import { reactive } from 'vue'
import Card from 'primevue/card'
import Fluid from 'primevue/fluid'
import FloatLabel from 'primevue/floatlabel'
import InputText from 'primevue/inputtext'
import ToggleSwitch from 'primevue/toggleswitch'
import Button from 'primevue/button'
import Divider from 'primevue/divider'

const settings = reactive({
  siteName: 'Admin panel',
  emailNotifications: true,
  maintenanceMode: false,
})

function saveSettings() {
  // demo only
}
</script>

<template>
  <div class="page-view">
    <h1 class="page-view__title">Settings</h1>
    <p class="page-view__lead">Application preferences (local state only).</p>

    <Card>
      <template #title>General</template>
      <template #content>
        <form @submit.prevent="saveSettings">
          <Fluid>
            <div class="page-view__field">
              <FloatLabel>
                <InputText id="settings-site" v-model="settings.siteName" />
                <label for="settings-site">Site name</label>
              </FloatLabel>
            </div>

            <Divider />

            <div class="page-view__switch">
              <ToggleSwitch
                v-model="settings.emailNotifications"
                input-id="settings-email"
              />
              <label for="settings-email" class="page-view__switch-label">Email notifications</label>
            </div>

            <div class="page-view__switch">
              <ToggleSwitch v-model="settings.maintenanceMode" input-id="settings-maint" />
              <label for="settings-maint" class="page-view__switch-label">Maintenance mode</label>
            </div>
          </Fluid>

          <div class="page-view__footer">
            <Button type="submit" label="Save settings" icon="pi pi-save" />
          </div>
        </form>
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

  &__field {
    margin-bottom: 1rem;
  }

  &__switch {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    margin-bottom: 1rem;
  }

  &__switch-label {
    font-size: 0.9375rem;
    cursor: pointer;
    user-select: none;
  }

  &__footer {
    margin-top: 1.5rem;
    padding-top: 1rem;
    border-top: 1px solid var(--p-content-border-color, #e4e4e7);
  }
}
</style>
