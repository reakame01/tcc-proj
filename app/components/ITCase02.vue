<template>
  <div class="d-flex justify-center align-center" style="min-height: 60vh;">
    <v-card class="pa-6" elevation="3" max-width="500px">
      <v-card-title class="text-h4 mb-6 text-center">
        IT Case 02 - Login
      </v-card-title>
      
      <v-card-text>
        <v-form ref="loginForm" v-model="loginValid">
          <!-- Username Field -->
          <v-text-field
            v-model="loginData.username"
            label="Username"
            variant="outlined"
            prepend-inner-icon="mdi-account"
            :rules="[v => !!v || 'กรุณากรอก Username']"
            required
            class="mb-4"
          />
          
          <!-- Password Field -->
          <v-text-field
            v-model="loginData.password"
            label="Password"
            variant="outlined"
            prepend-inner-icon="mdi-lock"
            :type="showPassword ? 'text' : 'password'"
            :append-inner-icon="showPassword ? 'mdi-eye' : 'mdi-eye-off'"
            @click:append-inner="showPassword = !showPassword"
            :rules="[v => !!v || 'กรุณากรอก Password']"
            required
            class="mb-6"
          />
        </v-form>
        
        <!-- Action Buttons -->
        <v-row>
          <v-col cols="12">
            <v-btn
              color="primary"
              variant="elevated"
              size="large"
              block
              @click="login"
              :disabled="!loginValid"
              class="mb-3"
            >
              <v-icon start>mdi-login</v-icon>
              เข้าสู่ระบบ
            </v-btn>
          </v-col>
          
          <v-col cols="12">
            <v-btn
              color="secondary"
              variant="outlined"
              size="large"
              block
              @click="openRegisterDialog"
            >
              <v-icon start>mdi-account-plus</v-icon>
              สมัครสมาชิก
            </v-btn>
          </v-col>
        </v-row>
      </v-card-text>
    </v-card>
  </div>

  <!-- Registration Dialog -->
  <v-dialog v-model="registerDialog" max-width="500px" @click:outside="closeDialog">
    <v-card>
      <v-card-title class="text-h5 pa-4 bg-primary white--text">
        <v-icon class="mr-2">mdi-account-plus</v-icon>
        สมัครสมาชิก
      </v-card-title>
      
      <v-card-text class="pa-6">
        <v-form ref="registerForm" v-model="registerValid">
          <!-- Username Field -->
          <v-text-field
            v-model="registerData.username"
            label="Username"
            variant="outlined"
            prepend-inner-icon="mdi-account"
            :rules="[v => !!v || 'กรุณากรอก Username']"
            required
            class="mb-4"
          />
          
          <!-- Password Field -->
          <v-text-field
            v-model="registerData.password"
            label="Password"
            variant="outlined"
            prepend-inner-icon="mdi-lock"
            :type="showRegPassword ? 'text' : 'password'"
            :append-inner-icon="showRegPassword ? 'mdi-eye' : 'mdi-eye-off'"
            @click:append-inner="showRegPassword = !showRegPassword"
            :rules="[v => !!v || 'กรุณากรอก Password']"
            required
            class="mb-4"
          />
          
          <!-- Confirm Password Field -->
          <v-text-field
            v-model="registerData.confirmPassword"
            label="Confirm Password"
            variant="outlined"
            prepend-inner-icon="mdi-lock-check"
            :type="showRegConfirmPassword ? 'text' : 'password'"
            :append-inner-icon="showRegConfirmPassword ? 'mdi-eye' : 'mdi-eye-off'"
            @click:append-inner="showRegConfirmPassword = !showRegConfirmPassword"
            :rules="[
              v => !!v || 'กรุณากรอก Confirm Password',
              v => v === registerData.password || 'Password ไม่ตรงกัน'
            ]"
            required
            class="mb-6"
          />
        </v-form>
        
        <!-- Register Button -->
        <v-btn
          color="primary"
          variant="elevated"
          size="large"
          block
          @click="register"
          :disabled="!registerValid"
        >
          <v-icon start>mdi-account-check</v-icon>
          สมัครสมาชิก
        </v-btn>
      </v-card-text>
      
      <v-card-actions class="pa-4">
        <v-spacer />
        <v-btn
          color="grey-darken-1"
          variant="elevated"
          @click="closeRegisterDialog"
        >
          <v-icon start>mdi-arrow-left</v-icon>
          กลับไปหน้า Login
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script setup>
import { ref } from 'vue'
import Swal from 'sweetalert2'

// API Configuration
const API_URL = import.meta.env.VITE_API_BASE_URL

// Login form state
const loginValid = ref(false)
const showPassword = ref(false)
const loginData = ref({
  username: '',
  password: ''
})

// Registration dialog state
const registerDialog = ref(false)
const registerValid = ref(false)
const showRegPassword = ref(false)
const showRegConfirmPassword = ref(false)
const registerData = ref({
  username: '',
  password: '',
  confirmPassword: ''
})

// Methods
const login = async () => {
  if (!loginValid.value) return
  
  try {
    const response = await fetch(`${API_URL}/itcase02/login`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        username: loginData.value.username,
        password: loginData.value.password
      })
    })
    
    if (!response.ok) {
      const errorData = await response.json()
      throw new Error(errorData.message || 'Login failed')
    }
    
    const result = await response.json()
    console.log('Login successful:', result)
    
    // Store JWT token and user info
    if (result.data && result.data.token) {
      localStorage.setItem('token', result.data.token)
      localStorage.setItem('user', JSON.stringify(result.data))
      
      // Show success message using SweetAlert2
      Swal.fire({
        icon: 'success',
        title: 'เข้าสู่ระบบสำเร็จ!',
        text: 'Welcome User : ' + result.data.username,
        confirmButtonColor: '#4CAF50',
        confirmButtonText: 'ตกลง',
        timerProgressBar: true
      })
    }
    
  } catch (error) {
    console.error('Login error:', error)
    Swal.fire({
      icon: 'error',
      title: 'เกิดข้อผิดพลาด!',
      text: error.message || 'Login failed',
      confirmButtonColor: '#F44336',
      confirmButtonText: 'ตกลง'
    })
  }
}

const openRegisterDialog = () => {
  registerDialog.value = true
}

const closeRegisterDialog = () => {
  registerDialog.value = false
  registerData.value = {
    username: '',
    password: '',
    confirmPassword: ''
  }
}

const register = async () => {
  if (!registerValid.value) return
  
  try {
    const response = await fetch(`${API_URL}/itcase02/register`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        username: registerData.value.username,
        password: registerData.value.password
      })
    })
    
    if (!response.ok) {
      const errorData = await response.json()
      throw new Error(errorData.message || 'Registration failed')
    }
    
    const result = await response.json()
    console.log('Registration successful:', result)
    
    // Show success message using SweetAlert2
    Swal.fire({
      icon: 'success',
      title: 'สมัครสมาชิกสำเร็จ!',
      text: 'ยินดีต้อนรับคุณ ' + registerData.value.username + ' ครับ',
      confirmButtonColor: '#4CAF50',
      confirmButtonText: 'ตกลง',
      timer: 2000,
      timerProgressBar: true
    })
    
    // Close dialog and reset form
    closeRegisterDialog()
    
  } catch (error) {
    console.error('Registration error:', error)
    Swal.fire({
      icon: 'error',
      title: 'เกิดข้อผิดพลาด!',
      text: error.message || 'Registration failed',
      confirmButtonColor: '#F44336',
      confirmButtonText: 'ตกลง'
    })
  }
}
</script>