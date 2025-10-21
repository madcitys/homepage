<template>
  <div class="min-vh-100 d-flex align-items-center justify-content-center bg-pink-50">
    <div class="card shadow-sm border-0 rounded-4 p-4" style="max-width: 360px; background-color: #fff8fb;">
      <div class="text-center mb-3">
        <div class="mb-2 text-pink-400 fs-2">🌷</div>
        <h1 class="h5 fw-semibold text-pink-500">Welcome Back!</h1>
        <p class="text-muted small mb-0">Sign in to your cozy space ✨</p>
      </div>

      <form @submit.prevent="onSubmit">
        <div class="mb-3">
          <label class="form-label text-pink-500 fw-medium">Username</label>
          <input
            v-model.trim="username"
            type="text"
            class="form-control border-0 shadow-sm"
            style="background-color: #fff0f5;"
            placeholder="kminchelle"
            required
          />
        </div>

        <div class="mb-3">
          <label class="form-label text-pink-500 fw-medium">Password</label>
          <input
            v-model.trim="password"
            type="password"
            class="form-control border-0 shadow-sm"
            style="background-color: #fff0f5;"
            placeholder="0lelplR"
            required
          />
        </div>

        <button
          class="btn w-100 text-white fw-semibold shadow-sm"
          :disabled="loading"
          style="background-color: #ff85b3; border-radius: 9999px;"
        >
          <span v-if="loading" class="spinner-border spinner-border-sm me-2"></span>
          Login 💌
        </button>

        <p v-if="error" class="text-danger mt-3 small text-center">{{ error }}</p>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { useAuthStore } from '@/stores/auth'
import { http } from '@/api/http'

const username = ref('')
const password = ref('')
const loading = ref(false)
const error = ref('')
const auth = useAuthStore()
const router = useRouter()
const route = useRoute()

async function onSubmit() {
  error.value = ''
  loading.value = true
  try {
    const { data } = await http.post('/auth/login', {
      username: username.value,
      password: password.value,
    })
    const user = {
      id: data.id,
      username: data.username,
      email: data.email,
      name: [data.firstName, data.lastName].filter(Boolean).join(' '),
    }
    auth.setAuth({ token: data.token, user })
    router.push(route.query.redirect || '/dashboard')
  } catch (e) {
    error.value = 'Invalid credentials or server error 💔'
  } finally {
    loading.value = false
  }
}
</script>
