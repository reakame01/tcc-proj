<template>
  <v-card class="pa-6" elevation="3">
    <v-card-title class="text-h4 mb-4 d-flex align-center">
      IT Case 03 - Approval System
      <v-spacer />
      
      <!-- Action Buttons -->
      <v-btn 
        color="success" 
        variant="elevated" 
        class="mr-3"
        @click="openApproveDialog"
        :disabled="selectedItems.length === 0"
      >
        <v-icon start>mdi-check-circle</v-icon>
        อนุมัติ
      </v-btn>
      
      <v-btn 
        color="error" 
        variant="elevated"
        @click="openRejectDialog"
        :disabled="selectedItems.length === 0"
      >
        <v-icon start>mdi-close-circle</v-icon>
        ไม่อนุมัติ
      </v-btn>
    </v-card-title>
    
    <v-card-text>
      <v-data-table
        v-model="selectedItems"
        :headers="headers"
        :items="items"
        item-value="id"
        show-select
        :loading="loading"
        loading-text="กำลังโหลดข้อมูล..."
        class="elevation-1"
      >
        <template v-slot:item.status="{ item }">
          <div class="d-flex justify-center">
            <v-chip
              :color="getStatusColor(item.status)"
              :variant="item.status === 'pending' ? 'outlined' : 'flat'"
              size="small"
            >
              {{ getStatusText(item.status) }}
            </v-chip>
          </div>
        </template>
      </v-data-table>
    </v-card-text>
  </v-card>

  <!-- Approve Dialog -->
  <v-dialog v-model="approveDialog" max-width="500px" persistent>
    <v-card>
      <v-card-title class="text-h5 pa-4 bg-success white--text">
        <v-icon class="mr-2">mdi-check-circle</v-icon>
        ยืนยันการอนุมัติ
      </v-card-title>
      
      <v-card-text class="pa-6">
        <p class="mb-4">
          คุณต้องการอนุมัติรายการที่เลือก ({{ selectedItems.length }} รายการ) หรือไม่?
        </p>
        
        <v-textarea
          v-model="approveReason"
          label="เหตุผลการอนุมัติ"
          variant="outlined"
          prepend-inner-icon="mdi-text"
          rows="4"
          placeholder="กรุณาระบุเหตุผลการอนุมัติ (ถ้ามี)"
        />
      </v-card-text>
      
      <v-card-actions class="pa-4">
        <v-spacer />
        <v-btn
          color="grey-darken-1"
          variant="elevated"
          @click="closeApproveDialog"
        >
          <v-icon start>mdi-cancel</v-icon>
          ยกเลิก
        </v-btn>
        <v-btn
          color="success"
          variant="elevated"
          @click="confirmApprove"
        >
          <v-icon start>mdi-check</v-icon>
          ยืนยันอนุมัติ
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>

  <!-- Reject Dialog -->
  <v-dialog v-model="rejectDialog" max-width="500px" persistent>
    <v-card>
      <v-card-title class="text-h5 pa-4 bg-error white--text">
        <v-icon class="mr-2">mdi-close-circle</v-icon>
        ยืนยันการไม่อนุมัติ
      </v-card-title>
      
      <v-card-text class="pa-6">
        <p class="mb-4">
          คุณต้องการไม่อนุมัติรายการที่เลือก ({{ selectedItems.length }} รายการ) หรือไม่?
        </p>
        
        <v-textarea
          v-model="rejectReason"
          label="เหตุผลการไม่อนุมัติ"
          variant="outlined"
          prepend-inner-icon="mdi-text"
          rows="4"
          placeholder="กรุณาระบุเหตุผลการไม่อนุมัติ"
          :rules="[v => !!v || 'กรุณาระบุเหตุผล']"
          required
        />
      </v-card-text>
      
      <v-card-actions class="pa-4">
        <v-spacer />
        <v-btn
          color="grey-darken-1"
          variant="elevated"
          @click="closeRejectDialog"
        >
          <v-icon start>mdi-cancel</v-icon>
          ยกเลิก
        </v-btn>
        <v-btn
          color="error"
          variant="elevated"
          @click="confirmReject"
          :disabled="!rejectReason"
        >
          <v-icon start>mdi-close</v-icon>
          ยืนยันไม่อนุมัติ
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import Swal from 'sweetalert2'

