<script setup>
import Panel from 'primevue/panel'
import Message from 'primevue/message'
import ProgressBar from 'primevue/progressbar'
import Divider from 'primevue/divider'
</script>

<template>
  <div class="page-view">
    <h1 class="page-view__title">Reports</h1>
    <p class="page-view__lead">Placeholder metrics for a reports area.</p>

    <Panel header="This month" class="page-view__panel">
      <Message severity="info" :closable="false" class="page-view__message">
        Connect your analytics API here; numbers below are static.
      </Message>

      <div class="page-view__metric">
        <span class="page-view__metric-label">Pipeline coverage</span>
        <ProgressBar :value="72" />
      </div>

      <Divider />

      <div class="page-view__metric">
        <span class="page-view__metric-label">On-time delivery</span>
        <ProgressBar :value="91" />
      </div>
    </Panel>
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

  &__message {
    margin-bottom: 1.25rem;
  }

  &__metric {
    margin-bottom: 1rem;

    &:last-child {
      margin-bottom: 0;
    }
  }

  &__metric-label {
    display: block;
    font-size: 0.875rem;
    margin-bottom: 0.5rem;
    color: var(--p-text-muted-color, #52525b);
  }
}
</style>
