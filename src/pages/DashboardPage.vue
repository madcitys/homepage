<template>
  <div class="dashboard p-4">
    <div class="text-center mb-4">
      <h2 class="fw-bold text-gradient">Welcome Back 🌸</h2>
      <p class="text-muted small">Here’s your little happy space!</p>
    </div>

    <div v-if="me" class="card border-0 shadow-sm rounded-4 cute-card mx-auto">
      <div class="card-body text-center">
        <img
          src="https://i.pinimg.com/564x/32/87/3a/32873a8c7fbb812d702e4749b8a3e84b.jpg"
          alt="profile"
          class="rounded-circle mb-3 border"
          width="80"
          height="80"
        />
        <h5 class="fw-semibold text-pink mb-1">
          Hello, {{ me.firstName }} {{ me.lastName }} 🌷
        </h5>
        <p class="text-muted mb-2">@{{ me.username }}</p>
        <p class="small text-secondary">📧 {{ me.email }}</p>

        <button class="btn btn-pink w-50 mt-2">Go to your tasks 💼</button>
      </div>
    </div>

    <div v-else class="text-center mt-4">
      <p class="text-muted">Loading your info... ☁️</p>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { http } from '@/api/http'

const me = ref(null)

onMounted(async () => {
  try {
    const { data } = await http.get('/auth/me')
    me.value = data
  } catch {
    me.value = null
  }
})
</script>

<style scoped>
.dashboard {
  background-color: #fff6fa;
  border-radius: 1rem;
  min-height: 80vh;
}
.text-gradient {
  background: linear-gradient(90deg, #ff8ac9, #ffc4e1);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
.text-pink {
  color: #ff6fb5;
}
.btn-pink {
  background-color: #ffb6da;
  border: none;
  color: white;
  transition: 0.2s;
}
.btn-pink:hover {
  background-color: #ff95ca;
}
.cute-card {
  max-width: 400px;
  background-color: #fff;
}
</style>
