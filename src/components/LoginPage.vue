<template>
  <div class="login-container">
    <h2>Login</h2>
    <form @submit.prevent="handleLogin">
      <div>
        <label for="username">Username</label>
        <input id="username" v-model="username" type="text" required />
      </div>
      <div>
        <label for="password">Password</label>
        <input id="password" v-model="password" type="password" required />
      </div>
      <button type="submit">Login</button>
      <p v-if="error" class="error">{{ error }}</p>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const username = ref('');
const password = ref('');
const error = ref('');

function handleLogin() {
  if (!username.value || !password.value) {
    error.value = 'Please enter both username and password.';
    return;
  }
  // Simulate login
  if (username.value === 'admin' && password.value === 'admin') {
    error.value = '';
    alert('Login successful!');
  } else {
    error.value = 'Invalid credentials.';
  }
}
</script>

<style scoped>
.login-container {
  max-width: 400px;
  margin: 50px auto;
  padding: 2rem;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  background: #fff !important;
  box-shadow: 0 2px 8px rgba(0,0,0,0.04);
}
.error {
  color: red;
  margin-top: 1rem;
}
</style>
