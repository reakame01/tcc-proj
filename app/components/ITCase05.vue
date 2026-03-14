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
import { ref } from 'vue'

// State management
const currentView = ref('queue') // 'queue', 'display', 'reset'
const currentQueueNumber = ref('A0')
const displayQueueNumber = ref('A0')
const isProcessing = ref(false)

// Mock queue data
const queueHistory = ref([
  { number: 'A0', timestamp: new Date(), status: 'served' },
  { number: 'A1', timestamp: new Date(), status: 'served' },
  { number: 'A2', timestamp: new Date(), status: 'served' },
  { number: 'A3', timestamp: new Date(), status: 'served' },
  { number: 'A4', timestamp: new Date(), status: 'served' },
  { number: 'A5', timestamp: new Date(), status: 'served' },
  { number: 'A6', timestamp: new Date(), status: 'served' },
  { number: 'A7', timestamp: new Date(), status: 'served' },
  { number: 'A8', timestamp: new Date(), status: 'served' },
  { number: 'A9', timestamp: new Date(), status: 'current' }
])

// Methods
const takeQueue = async () => {
  if (isProcessing.value) return
  
  isProcessing.value = true
  
  // Simulate processing time
  await new Promise(resolve => setTimeout(resolve, 1000))
  
  // Get next queue number
  const nextNumber = getNextQueueNumber()
  currentQueueNumber.value = nextNumber
  
  // Show display view
  displayQueueNumber.value = nextNumber
  currentView.value = 'display'
  
  // Add to history
  queueHistory.value.push({
    number: nextNumber,
    timestamp: new Date(),
    status: 'taken'
  })
  
  isProcessing.value = false
  
  console.log('Queue taken:', nextNumber)
  console.log('Queue history:', queueHistory.value)
}

const getNextQueueNumber = () => {
  const current = currentQueueNumber.value
  const letter = current[0]
  const number = parseInt(current.substring(1))
  
  if (number >= 9) {
    // Move to next letter
    const nextLetter = String.fromCharCode(letter.charCodeAt(0) + 1)
    return `${nextLetter}0`
  } else {
    // Increment number
    return `${letter}${number + 1}`
  }
}

const backToQueue = () => {
  currentView.value = 'queue'
}

const resetQueue = async () => {
  isProcessing.value = true
  
  // Simulate processing time
  await new Promise(resolve => setTimeout(resolve, 1000))
  
  // Reset to A0
  currentQueueNumber.value = 'A0'
  currentView.value = 'reset'
  
  // Add reset to history
  queueHistory.value.push({
    number: 'RESET',
    timestamp: new Date(),
    status: 'reset'
  })
  
  isProcessing.value = false
  
  console.log('Queue reset to A0')
}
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