// API Configuration
const API_URL = import.meta.env.VITE_API_BASE_URL

// Selected items
const selectedItems = ref([])

// Dialog states
const approveDialog = ref(false)
const rejectDialog = ref(false)
const approveReason = ref('')
const rejectReason = ref('')

// Loading state
const loading = ref(false)

// Table headers
const headers = [
  { title: 'รายการ', key: 'title', sortable: true },
  { title: 'เหตุผล', key: 'reason', sortable: false },
  { title: 'สถานะ', key: 'status', sortable: true, align: 'center' }
]

// Table data
const items = ref([])

// Fetch data from API
const fetchData = async () => {
  loading.value = true
  try {
    const response = await fetch(`${API_URL}/itcase03`)
    
    if (!response.ok) {
      throw new Error('Failed to fetch data')
    }
    
    const result = await response.json()
    console.log('API Response:', result)
    
    if (result.data && Array.isArray(result.data)) {
      items.value = result.data.map(item => ({
        id: item.id,
        title: item.title,
        status: item.status || 'pending',
        reason: item.reason || '',
        createdAt: item.created_at || new Date()
      }))
    }
    
  } catch (error) {
    console.error('Fetch error:', error)
    await Swal.fire({
      icon: 'error',
      title: 'เกิดข้อผิดพลาด!',
      text: 'ไม่สามารถโหลดข้อมูลรายการได้',
      confirmButtonColor: '#F44336',
      confirmButtonText: 'ตกลง'
    })
    items.value = []
  } finally {
    loading.value = false
  }
}

// Fetch data on component mount
onMounted(() => {
  fetchData()
})

// Methods
const getStatusColor = (status) => {
  switch (status) {
    case 'approved':
      return 'success'
    case 'rejected':
      return 'error'
    case 'pending':
      return 'warning'
    default:
      return 'grey'
  }
}

const getStatusText = (status) => {
  switch (status) {
    case 'approved':
      return 'อนุมัติ'
    case 'rejected':
      return 'ไม่อนุมัติ'
    case 'pending':
      return 'รอดำเนินการ'
    default:
      return status
  }
}

const openApproveDialog = () => {
  if (selectedItems.value.length === 0) return
  approveDialog.value = true
}

const closeApproveDialog = () => {
  approveDialog.value = false
  approveReason.value = ''
}

const confirmApprove = async () => {
  const itemCount = selectedItems.value.length
  
  // Store reason before closing dialog
  const reasonToUse = approveReason.value
  
  // Close dialog first
  closeApproveDialog()
  
  // Show confirmation dialog
  const result = await Swal.fire({
    title: 'ยืนยันการอนุมัติ',
    text: `คุณต้องการอนุมัติรายการที่เลือก (${itemCount} รายการ) ใช่หรือไม่?`,
    icon: 'question',
    showCancelButton: true,
    confirmButtonColor: '#4CAF50',
    cancelButtonColor: '#9E9E9E',
    confirmButtonText: 'อนุมัติ',
    cancelButtonText: 'ยกเลิก',
    backdrop: true,
    allowOutsideClick: false,
    zIndex: 99999
  })
  
  if (result.isConfirmed) {
    try {
      // Prepare approve data
      const approveData = {
        action: "approved",
        itemIds: selectedItems.value.map(item => {
          // Handle both cases: item could be an object or just an ID
          return typeof item === 'object' ? item.id : item
        }),
        reason: reasonToUse
      }
      
      console.log('Approve Data:', approveData)
      
      // Send API request
      const response = await fetch(`${API_URL}/itcase03`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(approveData)
      })
      
      if (!response.ok) {
        throw new Error('Failed to approve items')
      }
      
      const result = await response.json()
      console.log('Approve Response:', result)
      
      // Update status of selected items to approved
      selectedItems.value.forEach(item => {
        const itemId = typeof item === 'object' ? item.id : item
        const index = items.value.findIndex(i => i.id === itemId)
        if (index !== -1) {
          items.value[index].status = 'approved'
          if (reasonToUse) {
            items.value[index].reason = `${reasonToUse}`
          }
        }
      })
      
      selectedItems.value = []
      
      // Show success message
      Swal.fire({
        icon: 'success',
        title: 'อนุมัติสำเร็จ!',
        text: `อนุมัติ ${itemCount} รายการเรียบร้อยแล้ว`,
        confirmButtonColor: '#4CAF50',
        confirmButtonText: 'ตกลง',
        timer: 2000,
        timerProgressBar: true,
        backdrop: true,
        allowOutsideClick: false,
        zIndex: 99999
      })
      
    } catch (error) {
      console.error('Approve error:', error)
      Swal.fire({
        icon: 'error',
        title: 'เกิดข้อผิดพลาด!',
        text: error.message || 'Failed to approve items',
        confirmButtonColor: '#F44336',
        confirmButtonText: 'ตกลง',
        backdrop: true,
        allowOutsideClick: false,
        zIndex: 99999
      })
    }
  }
}

