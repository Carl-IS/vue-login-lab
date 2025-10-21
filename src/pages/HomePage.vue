<template>
  <div
    class="d-flex justify-content-center align-items-center text-center text-light"
    style="min-height: 100vh; background: linear-gradient(135deg, #0d6efd, #6610f2);"
  >
    <div
      class="p-5 rounded-4 shadow-lg bg-glass"
      style="max-width: 600px; backdrop-filter: blur(12px); border: 1px solid rgba(255, 255, 255, 0.15);"
    >
      <img
        src="@/assets/vue.svg"
        alt="Vue Logo"
        class="mb-4 vue-logo"
      />
      <h1 class="display-6 fw-bold text-white mb-3 animate-title">
        Welcome to <span class="text-success">Vue.js</span>
      </h1>
      <p class="mb-0 text-light fs-5">
        A simple yet elegant Vue.js landing page, built to inspire your next creation.
        <br />
        <span class="fst-italic text-warning">Created by yours truly, Carl Louie S. Tiu 💫</span>
      </p>
    </div>
  </div>
</template>

<script>
export default {
  name: "Home",
};
</script>

<style scoped>
.bg-glass {
  background: rgba(255, 255, 255, 0.1);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.25);
  border-radius: 1rem;
}

.vue-logo {
  width: 120px;
  height: 120px;
  animation: float 4s ease-in-out infinite;
}

@keyframes float {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-10px);
  }
}

.animate-title {
  background: linear-gradient(90deg, #fff, #00ff95, #fff);
  background-size: 300%;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  animation: shimmer 5s infinite linear;
}

@keyframes shimmer {
  0% {
    background-position: 0% 50%;
  }
  100% {
    background-position: 100% 50%;
  }
}

p {
  text-shadow: 0 1px 3px rgba(0, 0, 0, 0.3);
}
</style>