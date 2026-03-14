<template>
  <v-card class="pa-6" elevation="3">
    <v-card-title class="text-h4 mb-4 d-flex align-center">
      IT Case 01 - Data Table
      <v-spacer />
      <v-btn color="primary" prepend-icon="mdi-plus" @click="dialog = true">
        Add
      </v-btn>
    </v-card-title>
    
    <v-card-text>
      <v-data-table
        :headers="headers"
        :items="desserts"
        item-value="name"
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
import { ref, computed } from 'vue'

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

// Table data // Mocking
const desserts = ref([
  {
    id: 1,
    name: 'สมชาย ใจดี',
    address: '123 ถนนสุขุมวิท กรุงเทพมหานคร',
    birthdate: '15/01/1990',
    age: 34
  },
  {
    id: 2,
    name: 'สมศรี รักดี',
    address: '456 ถนนพระราม 4 กรุงเทพมหานคร',
    birthdate: '20/03/1985',
    age: 39
  },
  {
    id: 3,
    name: 'วิชัย มั่นคง',
    address: '789 ถนนลาดพร้าว กรุงเทพมหานคร',
    birthdate: '10/12/1995',
    age: 28
  }
])

// Methods
const saveData = () => {
  if (!valid.value) return
  
  const newId = Math.max(...desserts.value.map(item => item.id)) + 1
  const fullName = `${formData.value.firstName} ${formData.value.lastName}`
  
  // Format birthdate to DD/MM/YYYY
  const birthDate = new Date(formData.value.birthdate)
  const formattedDate = `${birthDate.getDate().toString().padStart(2, '0')}/${(birthDate.getMonth() + 1).toString().padStart(2, '0')}/${birthDate.getFullYear()}`
  
  desserts.value.push({
    id: newId,
    name: fullName,
    address: formData.value.address,
    birthdate: formattedDate,
    age: parseInt(calculatedAge.value)
  })
  
  closeDialog()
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