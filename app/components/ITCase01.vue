<template>
  <v-card class="pa-6" elevation="3">
    <v-card-title class="text-h4 mb-4 d-flex align-center">
      IT Case 01 - Data Table
      <v-spacer />
      <v-btn class="mr-2" color="secondary" prepend-icon="mdi-refresh" @click="fetchData">
        Refresh
      </v-btn>
      <v-btn color="primary" prepend-icon="mdi-plus" @click="dialog = true">
        Add
      </v-btn>
    </v-card-title>
    
    <v-card-text>
      <v-data-table
        :headers="headers"
        :items="desserts"
        item-value="name"
        :loading="loading"
        loading-text="กำลังโหลดข้อมูล..."
        class="elevation-1"
      >
        <template v-slot:item.action="{ item }">
          <v-btn 
            color="info" 
            variant="elevated" 
            size="small"
            prepend-icon="mdi-eye"
            @click="openViewDialog(item)"
          >
            View
          </v-btn>
        </template>
      </v-data-table>
    </v-card-text>
  </v-card>

  <!-- Dialog for adding new entry -->
  <v-dialog v-model="dialog" max-width="600px" @click:outside="closeDialog">
    <v-card>
      <v-card-title class="text-h5 pa-4 bg-primary white--text">
        <v-icon class="mr-2">mdi-account-plus</v-icon>
        เพิ่มข้อมูลใหม่
      </v-card-title>
      
      <v-card-text class="pa-6">
        <v-form ref="form" v-model="valid">
          <v-row>
            <!-- ชื่อ -->
            <v-col cols="12" md="6">
              <v-text-field
                v-model="formData.firstName"
                label="ชื่อ"
                variant="outlined"
                prepend-inner-icon="mdi-account"
                :rules="[v => !!v || 'กรุณากรอกชื่อ']"
                required
              />
            </v-col>
            
            <!-- นามสกุล -->
            <v-col cols="12" md="6">
              <v-text-field
                v-model="formData.lastName"
                label="นามสกุล"
                variant="outlined"
                prepend-inner-icon="mdi-account"
                :rules="[v => !!v || 'กรุณากรอกนามสกุล']"
                required
              />
            </v-col>
          </v-row>
          
          <v-row>
            <!-- วันเกิด -->
            <v-col cols="12" md="6">
              <v-text-field
                v-model="formData.birthdate"
                label="วันเกิด"
                variant="outlined"
                prepend-inner-icon="mdi-calendar"
                type="date"
                :rules="[v => !!v || 'กรุณาเลือกวันเกิด']"
                required
              />
            </v-col>
            
            <!-- อายุ -->
            <v-col cols="12" md="6">
              <v-text-field
                v-model="calculatedAge"
                label="อายุ"
                variant="outlined"
                prepend-inner-icon="mdi-calendar-clock"
                readonly
                suffix="ปี"
              />
            </v-col>
          </v-row>
          
          <!-- ที่อยู่ -->
          <v-row>
            <v-col cols="12">
              <v-textarea
                v-model="formData.address"
                label="ที่อยู่"
                variant="outlined"
                prepend-inner-icon="mdi-home"
                rows="3"
                :rules="[v => !!v || 'กรุณากรอกที่อยู่']"
                required
              />
            </v-col>
          </v-row>
        </v-form>
      </v-card-text>
      
      <v-card-actions class="pa-4">
        <v-spacer />
        <v-btn
          color="red-darken-1"
          variant="elevated"
          @click="closeDialog"
        >
          <v-icon start>mdi-cancel</v-icon>
          ยกเลิก
        </v-btn>
        <v-btn
          color="blue-darken-1"
          variant="elevated"
          @click="saveData"
          :disabled="!valid"
        >
          <v-icon start>mdi-content-save</v-icon>
          บันทึก
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>

  <!-- Dialog for viewing entry -->
  <v-dialog v-model="viewDialog" max-width="600px">
    <v-card>
      <v-card-title class="text-h5 pa-4 bg-info white--text">
        <v-icon class="mr-2">mdi-eye</v-icon>
        ดูข้อมูล
      </v-card-title>
      
      <v-card-text class="pa-6">
        <v-row>
          <!-- ชื่อ -->
          <v-col cols="12" md="6">
            <v-text-field
              :model-value="viewData.firstName"
              label="ชื่อ"
              variant="outlined"
              prepend-inner-icon="mdi-account"
              readonly
            />
          </v-col>
          
          <!-- นามสกุล -->
          <v-col cols="12" md="6">
            <v-text-field
              :model-value="viewData.lastName"
              label="นามสกุล"
              variant="outlined"
              prepend-inner-icon="mdi-account"
              readonly
            />
          </v-col>
        </v-row>
        
        <v-row>
          <!-- วันเกิด -->
          <v-col cols="12" md="6">
            <v-text-field
              :model-value="viewData.birthdate"
              label="วันเกิด"
              variant="outlined"
              prepend-inner-icon="mdi-calendar"
              readonly
            />
          </v-col>
          
          <!-- อายุ -->
          <v-col cols="12" md="6">
            <v-text-field
              :model-value="viewData.age"
              label="อายุ"
              variant="outlined"
              prepend-inner-icon="mdi-calendar-clock"
              readonly
              suffix="ปี"
            />
          </v-col>
        </v-row>
        
        <!-- ที่อยู่ -->
        <v-row>
          <v-col cols="12">
            <v-textarea
              :model-value="viewData.address"
              label="ที่อยู่"
              variant="outlined"
              prepend-inner-icon="mdi-home"
              rows="3"
              readonly
            />
          </v-col>
        </v-row>
      </v-card-text>
      
      <v-card-actions class="pa-4">
        <v-spacer />
        <v-btn
          color="grey-darken-1"
          variant="elevated"
          @click="closeViewDialog"
        >
          <v-icon start>mdi-close</v-icon>
          ปิด
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

