<template>
  <v-card class="pa-6" elevation="3">
    <v-card-title class="text-h4 mb-4">
      IT Case 10 - Examination System
    </v-card-title>
    
    <v-card-text>
      <!-- Student Name Input -->
      <v-row class="mb-1">
        <v-col cols="12" md="6">
          <v-text-field
            v-model="studentName"
            label="ชื่อ-สกุล"
            variant="outlined"
            prepend-inner-icon="mdi-account"
            class="mb-2"
          />
        </v-col>
      </v-row>

      <!-- Loading State -->
      <div v-if="loading" class="loading-container">
        <v-progress-circular indeterminate color="primary" size="64"></v-progress-circular>
        <p class="mt-4 text-center">กำลังโหลดข้อสอบ...</p>
      </div>

      <!-- Examination Questions -->
      <div v-else-if="examQuestions.length > 0" class="exam-container">
        <v-card 
          v-for="(question, index) in examQuestions" 
          :key="question.id"
          class="mb-4 question-card"
          elevation="2"
        >
          <v-card-text>
            <div class="question-header">
              <span class="question-number">ข้อที่ {{ index + 1 }}</span>
              <span 
                v-if="examSubmitted && question.selectedAnswer === question.correctAnswer" 
                class="correct-indicator"
              >
                ✓
              </span>
              <span 
                v-if="examSubmitted && question.selectedAnswer !== question.correctAnswer" 
                class="wrong-indicator"
              >
                ✗
              </span>
            </div>
            
            <div class="question-text">
              {{ question.question }}
            </div>

            <!-- Answer Choices -->
            <v-radio-group 
              v-model="question.selectedAnswer"
              class="mt-3"
            >
              <v-radio
                v-for="(choice, choiceIndex) in question.choices"
                :key="choiceIndex"
                :label="choice"
                :value="choiceIndex"
                :readonly="examSubmitted"
                class="mb-2 answer-option"
              />
            </v-radio-group>
            
            <!-- Show Correct Answer After Submission -->
            <div 
              v-if="examSubmitted && question.selectedAnswer !== question.correctAnswer" 
              class="correct-answer"
            >
              คำตอบที่ถูก: {{ question.choices[question.correctAnswer] }}
            </div>
          </v-card-text>
        </v-card>
      </div>

      <!-- Empty State -->
      <div v-else class="empty-state">
        <v-icon size="64" color="grey-lighten-1" class="mb-4">
          mdi-help-circle-outline
        </v-icon>
        <h3 class="text-h6 mb-2">ไม่มีข้อสอบ</h3>
        <p class="text-grey-darken-1">ไม่มีข้อสอบให้ทำในขณะนี้</p>
      </div>

      <!-- Submit Section -->
      <v-row class="mt-6">
        <v-col cols="12" class="text-center">
          <v-btn
            v-if="!examSubmitted"
            @click="submitExam"
            color="primary"
            variant="elevated"
            size="large"
            :disabled="!studentName.trim() || !allQuestionsAnswered"
          >
            <v-icon start>mdi-send</v-icon>
            ส่งข้อสอบ
          </v-btn>
          
          <div v-else class="score-section">
            <div class="score-display">
              <h3 class="text-h5 mb-2">คุณ {{ studentName }} ได้คะแนนทั้งหมด: {{ score }}/{{ totalQuestions }}</h3>
              <v-btn
                @click="retakeExam"
                color="success"
                variant="elevated"
                size="large"
              >
                <v-icon start>mdi-restart</v-icon>
                สอบอีกครั้ง
              </v-btn>
            </div>
          </div>
        </v-col>
      </v-row>
    </v-card-text>
  </v-card>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import Swal from 'sweetalert2'

// API Configuration
const API_URL = import.meta.env.VITE_API_BASE_URL

// State
const studentName = ref('')
const examSubmitted = ref(false)
const loading = ref(false)
const examQuestions = ref([])

