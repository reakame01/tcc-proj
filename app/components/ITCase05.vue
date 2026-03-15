<template>
  <v-card class="pa-6" elevation="3">
    <v-card-title class="text-h4 mb-4">
      IT Case 05 - Queue Management System
    </v-card-title>
    
    <v-card-text>
      <!-- Main Queue Display -->
      <div v-if="currentView === 'queue'" class="text-center">
        <v-card class="pa-8" elevation="2" color="primary" dark>
          <v-card-title class="text-h1 text-center mb-4">
            {{ currentQueueNumber }}
          </v-card-title>
          <v-card-subtitle class="text-h6 text-center">
            หมายเลขคิวปัจจุบัน
          </v-card-subtitle>
        </v-card>
        
        <div class="mt-6 d-flex justify-center gap-3">
          <v-btn
            color="success"
            variant="elevated"
            size="x-large"
            @click="takeQueue"
            :disabled="isProcessing"
            :loading="isProcessing"
          >
            <v-icon start>mdi-ticket</v-icon>
            รับบัตรคิว
          </v-btn>
          
          <v-btn
            color="warning"
            variant="elevated"
            size="x-large"
            @click="resetQueue"
            :disabled="isProcessing"
            :loading="isProcessing"
          >
            <v-icon start>mdi-refresh</v-icon>
            ล้างคิว
          </v-btn>
        </div>
      </div>

      <!-- Display Queue Number -->
      <div v-else-if="currentView === 'display'" class="text-center">
        <v-card class="pa-8" elevation="2" color="info" dark>
          <v-card-title class="text-h1 text-center mb-4">
            {{ displayQueueNumber }}
          </v-card-title>
          <v-card-subtitle class="text-h6 text-center">
            กรุณารอเรียกหมายเลขคิว
          </v-card-subtitle>
        </v-card>
        
        <div class="mt-6">
          <v-btn
            color="primary"
            variant="elevated"
            size="large"
            @click="backToQueue"
          >
            <v-icon start>mdi-arrow-left</v-icon>
            กลับหน้ารับบัตรคิว
          </v-btn>
        </div>
      </div>

      <!-- Reset Queue -->
      <div v-else-if="currentView === 'reset'" class="text-center">
        <v-card class="pa-8" elevation="2" color="warning" dark>
          <v-card-title class="text-h1 text-center mb-4">
            00
          </v-card-title>
          <v-card-subtitle class="text-h6 text-center">
            ระบบล้างคิวเรียบร้อยแล้ว
          </v-card-subtitle>
        </v-card>
        
        <div class="mt-6">
          <v-btn
            color="primary"
            variant="elevated"
            size="large"
            @click="backToQueue"
          >
            <v-icon start>mdi-arrow-left</v-icon>
            กลับหน้ารับบัตรคิว
          </v-btn>
        </div>
      </div>
    </v-card-text>
  </v-card>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import Swal from 'sweetalert2'

// API Configuration
const API_URL = import.meta.env.VITE_API_BASE_URL

// State management
const currentView = ref('queue') // 'queue', 'display', 'reset'
const currentQueueNumber = ref('A0')
const displayQueueNumber = ref('A0')
const isProcessing = ref(false)
const loading = ref(false)

// Queue data
const queueHistory = ref([])

// API Methods
const fetchCurrentQueue = async () => {
  loading.value = true
  try {
    const response = await fetch(`${API_URL}/itcase05`)
    
    if (!response.ok) {
      throw new Error('Failed to fetch current queue')
    }
    
    const result = await response.json()
    console.log('Current Queue Response:', result)
    
    if (result.current_queue) {
      currentQueueNumber.value = result.current_queue
    }
    
  } catch (error) {
    console.error('Fetch queue error:', error)
    await Swal.fire({
      icon: 'error',
      title: 'เกิดข้อผิดพลาด!',
      text: 'ไม่สามารถดึงข้อมูลคิวได้',
      confirmButtonColor: '#F44336',
      confirmButtonText: 'ตกลง'
    })
  } finally {
    loading.value = false
  }
}

