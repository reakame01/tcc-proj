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
import { ref } from 'vue'

// Selected items
const selectedItems = ref([])

// Dialog states
const approveDialog = ref(false)
const rejectDialog = ref(false)
const approveReason = ref('')
const rejectReason = ref('')

// Table headers
const headers = [
  { title: 'รายการ', key: 'item', sortable: true },
  { title: 'เหตุผล', key: 'reason', sortable: false },
  { title: 'สถานะ', key: 'status', sortable: true, align: 'center' }
]

// Table data
const items = ref([
  {
    id: 1,
    item: 'คำขออนุมัติงบประมาณโครงการ A',
    reason: 'ต้องการงบประมาณสำหรับจัดซื้ออุปกรณ์คอมพิวเตอร์',
    status: 'pending'
  },
  {
    id: 2,
    item: 'คำขออนุมัติการลาพักผ่อน',
    reason: 'ต้องการลาพักผ่อนไปพักผ่อนที่จังหวัดภูเก็ต',
    status: 'approved'
  },
  {
    id: 3,
    item: 'คำขออนุมัติทำงานล่วงเวลา',
    reason: 'ต้องการทำงานล่วงเวลาเพื่อเร่งดำเนินโครงการ',
    status: 'rejected'
  },
  {
    id: 4,
    item: 'คำขออนุมัติเปลี่ยนแปลนการทำงาน',
    reason: 'ต้องการเปลี่ยนแปลนเพื่อดูแลครอบครัว',
    status: 'pending'
  },
  {
    id: 5,
    item: 'คำขออนุมัติใช้รถยนต์',
    reason: 'ต้องการใช้รถยนต์ไปประชุมที่สำนักงานใหญ่',
    status: 'pending'
  }
])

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

const confirmApprove = () => {
  const itemCount = selectedItems.value.length
  
  // Show confirmation dialog
  if (confirm(`คุณต้องการอนุมัติรายการที่เลือก (${itemCount} รายการ) ใช่หรือไม่?`)) {
    // Update status of selected items to approved
    selectedItems.value.forEach(item => {
      const index = items.value.findIndex(i => i.id === item)
      if (index !== -1) {
        items.value[index].status = 'approved'
        if (approveReason.value) {
          items.value[index].reason += `\n\nเหตุผลการอนุมัติ: ${approveReason.value}`
        }
      }
    })
    
    closeApproveDialog()
    selectedItems.value = []
    
    // Show success message
    alert(`อนุมัติ ${itemCount} รายการเรียบร้อยแล้ว`)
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

const confirmReject = () => {
  if (!rejectReason.value) return
  
  const itemCount = selectedItems.value.length
  
  // Show confirmation dialog
  if (confirm(`คุณต้องการไม่อนุมัติรายการที่เลือก (${itemCount} รายการ) ใช่หรือไม่?`)) {
    // Update status of selected items to rejected
    selectedItems.value.forEach(item => {
      const index = items.value.findIndex(i => i.id === item)
      if (index !== -1) {
        items.value[index].status = 'rejected'
        items.value[index].reason += `\n\nเหตุผลการไม่อนุมัติ: ${rejectReason.value}`
      }
    })
    
    closeRejectDialog()
    selectedItems.value = []
    
    // Show success message
    alert(`ไม่อนุมัติ ${itemCount} รายการเรียบร้อยแล้ว`)
  }
}
</script>