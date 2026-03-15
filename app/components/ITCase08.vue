<template>
  <v-card class="pa-6" elevation="3">
    <v-card-title class="text-h4 mb-4">
      IT Case 08 - Exam Management System
    </v-card-title>
    
    <v-card-text>
      <!-- Add Question Button -->
      <v-row class="mb-4">
        <v-col cols="12">
          <v-btn
            color="primary"
            variant="elevated"
            size="large"
            @click="showAddDialog"
            block
          >
            <v-icon start>mdi-plus-circle</v-icon>
            เพิ่มข้อสอบ
          </v-btn>
        </v-col>
      </v-row>

      <!-- Questions List -->
      <v-card class="mb-4" v-if="questions.length > 0">
        <v-card-title class="text-h6">
          รายการข้อสอบพร้อมเฉลย ({{ questions.length }} ข้อ)
        </v-card-title>
        <v-card-text>
          <v-list>
            <v-list-item
              v-for="question in questions"
              :key="question.id"
              class="mb-2"
            >
              <template v-slot:prepend>
                
              </template>
              
              <v-list-item-content>
                <v-list-item-title class="font-weight-bold">
                 {{question.questionNumber || question.id }}.{{ question.question }} <v-btn
                  color="error"
                  style="margin-left: 10%;"
                  variant="outlined"
                  size="small"
                  @click="confirmDelete(question)"
                >
                  <v-icon start>mdi-delete</v-icon>
                  ลบ
                </v-btn>
                </v-list-item-title> 
                <v-list-item-subtitle class="mt-1">
                  <div class="answer-options">
                    <v-radio-group 
                      :model-value="question.correctAnswer"
                      @update:model-value="(value) => selectAnswer(question.id, value)"
                    >
                      <v-radio
                        v-for="(answer, index) in question.answers"
                        :key="index"
                        :label="`${String.fromCharCode(65 + index)}. ${answer}`"
                        :value="index"
                        class="answer-radio"
                      ></v-radio>
                    </v-radio-group>
                  </div>
                </v-list-item-subtitle>
              </v-list-item-content>
              
              <template v-slot:append>
                
              </template>
            </v-list-item>
          </v-list>
        </v-card-text>
      </v-card>

      <!-- Empty State -->
      <v-card v-else class="text-center pa-8">
        <v-icon size="64" color="grey-lighten-1" class="mb-4">
          mdi-help-circle-outline
        </v-icon>
        <h3 class="text-h6 mb-2">ยังไม่มีข้อสอบ</h3>
        <p class="text-grey-darken-1">กดปุ่ม "เพิ่มข้อสอบ" เพื่อเริ่มสร้างข้อสอบ</p>
      </v-card>
    </v-card-text>
  </v-card>

  <!-- Add Question Dialog -->
  <v-dialog v-model="addDialog" max-width="600px">
    <v-card>
      <v-card-title class="text-h5 pa-4 bg-primary white--text">
        <v-icon class="mr-2">mdi-plus-circle</v-icon>
        เพิ่มข้อสอบใหม่
      </v-card-title>
      
      <v-card-text class="pa-6">
        <v-form ref="questionForm" v-model="formValid">
          <v-text-field
            v-model="newQuestion.question"
            label="คำถาม"
            variant="outlined"
            :rules="[v => !!v || 'กรุณากรอกคำถาม']"
            class="mb-4"
            required
          />
          
          <v-text-field
            v-model="newQuestion.answers[0]"
            label="คำตอบ 1"
            variant="outlined"
            :rules="[v => !!v || 'กรุณากรอกคำตอบ 1']"
            class="mb-3"
            required
          />
          
          <v-text-field
            v-model="newQuestion.answers[1]"
            label="คำตอบ 2"
            variant="outlined"
            :rules="[v => !!v || 'กรุณากรอกคำตอบ 2']"
            class="mb-3"
            required
          />
          
          <v-text-field
            v-model="newQuestion.answers[2]"
            label="คำตอบ 3"
            variant="outlined"
            :rules="[v => !!v || 'กรุณากรอกคำตอบ 3']"
            class="mb-3"
            required
          />
          
          <v-text-field
            v-model="newQuestion.answers[3]"
            label="คำตอบ 4"
            variant="outlined"
            :rules="[v => !!v || 'กรุณากรอกคำตอบ 4']"
            class="mb-3"
            required
          />
          
          <v-select
            v-model="newQuestion.correctAnswer"
            label="คำตอบที่ถูกต้อง"
            :items="[
              { title: 'คำตอบ 1', value: 0 },
              { title: 'คำตอบ 2', value: 1 },
              { title: 'คำตอบ 3', value: 2 },
              { title: 'คำตอบ 4', value: 3 }
            ]"
            item-title="title"
            item-value="value"
            variant="outlined"
            class="mb-3"
            required
          />
        </v-form>
      </v-card-text>
      
      <v-card-actions class="pa-4">
        <v-spacer />
        <v-btn
          color="grey-darken-1"
          variant="elevated"
          @click="closeAddDialog"
        >
          <v-icon start>mdi-cancel</v-icon>
          ยกเลิก
        </v-btn>
        <v-btn
          color="primary"
          variant="elevated"
          @click="saveQuestion"
          :disabled="!formValid"
        >
          <v-icon start>mdi-content-save</v-icon>
          บันทึก
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>

  <!-- Delete Confirmation Dialog -->
  <v-dialog v-model="deleteDialog" max-width="400px">
    <v-card>
      <v-card-title class="text-h5 pa-4 bg-error white--text">
        <v-icon class="mr-2">mdi-delete-alert</v-icon>
        ยืนยันการลบ
      </v-card-title>
      
      <v-card-text class="pa-6">
        <p class="text-body-1">
          คุณต้องการลบข้อสอบข้อที่ {{ selectedQuestion?.questionNumber || selectedQuestion?.id }} หรือไม่?
        </p>
        <p class="text-body-2 text-grey-darken-1 mt-2">
          หมายเลขข้อสอบจะถูกจัดเรียงใหม่โดยอัตโนมัติ
        </p>
      </v-card-text>
      
      <v-card-actions class="pa-4">
        <v-spacer />
        <v-btn
          color="grey-darken-1"
          variant="elevated"
          @click="closeDeleteDialog"
        >
          <v-icon start>mdi-cancel</v-icon>
          ยกเลิก
        </v-btn>
        <v-btn
          color="error"
          variant="elevated"
          @click="deleteQuestion"
        >
          <v-icon start>mdi-delete</v-icon>
          ลบ
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import Swal from 'sweetalert2'

