<template>
  <div class="pa-4">
    <default-layout>
      <h1>Home</h1>
      <p>Welcome to the TCC Application. Use the navigation bar to explore Home, IC Case items, and About Me.</p>
      
      <!-- SweetAlert2 Demo Section -->
      <v-card class="mt-6 pa-4" elevation="2">
        <v-card-title class="text-h5 mb-4">
          <v-icon class="mr-2">mdi-alert-decagram</v-icon>
          SweetAlert2 Demo
        </v-card-title>
        
        <v-card-text>
          <p class="mb-4">ทดสอบ SweetAlert2 กับปุ่มต่างๆ ด้านล่าง:</p>
          
          <v-row class="ga-2">
            <!-- Success Alert -->
            <v-col cols="12" sm="6" md="4">
              <v-btn
                color="success"
                variant="elevated"
                size="large"
                block
                prepend-icon="mdi-check-circle"
                @click="showSuccessAlert"
              >
                Success Alert
              </v-btn>
            </v-col>
            
            <!-- Error Alert -->
            <v-col cols="12" sm="6" md="4">
              <v-btn
                color="error"
                variant="elevated"
                size="large"
                block
                prepend-icon="mdi-alert-circle"
                @click="showErrorAlert"
              >
                Error Alert
              </v-btn>
            </v-col>
            
            <!-- Warning Alert -->
            <v-col cols="12" sm="6" md="4">
              <v-btn
                color="warning"
                variant="elevated"
                size="large"
                block
                prepend-icon="mdi-alert"
                @click="showWarningAlert"
              >
                Warning Alert
              </v-btn>
            </v-col>
            
            <!-- Info Alert -->
            <v-col cols="12" sm="6" md="4">
              <v-btn
                color="info"
                variant="elevated"
                size="large"
                block
                prepend-icon="mdi-information"
                @click="showInfoAlert"
              >
                Info Alert
              </v-btn>
            </v-col>
            
            <!-- Question Alert -->
            <v-col cols="12" sm="6" md="4">
              <v-btn
                color="secondary"
                variant="elevated"
                size="large"
                block
                prepend-icon="mdi-help-circle"
                @click="showQuestionAlert"
              >
                Question Alert
              </v-btn>
            </v-col>
            
            <!-- Custom Alert -->
            <v-col cols="12" sm="6" md="4">
              <v-btn
                color="purple"
                variant="elevated"
                size="large"
                block
                prepend-icon="mdi-star"
                @click="showCustomAlert"
              >
                Custom Alert
              </v-btn>
            </v-col>
          </v-row>
        </v-card-text>
      </v-card>
    </default-layout>
  </div>
</template>

<script setup>
import Swal from 'sweetalert2'

// SweetAlert2 Methods
const showSuccessAlert = () => {
  Swal.fire({
    icon: 'success',
    title: 'สำเร็จ!',
    text: 'การดำเนินการเสร็จสิ้น',
    confirmButtonColor: '#4CAF50',
    confirmButtonText: 'ตกลง',
    timer: 2000,
    timerProgressBar: true
  })
}

const showErrorAlert = () => {
  Swal.fire({
    icon: 'error',
    title: 'เกิดข้อผิดพลาด!',
    text: 'กรุณาลองใหม่อีกครั้ง',
    confirmButtonColor: '#F44336',
    confirmButtonText: 'ตกลง'
  })
}

const showWarningAlert = () => {
  Swal.fire({
    icon: 'warning',
    title: 'คำเตือน!',
    text: 'กรุณาตรวจสอบข้อมูลอีกครั้ง',
    confirmButtonColor: '#FF9800',
    confirmButtonText: 'ตกลง'
  })
}

const showInfoAlert = () => {
  Swal.fire({
    icon: 'info',
    title: 'ข้อมูล',
    text: 'นี่คือข้อมูลเพิ่มเติมสำหรับคุณ',
    confirmButtonColor: '#2196F3',
    confirmButtonText: 'ตกลง'
  })
}

const showQuestionAlert = () => {
  Swal.fire({
    icon: 'question',
    title: 'ยืนยัน?',
    text: 'คุณต้องการดำเนินการต่อหรือไม่?',
    showCancelButton: true,
    confirmButtonColor: '#9C27B0',
    cancelButtonColor: '#757575',
    confirmButtonText: 'ใช่',
    cancelButtonText: 'ไม่'
  }).then((result) => {
    if (result.isConfirmed) {
      Swal.fire({
        icon: 'success',
        title: 'ดำเนินการสำเร็จ!',
        text: 'คุณได้ยืนยันการดำเนินการแล้ว',
        timer: 1500,
        timerProgressBar: true,
        showConfirmButton: false
      })
    }
  })
}

const showCustomAlert = () => {
  Swal.fire({
    title: '🎨 Custom Alert!',
    html: `
      <div style="text-align: center;">
        <h3 style="color: #9C27B0; margin-bottom: 10px;">สวัสดีครับ!</h3>
        <p style="color: #666; margin-bottom: 15px;">นี่คือ Custom Alert สวยๆ จาก SweetAlert2</p>
        <div style="background: linear-gradient(45deg, #9C27B0, #2196F3); padding: 10px; border-radius: 5px; color: white;">
          <strong>🚀 Ready to go!</strong>
        </div>
      </div>
    `,
    icon: 'success',
    confirmButtonText: 'เริ่มต้น',
    confirmButtonColor: '#9C27B0',
    background: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
    color: '#fff'
  })
}
</script>
