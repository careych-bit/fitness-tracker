<script setup lang="ts">
import { signInWithEmailAndPassword, signOut } from 'firebase/auth'
import { ref } from 'vue'
import { useRouter } from 'vue-router'

import { auth } from '../firebase'

const email = ref('')
const password = ref('')
const errorMessage = ref('')
const isLoading = ref(false)

const router = useRouter()

async function login() {
  if (isLoading.value) {
    return
  }

  errorMessage.value = ''
  isLoading.value = true

  try {
    const cred = await signInWithEmailAndPassword(auth, email.value, password.value)

    if (!cred.user.emailVerified) {
      await signOut(auth)
      errorMessage.value = 'Please verify your email before logging in.'
      return
    }

    const redirect =
      typeof router.currentRoute.value.query.redirect === 'string'
        ? router.currentRoute.value.query.redirect
        : '/home'

    await router.push(redirect)
  } catch (error) {
    console.error('Login failed:', error)
    errorMessage.value = 'Unable to log in. Check your email and password and try again.'
  } finally {
    isLoading.value = false
  }
}
</script>

<template>
  <div class="parent-of-login">
    <div class="login-card"> 
      <div class="login-title">
        <h1>Login</h1>
      </div>

      <div class="email-input">
        <label>Email: </label>
        <input v-model="email" type="email" placeholder="Email" />
      </div>

      <div class="password-input">
        <label>Password: </label>
        <input v-model="password" type="password" placeholder="Password" @keypress.enter="login"/>
      </div>

      <button class="login-button" type="button" :disabled="isLoading" @click="login">
        {{ isLoading ? 'Logging in...' : 'Login' }}
      </button>

      <div class="log-err-message">
        <p v-if="errorMessage">
          {{ errorMessage }}
        </p>
      </div>

      <p class="log-message">Don't have an account? <router-link to="/register">Register here</router-link>.</p>

    </div>
  </div>
</template>

<style scoped>
.parent-of-login {
  display: flex;
  align-items: center;
  justify-content: center;
  background: white;
  height: 100vh;
}

.login-card {
  background: #e1e8e3;
  border-radius: 12px;
  padding: 28px;
  font-family: Arial, sans-serif;
  color: #263d32;
  width: 40%;
  min-width: 200px;
}

.login-title {
  width: 100%;
}

.login-title h1 {
  display: grid;
  justify-content: center;
}

input, label {
  margin: 10px
}

.login-button {
  margin: 10px;
  background-color: #263d32;
  color: #e1e8e3;
  border-radius: 7px;
  font-weight: 600;
  cursor: pointer;
  border: None;
  padding: 5px;
  min-width: 75px;
}

.log-err-message {
  width: 100%;
  display: grid;
  justify-content: center;
  color: red;
}

.log-message {
  margin-left: 10px;
  margin-right: 10px;
}

</style>