// API Methods
const fetchExamQuestions = async () => {
  loading.value = true
  try {
    const response = await fetch(`${API_URL}/itcase10`)
    
    if (!response.ok) {
      throw new Error('Failed to fetch exam questions')
    }
    
    const result = await response.json()
    console.log('Exam Questions Response:', result)
    
    if (result.data && Array.isArray(result.data)) {
      examQuestions.value = result.data.map(question => ({
        id: question.id,
        question: question.question,
        choices: [question.choice_a, question.choice_b, question.choice_c, question.choice_d],
        correctAnswer: question.answer.charCodeAt(0) - 65, // Convert 'A', 'B', 'C', 'D' to 0, 1, 2, 3
        selectedAnswer: null
      }))
    }
    
  } catch (error) {
    console.error('Fetch exam questions error:', error)
    await Swal.fire({
      icon: 'error',
      title: 'เกิดข้อผิดพลาด!',
      text: 'ไม่สามารถโหลดข้อมูลข้อสอบได้',
      confirmButtonColor: '#F44336',
      confirmButtonText: 'ตกลง'
    })
  } finally {
    loading.value = false
  }
}

// Computed
const totalQuestions = computed(() => examQuestions.value.length)
const score = computed(() => {
  return examQuestions.value.filter(q => q.selectedAnswer === q.correctAnswer).length
})

const allQuestionsAnswered = computed(() => {
  return examQuestions.value.every(q => q.selectedAnswer !== null)
})

// Methods
const submitExam = () => {
  if (!studentName.value.trim()) {
    Swal.fire({
      icon: 'warning',
      title: 'กรุณากรอกชื่อ-สกุล',
      text: 'กรุณากรอกชื่อ-สกุลก่อนส่งข้อสอบ',
      confirmButtonColor: '#FF9800',
      confirmButtonText: 'ตกลง'
    })
    return
  }
  
  if (!allQuestionsAnswered.value) {
    Swal.fire({
      icon: 'warning',
      title: 'กรุณาตอบคำถามให้ครบทุกข้อ',
      text: 'กรุณาตอบคำถามให้ครบทุกข้อก่อนส่งข้อสอบ',
      confirmButtonColor: '#FF9800',
      confirmButtonText: 'ตกลง'
    })
    return
  }
  
  examSubmitted.value = true
  console.log('Exam submitted by:', studentName.value)
  console.log('Score:', score.value, '/', totalQuestions.value)
  
  // Show success message
  Swal.fire({
    icon: 'success',
    title: 'ส่งข้อสอบสำเร็จ!',
    html: `
      <div style="text-align: left;">
        <p><strong>ชื่อ-สกุล:</strong> ${studentName.value}</p>
        <p><strong>คะแนน:</strong> ${score.value}/${totalQuestions.value}</p>
        <p><strong>เปอร์เซ็นต์:</strong> ${((score.value / totalQuestions.value) * 100).toFixed(1)}%</p>
      </div>
    `,
    confirmButtonColor: '#4CAF50',
    confirmButtonText: 'ตกลง'
  })
}

const retakeExam = () => {
  // Reset all answers
  examQuestions.value.forEach(question => {
    question.selectedAnswer = null
  })
  
  // Reset submission state
  examSubmitted.value = false
  
  console.log('Exam retaken by:', studentName.value)
}

// Initialize exam questions on component mount
onMounted(() => {
  fetchExamQuestions()
})
</script>

<style scoped>
.question-card {
  border-left: 4px solid #1976D2;
}

.question-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.question-number {
  font-weight: 600;
  color: #1976D2;
  font-size: 16px;
}

.correct-indicator {
  background-color: #4CAF50;
  color: white;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 14px;
}

.wrong-indicator {
  background-color: #F44336;
  color: white;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 14px;
}

.correct-answer {
  font-size: 14px;
  font-weight: 500;
  color: #4CAF50;
  margin-left: 8px;
}

.question-text {
  font-size: 16px;
  font-weight: 500;
  margin-bottom: 16px;
  line-height: 1.5;
}

.answer-option {
  margin-bottom: 8px;
}

.answer-option :deep(.v-label) {
  font-size: 14px;
  line-height: 1.4;
}

.score-section {
  text-align: center;
  padding: 24px;
  background-color: #f5f5f5;
  border-radius: 8px;
  margin-top: 16px;
}

.score-display {
  margin-bottom: 16px;
}

.score-display h3 {
  color: #1976D2;
  font-weight: 600;
}

.exam-container {
  min-height: 400px;
}

/* Loading State */
.loading-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 60px 20px;
  text-align: center;
}

/* Empty State */
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 60px 20px;
  text-align: center;
}

/* Responsive */
@media (max-width: 768px) {
  .question-text {
    font-size: 14px;
  }
  
  .answer-option :deep(.v-label) {
    font-size: 13px;
  }
}
</style>