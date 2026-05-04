<script setup>
import { reactive, ref } from 'vue'
import Card from 'primevue/card'
import Fluid from 'primevue/fluid'
import FloatLabel from 'primevue/floatlabel'
import InputText from 'primevue/inputtext'
import Password from 'primevue/password'
import Textarea from 'primevue/textarea'
import Select from 'primevue/select'
import Checkbox from 'primevue/checkbox'
import Button from 'primevue/button'
import Divider from 'primevue/divider'
import Message from 'primevue/message'

const form = reactive({
  name: '',
  email: '',
  password: '',
  role: null,
  notes: '',
  active: false,
})

const roles = [
  { label: 'Administrator', value: 'admin' },
  { label: 'Editor', value: 'editor' },
  { label: 'Viewer', value: 'viewer' },
]

const submitted = ref(false)

function handleSubmit() {
  submitted.value = true
}

function handleReset() {
  submitted.value = false
  form.name = ''
  form.email = ''
  form.password = ''
  form.role = null
  form.notes = ''
  form.active = false
}
</script>

<template>
  <Card class="user-form-card">
    <template #title>User details</template>
    <template #subtitle>Float labels, select, checkbox, and actions</template>
    <template #content>
      <Message
        v-if="submitted"
        severity="success"
        :closable="false"
        class="user-form-card__message"
      >
        Form submitted (demo only — no API).
      </Message>

      <form class="user-form" @submit.prevent="handleSubmit">
        <Fluid>
          <div class="user-form__row">
            <FloatLabel>
              <InputText id="user-name" v-model="form.name" autocomplete="name" />
              <label for="user-name">Full name</label>
            </FloatLabel>
          </div>

          <div class="user-form__row">
            <FloatLabel>
              <InputText id="user-email" v-model="form.email" type="email" autocomplete="email" />
              <label for="user-email">Email</label>
            </FloatLabel>
          </div>

          <div class="user-form__row">
            <FloatLabel>
              <Password
                input-id="user-password"
                v-model="form.password"
                :feedback="false"
                toggle-mask
              />
              <label for="user-password">Password</label>
            </FloatLabel>
          </div>

          <Divider align="left" type="solid">Access</Divider>

          <div class="user-form__row">
            <FloatLabel>
              <Select
                input-id="user-role"
                v-model="form.role"
                :options="roles"
                option-label="label"
                option-value="value"
                placeholder="Choose a role"
              />
              <label for="user-role">Role</label>
            </FloatLabel>
          </div>

          <div class="user-form__row">
            <FloatLabel>
              <Textarea id="user-notes" v-model="form.notes" rows="4" class="user-form__textarea" />
              <label for="user-notes">Notes</label>
            </FloatLabel>
          </div>

          <div class="user-form__row user-form__row--inline">
            <Checkbox v-model="form.active" input-id="user-active" binary />
            <label for="user-active" class="user-form__checkbox-label">Account active</label>
          </div>
        </Fluid>

        <div class="user-form__actions">
          <Button type="submit" label="Save user" icon="pi pi-save" />
          <Button type="button" label="Reset" severity="secondary" outlined @click="handleReset" />
        </div>
      </form>
    </template>
  </Card>
</template>

<style lang="scss" scoped>
$user-form-gap: 1.25rem;

.user-form-card {
  &__message {
    margin-bottom: 1rem;
  }
}

.user-form {
  display: flex;
  flex-direction: column;
  gap: 0;

  &__row {
    margin-bottom: $user-form-gap;

    &--inline {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      margin-bottom: 0.5rem;
    }
  }

  &__textarea {
    width: 100%;
    min-height: 6rem;
    resize: vertical;
  }

  &__checkbox-label {
    font-size: 0.9375rem;
    cursor: pointer;
    user-select: none;
  }

  &__actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
    margin-top: 1.5rem;
    padding-top: 1rem;
    border-top: 1px solid var(--p-content-border-color, #e4e4e7);
  }
}
</style>
