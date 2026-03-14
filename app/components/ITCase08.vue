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
          รายการข้อสอบ ({{ questions.length }} ข้อ)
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
                 {{question.id }}.{{ question.question }} <v-btn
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
                      :model-value="userAnswers[question.id]"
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
          คุณต้องการลบข้อสอบข้อที่ {{ selectedQuestion?.id }} หรือไม่?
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
import { ref, computed } from 'vue'

// State
const questions = ref([])
const addDialog = ref(false)
const deleteDialog = ref(false)
const selectedQuestion = ref(null)
const formValid = ref(false)
const questionForm = ref(null)
const userAnswers = ref({}) // Store user's selected answers

// New question template
const newQuestion = ref({
  question: '',
  answers: ['', '', '', ''],
  correctAnswer: 0 // Default to first answer
})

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

const saveQuestion = () => {
  if (!formValid.value) return
  
  const questionId = questions.value.length + 1
  const questionData = {
    id: questionId,
    question: newQuestion.value.question,
    answers: [...newQuestion.value.answers],
    createdAt: new Date()
  }
  
  questions.value.push(questionData)
  closeAddDialog()
  
  console.log('Question added:', questionData)
}

const confirmDelete = (question) => {
  selectedQuestion.value = question
  deleteDialog.value = true
}

const closeDeleteDialog = () => {
  deleteDialog.value = false
  selectedQuestion.value = null
}

const deleteQuestion = () => {
  if (!selectedQuestion.value) return
  
  const deleteIndex = questions.value.findIndex(q => q.id === selectedQuestion.value.id)
  if (deleteIndex !== -1) {
    const deletedQuestion = questions.value.splice(deleteIndex, 1)[0]
    
    // Renumber remaining questions
    renumberQuestions()
    
    console.log('Question deleted:', deletedQuestion)
  }
  
  closeDeleteDialog()
}

const renumberQuestions = () => {
  questions.value.forEach((question, index) => {
    question.id = index + 1
  })
}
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