// API Configuration
const API_URL = import.meta.env.VITE_API_BASE_URL

// State
const questions = ref([])
const addDialog = ref(false)
const deleteDialog = ref(false)
const selectedQuestion = ref(null)
const formValid = ref(false)
const questionForm = ref(null)
const userAnswers = ref({}) // Store user's selected answers
const loading = ref(false)

// New question template
const newQuestion = ref({
  question: '',
  answers: ['', '', '', ''],
  correctAnswer: 0 // Default to first answer
})

// API Methods
const fetchQuestions = async () => {
  loading.value = true
  try {
    const response = await fetch(`${API_URL}/itcase08`)
    
    if (!response.ok) {
      throw new Error('Failed to fetch questions')
    }
    
    const result = await response.json()
    console.log('Questions Response:', result)
    
    if (result.data && Array.isArray(result.data)) {
      questions.value = result.data.map((question, index) => ({
        id: question.id, // Keep original ID for API operations
        questionNumber: index + 1, // Use array index + 1 for display
        question: question.question,
        answers: [question.choice_a, question.choice_b, question.choice_c, question.choice_d],
        correctAnswer: question.answer.charCodeAt(0) - 65, // Convert 'A', 'B', 'C', 'D' to 0, 1, 2, 3
        createdAt: new Date()
      }))
    }
    
  } catch (error) {
    console.error('Fetch questions error:', error)
    await Swal.fire({
      icon: 'error',
      title: 'เกิดข้อผิดพลาด!',
      text: 'ไม่สามารถดึงข้อมูลข้อสอบได้',
      confirmButtonColor: '#F44336',
      confirmButtonText: 'ตกลง'
    })
  } finally {
    loading.value = false
  }
}

// Methods
const showAddDialog = () => {
  resetNewQuestion()
  addDialog.value = true
}

const closeAddDialog = () => {
  addDialog.value = false
  resetNewQuestion()
}

const resetNewQuestion = () => {
  newQuestion.value = {
    question: '',
    answers: ['', '', '', ''],
    correctAnswer: 0
  }
  if (questionForm.value) {
    questionForm.value.reset()
  }
}

const selectAnswer = (questionId, answerIndex) => {
  userAnswers.value[questionId] = answerIndex
  console.log(`Question ${questionId}: Selected answer ${String.fromCharCode(65 + answerIndex)}`)
}

