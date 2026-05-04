<script setup>
import SampleUserForm from '@/components/forms/SampleUserForm.vue'
</script>

<template>
  <div class="page-view">
    <h1 class="page-view__title">Users</h1>
    <p class="page-view__lead">Create or edit a user (demo form only).</p>
    <SampleUserForm />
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
