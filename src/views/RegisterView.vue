<script setup lang="ts">
import { FirebaseError } from 'firebase/app'
import { createUserWithEmailAndPassword, sendEmailVerification, signOut } from 'firebase/auth'
import { ref } from 'vue'

import { auth } from '../firebase'

const email = ref('')
const password = ref('')
const errorMessage = ref('')
const successMessage = ref('')
const isLoading = ref(false)
const confirmPassword = ref('')

async function register() {
  if (isLoading.value) {
    return
  }

  errorMessage.value = ''
  successMessage.value = ''

  if (!email.value.trim()) {
    errorMessage.value = 'Please enter an email address.'
    return
  }

  if (password.value.length < 6) {
    errorMessage.value = 'Password must be at least 6 characters.'
    return
  }

  if (password.value !== confirmPassword.value) {
    errorMessage.value = 'Passwords do not match.'
    return
  }

  isLoading.value = true

  try {
    const cred = await createUserWithEmailAndPassword(auth, email.value, password.value)

    await sendEmailVerification(cred.user)
    await signOut(auth)

    successMessage.value =
      'Account created. Check your email for a verification link before logging in.'

    email.value = ''
    password.value = ''
    confirmPassword.value = ''
  } catch (error) {
    console.error('Registration failed:', error)

    if (error instanceof FirebaseError) {
      switch (error.code) {
        case 'auth/email-already-in-use':
          errorMessage.value = 'An account already exists with this email address.'
          break

        case 'auth/weak-password':
          errorMessage.value = 'Your password does not meet the required security requirements.'
          break

        case 'auth/invalid-email':
          errorMessage.value = 'Please enter a valid email address.'
          break

        case 'auth/network-request-failed':
          errorMessage.value = 'Unable to connect. Check your internet connection and try again.'
          break

        case 'auth/too-many-requests':
          errorMessage.value = 'Too many attempts. Please try again later.'
          break

        default:
          errorMessage.value = 'Unable to create your account. Please try again.'
      }
    } else {
      errorMessage.value = 'Unable to create your account. Please try again.'
    }
  } finally {
    isLoading.value = false
  }
}

</script>

<template>
  <div class="parent-of-regcard">
    <div class="reg-card">
      <div class="reg-title">
        <h1>Register</h1>
      </div>

      <div class="reg-inputs">
        <label>Email: </label>

        <input class="email-input" v-model="email" type="email" placeholder="Email" />

        <div class="password-input">
          <label>Passsword: </label>

          <input class="pass-input" v-model="password" type="password" placeholder="Password" />

          <input class="pass-input" v-model="confirmPassword" type="password" placeholder="Confirm Password" @keypress.enter="register" />

          <button class="reg-button" type="button" :disabled="isLoading" @click="register">
            {{ isLoading ? 'Creating account...' : 'Register' }}
          </button>
        </div>

      </div>

      <div class="reg-err-message">
        <p v-if="errorMessage">
          {{ errorMessage }}
        </p>

        <p v-if="successMessage">
          {{ successMessage }}
        </p>
      </div>
      
      <div class="reg-message">
        <p>After registering, please check your email for a verification link before logging in.</p>
        <p>Already have an account? <router-link to="/login">Login here</router-link>.</p>
      </div>
      </div>
  </div>
</template>

<style scoped>

.parent-of-regcard {
  display: flex;
  align-items: center;
  justify-content: center;
  background: white;
  height: 100vh;
  margin: 22px;
}

.reg-card {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: start;
  background: #e1e8e3;
  border-radius: 12px;
  padding: 28px;
  font-family: Arial, sans-serif;
  color: #263d32;
}

.reg-title {
  width: 100%;
}

.reg-title h1 {
  display: grid;
  justify-content: center;
}

input, label {
  margin: 10px
}

.reg-button {
  margin: 10px;
  background-color: #263d32;
  color: #e1e8e3;
  border-radius: 7px;
  font-weight: 600;
  cursor: pointer;
  border: None;
  padding: 5px;
  width: 75px;
}

.reg-err-message {
  width: 100%;
  display: grid;
  justify-content: center;
}

.reg-err-message > :first-child {
  color: red;
}

.reg-err-message > :nth-child(2) {
  color: green;
}

.reg-message {
  margin-left: 10px;
  margin-right: 10px;
}


</style>