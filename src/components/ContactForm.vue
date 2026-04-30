<!--
React equivalent: useState for form fields + controlled inputs (onChange) + derived validity
-->

<script setup lang="ts">
import { computed, reactive, ref } from 'vue'

type ContactFormState = {
  name: string
  email: string
  message: string
}

type ContactFormErrors = {
  name: string | null
  email: string | null
  message: string | null
}

type ContactFormTouched = {
  name: boolean
  email: boolean
  message: boolean
}

const formState = reactive<ContactFormState>({
  name: '',
  email: '',
  message: '',
})

const touchedFields = reactive<ContactFormTouched>({
  name: false,
  email: false,
  message: false,
})

const fieldErrors = reactive<ContactFormErrors>({
  name: null,
  email: null,
  message: null,
})

const successMessage = ref<string | null>(null)

function validateName(name: string): string | null {
  if (name.trim().length === 0) return 'Name is required.'
  return null
}

function validateEmail(email: string): string | null {
  const trimmedEmail = email.trim()
  if (trimmedEmail.length === 0) return 'Email is required.'
  if (!trimmedEmail.includes('@')) return 'Email must contain "@".'
  return null
}

function validateMessage(message: string): string | null {
  const trimmedMessage = message.trim()
  if (trimmedMessage.length === 0) return 'Message is required.'
  if (trimmedMessage.length < 10) return 'Message must be at least 10 characters.'
  return null
}

function validateField(fieldName: keyof ContactFormState): void {
  if (fieldName === 'name') fieldErrors.name = validateName(formState.name)
  if (fieldName === 'email') fieldErrors.email = validateEmail(formState.email)
  if (fieldName === 'message') fieldErrors.message = validateMessage(formState.message)
}

function markFieldTouched(fieldName: keyof ContactFormTouched): void {
  touchedFields[fieldName] = true
  validateField(fieldName)
}

function validateAllFields(): void {
  validateField('name')
  validateField('email')
  validateField('message')
}

const isFormValid = computed(() => {
  return (
    validateName(formState.name) === null &&
    validateEmail(formState.email) === null &&
    validateMessage(formState.message) === null
  )
})

function resetForm(): void {
  formState.name = ''
  formState.email = ''
  formState.message = ''

  touchedFields.name = false
  touchedFields.email = false
  touchedFields.message = false

  fieldErrors.name = null
  fieldErrors.email = null
  fieldErrors.message = null
}

function handleSubmit(): void {
  successMessage.value = null

  touchedFields.name = true
  touchedFields.email = true
  touchedFields.message = true

  validateAllFields()
  if (!isFormValid.value) return

  successMessage.value = 'Thanks! Your message was sent.'
  resetForm()
}
</script>

<template>
  <form class="contact-form" @submit.prevent="handleSubmit">
    <fieldset class="fieldset">
      <legend class="legend">Contact</legend>

      <label class="field">
        <span class="label">Name</span>
        <input
          v-model="formState.name"
          class="input"
          type="text"
          name="name"
          autocomplete="name"
          @blur="markFieldTouched('name')"
        />
        <p v-if="touchedFields.name && fieldErrors.name" class="error">
          {{ fieldErrors.name }}
        </p>
      </label>

      <label class="field">
        <span class="label">Email</span>
        <input
          v-model="formState.email"
          class="input"
          type="email"
          name="email"
          autocomplete="email"
          inputmode="email"
          @blur="markFieldTouched('email')"
        />
        <p v-if="touchedFields.email && fieldErrors.email" class="error">
          {{ fieldErrors.email }}
        </p>
      </label>

      <label class="field">
        <span class="label">Message</span>
        <textarea
          v-model="formState.message"
          class="textarea"
          name="message"
          rows="5"
          @blur="markFieldTouched('message')"
        />
        <p v-if="touchedFields.message && fieldErrors.message" class="error">
          {{ fieldErrors.message }}
        </p>
      </label>

      <button class="button" type="submit" :disabled="!isFormValid">
        Send
      </button>

      <p v-if="successMessage" class="success" role="status">
        {{ successMessage }}
      </p>
    </fieldset>
  </form>
</template>

<style scoped>
.contact-form {
  display: grid;
}

.fieldset {
  display: grid;
  gap: 14px;
  border: 1px solid color-mix(in oklab, currentColor 14%, transparent);
  border-radius: 14px;
  padding: 14px;
}

.legend {
  font-weight: 700;
  padding: 0 6px;
}

.field {
  display: grid;
  gap: 6px;
}

.label {
  font-size: 12px;
  font-weight: 600;
  opacity: 0.8;
}

.input,
.textarea {
  border: 1px solid color-mix(in oklab, currentColor 16%, transparent);
  border-radius: 10px;
  padding: 10px 12px;
  background: color-mix(in oklab, currentColor 4%, transparent);
}

.input:focus,
.textarea:focus {
  outline: 2px solid color-mix(in oklab, currentColor 20%, transparent);
  outline-offset: 2px;
}

.error {
  margin: 0;
  color: color-mix(in oklab, red 70%, currentColor);
  font-size: 12px;
}

.button {
  justify-self: start;
  border: 1px solid color-mix(in oklab, currentColor 18%, transparent);
  border-radius: 999px;
  padding: 10px 14px;
  background: color-mix(in oklab, currentColor 8%, transparent);
  cursor: pointer;
}

.button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.success {
  margin: 0;
  color: color-mix(in oklab, green 60%, currentColor);
  font-size: 12px;
}
</style>
