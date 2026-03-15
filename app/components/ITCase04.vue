<template>
  <v-card class="pa-6" elevation="3">
    <v-card-title class="text-h4 mb-4">
      IT Case 04 - Registration Form
    </v-card-title>
    
    <v-card-text>
      <v-form ref="form" v-model="valid">
        <v-row>
          <!-- First Name -->
          <v-col cols="12" md="6">
            <v-text-field
              v-model="formData.firstName"
              label="First Name"
              variant="outlined"
              prepend-inner-icon="mdi-account"
              :rules="[v => !!v || 'กรุณากรอก First Name']"
              required
            />
          </v-col>
          
          <!-- Last Name -->
          <v-col cols="12" md="6">
            <v-text-field
              v-model="formData.lastName"
              label="Last Name"
              variant="outlined"
              prepend-inner-icon="mdi-account"
              :rules="[v => !!v || 'กรุณากรอก Last Name']"
              required
            />
          </v-col>
        </v-row>
        
        <v-row>
          <!-- Email -->
          <v-col cols="12" md="6">
            <v-text-field
              v-model="formData.email"
              label="Email"
              variant="outlined"
              prepend-inner-icon="mdi-email"
              type="email"
              :rules="[
                v => !!v || 'กรุณากรอก Email',
                v => /.+@.+\..+/.test(v) || 'กรุณากรอก Email ให้ถูกต้อง'
              ]"
              required
            />
          </v-col>
          
          <!-- Phone -->
          <v-col cols="12" md="6">
            <v-text-field
              v-model="formData.phone"
              label="Phone"
              variant="outlined"
              prepend-inner-icon="mdi-phone"
              :rules="[
                v => !!v || 'กรุณากรอก Phone',
                v => /^[0-9]{10}$/.test(v) || 'กรุณากรอกเบอร์โทรศัพท์ 10 หลัก'
              ]"
              required
            />
          </v-col>
        </v-row>
        
        <v-row>
            <!-- Profile -->
           <v-col cols="12" md="6">
            <v-file-input
              v-model="formData.profile"
              label="Profile"
              variant="outlined"
              prepend-icon=""
              prepend-inner-icon="mdi-image"
              accept="image/*"
              show-size
              :rules="[v => !!v || 'กรุณาเลือก Profile']"
              required
            />
          </v-col>
          <!-- Birth Day -->
          <v-col cols="12" md="6">
            <v-text-field
              v-model="formattedBirthDay"
              label="Birth Day (วัน/เดือน/ปี)"
              variant="outlined"
              prepend-inner-icon="mdi-calendar"
              readonly
              :rules="[v => !!v || 'กรุณาเลือก Birth Day']"
              required
              @click="showDatePicker = true"
            />
          </v-col>
        </v-row>
        
        <!-- Date Picker Dialog -->
        <v-dialog v-model="showDatePicker" max-width="290px">
          <v-date-picker
            v-model="formData.birthDay"
            title="เลือกวันเกิด"
            color="primary"
            @update:model-value="onDateSelected"
          />
        </v-dialog>
        
        <v-row>
           <!-- Occupation -->
          <v-col cols="12" md="6">
            <v-select
              v-model="formData.profession"
              label="Occupation"
              variant="outlined"
              prepend-inner-icon="mdi-briefcase"
              :items="occupations"
              item-title="title"
              item-value="value"
              :rules="[v => !!v || 'กรุณาเลือก Profession']"
              :loading="loading"
              :disabled="loading"
              required
            />
          </v-col>
        </v-row>
        <v-row>
          <!-- Sex -->
          <v-col cols="12">
            <v-radio-group
              v-model="formData.sex"
              inline
              label="Sex"
              :rules="[v => !!v || 'กรุณาเลือก Sex']"
              required
            >
              <v-radio
                label="Male"
                value="male"
                color="primary"
              />
              <v-radio
                label="Female"
                value="female"
                color="primary"
              />
            </v-radio-group>
          </v-col>
        </v-row>
        
        
        
        <!-- Action Buttons -->
        <v-row class="mt-4">
          <v-col cols="12" class="d-flex justify-center ga-3">
            <v-btn
              color="grey-darken-1"
              variant="elevated"
              size="large"
              @click="clearForm"
            >
              <v-icon start>mdi-eraser</v-icon>
              Clear
            </v-btn>
            <v-btn
              color="success"
              variant="elevated"
              size="large"
              @click="saveData"
              :disabled="!valid || registerLoading"
              :loading="registerLoading"
            >
              <v-icon start>mdi-content-save</v-icon>
              Save
            </v-btn>
          </v-col>
        </v-row>
      </v-form>
    </v-card-text>
  </v-card>

  <!-- Success Dialog -->
  <v-dialog v-model="successDialog" max-width="400px">
    <v-card>
      <v-card-title class="text-h5 pa-4 bg-success white--text">
        <v-icon class="mr-2">mdi-check-circle</v-icon>
        สำเร็จแล้ว
      </v-card-title>
      
      <v-card-text class="pa-6 text-center">
        <v-icon color="success" size="64">mdi-check-circle-outline</v-icon>
        <p class="mt-4 text-h6">บันทึกข้อมูลเรียบร้อยแล้ว</p>
        <p class="text-body-2">ข้อมูลของคุณได้ถูกบันทึกเรียบร้อยแล้ว</p>
      </v-card-text>
      
      <v-card-actions class="pa-4">
        <v-spacer />
        <v-btn
          color="success"
          variant="elevated"
          @click="closeSuccessDialog"
        >
          <v-icon start>mdi-check</v-icon>
          ตกลง
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import Swal from 'sweetalert2'