const initializeQueue = async () => {
  try {
    const response = await fetch(`${API_URL}/itcase05/initialize`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      }
    })
    
    if (!response.ok) {
      throw new Error('Failed to initialize queue')
    }
    
    const result = await response.json()
    console.log('Initialize Queue Response:', result)
    
    if (result.current_queue) {
      currentQueueNumber.value = result.current_queue
    }
    
  } catch (error) {
    console.error('Initialize queue error:', error)
  }
}

// Methods
const takeQueue = async () => {
  if (isProcessing.value) return
  
  isProcessing.value = true
  
  try {
    // Call next queue API
    const response = await fetch(`${API_URL}/itcase05/next`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      }
    })
    
    if (!response.ok) {
      throw new Error('Failed to get next queue')
    }
    
    const result = await response.json()
    console.log('Next Queue Response:', result)
    
    if (result.queue) {
      // Update queue numbers
      currentQueueNumber.value = result.queue
      displayQueueNumber.value = result.queue
      
      // Show display view
      currentView.value = 'display'
      
      // Add to history
      queueHistory.value.push({
        number: result.queue,
        timestamp: new Date(),
        status: 'taken'
      })
      
      // Show success message
      await Swal.fire({
        icon: 'success',
        title: 'รับบัตรคิวสำเร็จ!',
        text: `หมายเลขคิวของคุณคือ ${result.queue}`,
        confirmButtonColor: '#4CAF50',
        confirmButtonText: 'ตกลง',
        timer: 2000,
        timerProgressBar: true
      })
    }
    
  } catch (error) {
    console.error('Take queue error:', error)
    await Swal.fire({
      icon: 'error',
      title: 'เกิดข้อผิดพลาด!',
      text: 'ไม่สามารถรับบัตรคิวได้ กรุณาลองใหม่',
      confirmButtonColor: '#F44336',
      confirmButtonText: 'ตกลง'
    })
  } finally {
    isProcessing.value = false
  }
}

const backToQueue = () => {
  currentView.value = 'queue'
}

const resetQueue = async () => {
  if (isProcessing.value) return
  
  isProcessing.value = true
  
  try {
    // Call reset queue API
    const response = await fetch(`${API_URL}/itcase05/reset`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      }
    })
    
    if (!response.ok) {
      throw new Error('Failed to reset queue')
    }
    
    const result = await response.json()
    console.log('Reset Queue Response:', result)
    
    if (result.current_queue) {
      // Update queue number
      currentQueueNumber.value = result.current_queue
      
      // Show reset view
      currentView.value = 'reset'
      
      // Add reset to history
      queueHistory.value.push({
        number: 'RESET',
        timestamp: new Date(),
        status: 'reset'
      })
      
      // Show success message
      await Swal.fire({
        icon: 'success',
        title: 'ล้างคิวสำเร็จ!',
        text: 'ระบบได้ล้างคิวเรียบร้อยแล้ว',
        confirmButtonColor: '#FF9800',
        confirmButtonText: 'ตกลง',
        timer: 2000,
        timerProgressBar: true
      })
    }
    
  } catch (error) {
    console.error('Reset queue error:', error)
    await Swal.fire({
      icon: 'error',
      title: 'เกิดข้อผิดพลาด!',
      text: 'ไม่สามารถล้างคิวได้ กรุณาลองใหม่',
      confirmButtonColor: '#F44336',
      confirmButtonText: 'ตกลง'
    })
  } finally {
    isProcessing.value = false
  }
}

// Initialize queue on component mount
onMounted(() => {
  fetchCurrentQueue()
})
</script>

<style scoped>
.text-h1 {
  font-size: 6rem !important;
  font-weight: bold;
}

.v-card-title {
  word-break: break-word;
}
</style>