const saveQuestion = async () => {
  if (!formValid.value) return
  
  try {
    const response = await fetch(`${API_URL}/itcase08`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        Question: newQuestion.value.question,
        ChoiceA: newQuestion.value.answers[0],
        ChoiceB: newQuestion.value.answers[1],
        ChoiceC: newQuestion.value.answers[2],
        ChoiceD: newQuestion.value.answers[3],
        Answer: String.fromCharCode(65 + newQuestion.value.correctAnswer)
      })
    })
    
    const result = await response.json()
    console.log('Add Question Response:', result)
    
    if (!response.ok) {
      throw new Error(result.message || 'Failed to add question')
    }
    
    // Success - add to local state
    const questionData = {
      id: result.id,
      questionNumber: questions.value.length + 1, // Use array length + 1 for numbering
      question: newQuestion.value.question,
      answers: [...newQuestion.value.answers],
      correctAnswer: newQuestion.value.correctAnswer,
      createdAt: new Date()
    }
    
    questions.value.push(questionData)
    closeAddDialog()
    
    await Swal.fire({
      icon: 'success',
      title: 'เพิ่มข้อสอบสำเร็จ!',
      text: 'เพิ่มข้อสอบเรียบร้อยแล้ว',
      confirmButtonColor: '#4CAF50',
      confirmButtonText: 'ตกลง',
      timer: 2000,
      timerProgressBar: true
    })
    
  } catch (error) {
    console.error('Add question error:', error)
    await Swal.fire({
      icon: 'error',
      title: 'เกิดข้อผิดพลาด!',
      text: error.message || 'ไม่สามารถเพิ่มข้อสอบได้ กรุณาลองใหม่',
      confirmButtonColor: '#F44336',
      confirmButtonText: 'ตกลง'
    })
  }
}

const confirmDelete = (question) => {
  selectedQuestion.value = question
  deleteDialog.value = true
}

const closeDeleteDialog = () => {
  deleteDialog.value = false
  selectedQuestion.value = null
}

const deleteQuestion = async () => {
  if (!selectedQuestion.value) return
  
  // Store the ID before closing dialog
  const questionIdToDelete = selectedQuestion.value.id
  
  // Close dialog immediately to prevent overlapping
  closeDeleteDialog()
  
  try {
    const response = await fetch(`${API_URL}/itcase08/${questionIdToDelete}`, {
      method: 'DELETE'
    })
    
    const result = await response.json()
    console.log('Delete Question Response:', result)
    
    if (!response.ok) {
      if (result.message === 'Exam not found') {
        await Swal.fire({
          icon: 'error',
          title: 'ไม่พบข้อสอบ!',
          text: 'ไม่พบข้อสอบที่ต้องการลบในระบบ',
          confirmButtonColor: '#F44336',
          confirmButtonText: 'ตกลง'
        })
        return
      }
      throw new Error(result.message || 'Failed to delete question')
    }
    
    // Success - remove from local state
    const deleteIndex = questions.value.findIndex(q => q.id === questionIdToDelete)
    if (deleteIndex !== -1) {
      questions.value.splice(deleteIndex, 1)
      
      // Renumber remaining questions
      renumberQuestions()
    }
    
    await Swal.fire({
      icon: 'success',
      title: 'ลบข้อสอบสำเร็จ!',
      text: 'ลบข้อสอบเรียบร้อยแล้ว',
      confirmButtonColor: '#4CAF50',
      confirmButtonText: 'ตกลง',
      timer: 2000,
      timerProgressBar: true
    })
    
  } catch (error) {
    console.error('Delete question error:', error)
    await Swal.fire({
      icon: 'error',
      title: 'เกิดข้อผิดพลาด!',
      text: error.message || 'ไม่สามารถลบข้อสอบได้ กรุณาลองใหม่',
      confirmButtonColor: '#F44336',
      confirmButtonText: 'ตกลง'
    })
  }
}

const renumberQuestions = () => {
  questions.value.forEach((question, index) => {
    question.questionNumber = index + 1 // Update questionNumber for display
  })
}

// Initialize questions on component mount
onMounted(() => {
  fetchQuestions()
})
</script>

<style scoped>
.answer-options {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.answer-radio {
  margin-bottom: 4px;
}

.answer-radio :deep(.v-label) {
  font-size: 14px;
  line-height: 1.4;
}
</style>