// Dialog state
const dialog = ref(false)
const valid = ref(false)
const viewDialog = ref(false)

// View dialog data
const viewData = ref({
  firstName: '',
  lastName: '',
  birthdate: '',
  address: '',
  age: ''
})

// Form data
const formData = ref({
  firstName: '',
  lastName: '',
  birthdate: '',
  address: ''
})

// Calculate age from birthdate
const calculatedAge = computed(() => {
  if (!formData.value.birthdate) return ''
  
  const birthDate = new Date(formData.value.birthdate)
  const today = new Date()
  let age = today.getFullYear() - birthDate.getFullYear()
  const monthDiff = today.getMonth() - birthDate.getMonth()
  
  if (monthDiff < 0 || (monthDiff === 0 && today.getDate() < birthDate.getDate())) {
    age--
  }
  
  return age.toString()
})

// Table headers
const headers = [
  { title: 'ID', key: 'id', sortable: true },
  { title: 'ชื่อ-นามสกุล', key: 'name', sortable: true },
  { title: 'ที่อยู่', key: 'address', sortable: false },
  { title: 'วันเกิด', key: 'birthdate', sortable: true },
  { title: 'อายุ', key: 'age', sortable: true },
  { title: 'Action', key: 'action', sortable: false }
]

// Table data from API
const desserts = ref([])
const loading = ref(false)

// API Configuration
const API_URL = import.meta.env.VITE_API_BASE_URL

// Fetch data from API
const fetchData = async () => {
  try {
    loading.value = true
    const response = await fetch(`${API_URL}/itcase01`)
    
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`)
    }
    
    const result = await response.json()
    console.log('API Response:', result)
    
    // Transform API data to table format
    desserts.value = result.data.map(person => ({
      id: person.person_id,
      name: `${person.first_name} ${person.last_name}`,
      address: person.addresses,
      birthdate: formatDate(person.birth_date),
      age: person.age
    }))
    
    console.log('Transformed data:', desserts.value)
  } catch (error) {
    console.error('Error fetching data:', error)
    // Fallback to empty array or mock data if needed
    desserts.value = []
  } finally {
    loading.value = false
  }
}

// Format date from YYYY-MM-DD to DD/MM/YYYY
const formatDate = (dateString) => {
  if (!dateString) return ''
  const date = new Date(dateString)
  return `${date.getDate().toString().padStart(2, '0')}/${(date.getMonth() + 1).toString().padStart(2, '0')}/${date.getFullYear()}`
}

// Fetch data on component mount
onMounted(() => {
  fetchData()
})

// Methods
const saveData = async () => {
  if (!valid.value) return
  
  try {
    loading.value = true
    
    // Prepare data for API
    const apiData = {
      first_name: formData.value.firstName,
      last_name: formData.value.lastName,
      birth_date: new Date(formData.value.birthdate).toISOString(),
      age: parseInt(calculatedAge.value),
      addresses: formData.value.address
    }
    
    console.log('Sending data to API:', apiData)
    
    // POST to API
    const response = await fetch(`${API_URL}/itcase01`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(apiData)
    })
    
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`)
    }
    
    const result = await response.json()
    console.log('API Response:', result)
    
    // Refresh data to get the updated list
    await fetchData()
    
    closeDialog()
    
    // Show success message (optional)
    console.log('Data saved successfully!')
    
  } catch (error) {
    console.error('Error saving data:', error)
    // Optional: Show error message to user
    alert('เกิดข้อผิดพลาดในการบันทึกข้อมูล กรุณาลองใหม่')
  } finally {
    loading.value = false
  }
}

const closeDialog = () => {
  dialog.value = false
  formData.value = {
    firstName: '',
    lastName: '',
    birthdate: '',
    address: ''
  }
}

const openViewDialog = (item) => {
  // Split name into first and last name
  const nameParts = item.name.split(' ')
  viewData.value = {
    firstName: nameParts[0] || '',
    lastName: nameParts.slice(1).join(' ') || '',
    birthdate: item.birthdate,
    address: item.address,
    age: item.age.toString()
  }
  viewDialog.value = true
}

const closeViewDialog = () => {
  viewDialog.value = false
  viewData.value = {
    firstName: '',
    lastName: '',
    birthdate: '',
    address: '',
    age: ''
  }
}
</script>