<template>
  <div class="min-h-screen flex flex-col items-center justify-center bg-pink-50 text-gray-700">
    <div class="bg-white/80 backdrop-blur-md shadow-lg rounded-2xl p-8 text-center w-80 border border-pink-200">
      <h1 class="text-3xl font-semibold text-pink-500 mb-2">
        🌸 Welcome Home 🌸
      </h1>
      <p class="text-sm mb-4">
        You’ve arrived at your cozy little corner 💕
      </p>

      <button
        class="px-5 py-2 rounded-full bg-pink-400 text-white font-medium shadow-md hover:bg-pink-500 transition"
      >
        Let’s Go ✨
      </button>
    </div>

    <footer class="mt-6 text-xs text-pink-400">
      made with ♡ just for you
    </footer>
  </div>
</template>

<script>
export default {
  name: "HomePage",
}
</script>