// Form state
const form = ref(null)
const valid = ref(false)
const successDialog = ref(false)
const showDatePicker = ref(false)

// API Configuration
const API_URL = import.meta.env.VITE_API_BASE_URL

// Loading state
const loading = ref(false)
const registerLoading = ref(false)

// Profile base64 state
const profileBase64 = ref('')

// Computed property for formatted birth day
const formattedBirthDay = ref('')

// Form data
const formData = ref({
  firstName: '',
  lastName: '',
  email: '',
  phone: '',
  birthDay: '',
  profession: '',
  sex: '',
  profile: null
})

// Occupation data from API
const occupations = ref([])

// Fetch occupations from API
const fetchOccupations = async () => {
  loading.value = true
  try {
    const response = await fetch(`${API_URL}/itcase04/occupations`)
    
    if (!response.ok) {
      throw new Error('Failed to fetch occupations')
    }
    
    const result = await response.json()
    console.log('Occupations Response:', result)
    
    if (result.data && Array.isArray(result.data)) {
      occupations.value = result.data.map(occ => ({
        title: occ.name,
        value: occ.id.toString()
      }))
    }
    
  } catch (error) {
    console.error('Fetch occupations error:', error)
    // Fallback to mock data if API fails
    occupations.value = []
  } finally {
    loading.value = false
  }
}

// Fetch occupations on component mount
onMounted(() => {
  fetchOccupations()
})

// Methods
const onFileChange = (file) => {
  if (file) {
    const reader = new FileReader()
    reader.onload = (e) => {
      profileBase64.value = e.target.result
    }
    reader.readAsDataURL(file)
  }
}

const saveData = async () => {
  if (!valid.value) return
  
  // Convert profile to base64 if file is selected
  if (formData.value.profile && formData.value.profile instanceof File) {
    onFileChange(formData.value.profile)
  }
  
  // Wait a bit for base64 conversion
  await new Promise(resolve => setTimeout(resolve, 100))
  
  registerLoading.value = true
  
  try {
    // Prepare registration data
    const registrationData = {
      first_name: formData.value.firstName,
      last_name: formData.value.lastName,
      email: formData.value.email,
      phone: formData.value.phone,
      profile: profileBase64.value || '',
      birth_date: formData.value.birthDay || '',
      occupation: formData.value.profession || '',
      sex: formData.value.sex === 'male' ? 'Male' : 'Female'
    }
    
    console.log('Registration Data:', registrationData)
    
    // Send API request
    const response = await fetch(`${API_URL}/itcase04/register`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(registrationData)
    })
    
    if (!response.ok) {
      throw new Error('Failed to register')
    }
    
    const result = await response.json()
    console.log('Registration Response:', result)
    
    // Show success message with SweetAlert2
    await Swal.fire({
      icon: 'success',
      title: 'ลงทะเบียนสำเร็จ!',
      text: 'ข้อมูลของคุณได้ถูกบันทึกเรียบร้อยแล้ว',
      confirmButtonColor: '#4CAF50',
      confirmButtonText: 'ตกลง',
      timer: 3000,
      timerProgressBar: true
    })
    
    clearForm()
    
  } catch (error) {
    console.error('Registration error:', error)
    
    // Show error message with SweetAlert2
    await Swal.fire({
      icon: 'error',
      title: 'เกิดข้อผิดพลาด!',
      text: error.message || 'ไม่สามารถลงทะเบียนได้ กรุณาลองใหม่',
      confirmButtonColor: '#F44336',
      confirmButtonText: 'ตกลง'
    })
    
  } finally {
    registerLoading.value = false
  }
}

const clearForm = () => {
  if (form.value) {
    form.value.reset()
  }
  formData.value = {
    firstName: '',
    lastName: '',
    email: '',
    phone: '',
    birthDay: '',
    profession: '',
    sex: '',
    profile: null
  }
  formattedBirthDay.value = ''
  profileBase64.value = ''
}

const onDateSelected = (date) => {
  if (date) {
    // Format date to DD/MM/YYYY
    const d = new Date(date)
    const day = d.getDate().toString().padStart(2, '0')
    const month = (d.getMonth() + 1).toString().padStart(2, '0')
    const year = d.getFullYear()
    formattedBirthDay.value = `${day}/${month}/${year}`
  }
  showDatePicker.value = false
}

const closeSuccessDialog = () => {
  successDialog.value = false
}
</script>