const openRejectDialog = () => {
  if (selectedItems.value.length === 0) return
  rejectDialog.value = true
}

const closeRejectDialog = () => {
  rejectDialog.value = false
  rejectReason.value = ''
}

const confirmReject = async () => {
  if (!rejectReason.value) return
  
  const itemCount = selectedItems.value.length
  
  // Store reason before closing dialog
  const reasonToUse = rejectReason.value
  
  // Close dialog first
  closeRejectDialog()
  //add Bug Fixing
  // Show confirmation dialog
  const result = await Swal.fire({
    title: 'ยืนยันการไม่อนุมัติ',
    text: `คุณต้องการไม่อนุมัติรายการที่เลือก (${itemCount} รายการ) ใช่หรือไม่?`,
    icon: 'question',
    showCancelButton: true,
    confirmButtonColor: '#F44336',
    cancelButtonColor: '#9E9E9E',
    confirmButtonText: 'ไม่อนุมัติ',
    cancelButtonText: 'ยกเลิก'
  })
  
  if (result.isConfirmed) {
    try {
      // Prepare reject data
      const rejectData = {
        action: "rejected",
        itemIds: selectedItems.value.map(item => {
          // Handle both cases: item could be an object or just an ID
          return typeof item === 'object' ? item.id : item
        }),
        reason: reasonToUse
      }
      
      console.log('Reject Data:', rejectData)
      
      // Send API request
      const response = await fetch(`${API_URL}/itcase03`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(rejectData)
      })
      
      if (!response.ok) {
        throw new Error('Failed to reject items')
      }
      
      const result = await response.json()
      console.log('Reject Response:', result)
      
      // Update status of selected items to rejected
      selectedItems.value.forEach(item => {
        const itemId = typeof item === 'object' ? item.id : item
        const index = items.value.findIndex(i => i.id === itemId)
        if (index !== -1) {
          items.value[index].status = 'rejected'
          items.value[index].reason = `${reasonToUse}`
        }
      })
      
      selectedItems.value = []
      
      // Show success message
      Swal.fire({
        icon: 'error',
        title: 'ไม่อนุมัติสำเร็จ!',
        text: `ไม่อนุมัติ ${itemCount} รายการเรียบร้อยแล้ว`,
        confirmButtonColor: '#F44336',
        confirmButtonText: 'ตกลง',
        timer: 2000,
        timerProgressBar: true
      })
      
    } catch (error) {
      console.error('Reject error:', error)
      Swal.fire({
        icon: 'error',
        title: 'เกิดข้อผิดพลาด!',
        text: error.message || 'Failed to reject items',
        confirmButtonColor: '#F44336',
        confirmButtonText: 'ตกลง'
      })
    }
  }
}
</script>