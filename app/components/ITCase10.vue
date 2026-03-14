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

      <!-- Examination Questions -->
      <div class="exam-container">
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
import { ref, computed } from 'vue'

// State
const studentName = ref('')
const examSubmitted = ref(false)

// Mock Exam Questions
const examQuestions = ref([
  {
    id: 1,
    question: 'Vue.js คืออะไร?',
    choices: [
      'JavaScript Framework',
      'CSS Library', 
      'HTML Tag',
      'Database System'
    ],
    correctAnswer: 0,
    selectedAnswer: null
  },
  {
    id: 2,
    question: 'ข้อใดคือคำสั่งในการสร้าง component ใน Vue?',
    choices: [
      'createComponent()',
      'Vue.component()',
      'makeComponent()',
      'newComponent()'
    ],
    correctAnswer: 1,
    selectedAnswer: null
  },
  {
    id: 3,
    question: 'Props ใน Vue ใช้สำหรับอะไร?',
    choices: [
      'จัดการ state ภายใน component',
      'ส่งข้อมูลจาก parent ไป child',
      'เรียก API',
      'จัดการ routing'
    ],
    correctAnswer: 1,
    selectedAnswer: null
  },
  {
    id: 4,
    question: 'ข้อใดคือ lifecycle hook ของ Vue?',
    choices: [
      'onLoad()',
      'onStart()',
      'mounted()',
      'onReady()'
    ],
    correctAnswer: 2,
    selectedAnswer: null
  },
  {
    id: 5,
    question: 'Vuetify คืออะไร?',
    choices: [
      'Database System',
      'Testing Framework',
      'UI Component Library',
      'Build Tool'
    ],
    correctAnswer: 2,
    selectedAnswer: null
  }
])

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
    alert('กรุณากรอกชื่อ-สกุล')
    return
  }
  
  if (!allQuestionsAnswered.value) {
    alert('กรุณาตอบคำถามให้ครบทุกข้อ')
    return
  }
  
  examSubmitted.value = true
  console.log('Exam submitted by:', studentName.value)
  console.log('Score:', score.value, '/', totalQuestions.value)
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