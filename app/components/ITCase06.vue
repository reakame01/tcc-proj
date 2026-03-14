<template>
  <v-card class="pa-6" elevation="3">
    <v-card-title class="text-h4 mb-4">
      Product Code Management System
    </v-card-title>
    
    <v-card-text>
      <!-- Input Section -->
      <v-row class="mb-4">
        <v-col cols="12" md="8">
          <v-text-field
            v-model="productCode"
            label="Product Code"
            variant="outlined"
            prepend-inner-icon="mdi-barcode"
            placeholder="xxxxx-xxxxx-xxxxx-xxxxx-xxxxx-xxxxx"
            :rules="[
              v => !!v || 'Please enter product code',
              v => /^[A-Z0-9]{5}-[A-Z0-9]{5}-[A-Z0-9]{5}-[A-Z0-9]{5}-[A-Z0-9]{5}-[A-Z0-9]{5}$/.test(v) || 'Product code must be xxxxx-xxxxx-xxxxx-xxxxx-xxxxx-xxxxx'
            ]"
            @keyup="formatProductCode"
            maxlength="36"
          />
        </v-col>
        <v-col cols="12" md="4">
          <v-btn
            color="primary"
            variant="elevated"
            size="large"
            @click="addProduct"
            :disabled="!isValidProductCode"
            block
          >
            <v-icon start>mdi-plus</v-icon>
            Add
          </v-btn>
        </v-col>
      </v-row>

      <!-- Data Table -->
      <v-data-table
        :headers="headers"
        :items="products"
        item-value="id"
        class="elevation-1"
      >
        <template v-slot:item.productCode="{ item }">
          <span class="font-weight-mono">{{ item.productCode }}</span>
        </template>
        
        <template v-slot:item.view="{ item }">
          <v-btn
            color="info"
            variant="outlined"
            size="small"
            @click="showQRCode(item)"
          >
            <v-icon start>mdi-qrcode</v-icon>
            QR
          </v-btn>
        </template>
        
        <template v-slot:item.actions="{ item }">
          <v-btn
            color="error"
            variant="outlined"
            size="small"
            @click="confirmDelete(item)"
          >
            <v-icon start>mdi-delete</v-icon>
            Delete
          </v-btn>
        </template>
      </v-data-table>
    </v-card-text>
  </v-card>

  <!-- QR Code Dialog -->
  <v-dialog v-model="qrDialog" max-width="400px">
    <v-card>
      <v-card-title class="text-h5 pa-4 bg-info white--text">
        <v-icon class="mr-2">mdi-qrcode</v-icon>
        QR Code
      </v-card-title>
      
      <v-card-text class="pa-6 text-center">
        <div class="qr-code-container">
          <!-- Mock QR Code -->
          <div class="mock-qr-code">
            <div class="qr-pattern">
              <div v-for="i in 25" :key="i" class="qr-block" :class="getQRBlockClass(i)"></div>
            </div>
          </div>
          <br>
          <p class="text-body-2 text-grey-darken-1">
            Product Code: {{ selectedProductCode }}
          </p>
        </div>
      </v-card-text>
      
      <v-card-actions class="pa-4">
        <v-spacer />
        <v-btn
          color="info"
          variant="elevated"
          @click="closeQRDialog"
        >
          <v-icon start>mdi-close</v-icon>
          Close
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>

  <!-- Delete Confirmation Dialog -->
  <v-dialog v-model="deleteDialog" max-width="400px">
    <v-card>
      <v-card-title class="text-h5 pa-4 bg-error white--text">
        <v-icon class="mr-2">mdi-delete-alert</v-icon>
        Confirm Deletion
      </v-card-title>
      
      <v-card-text class="pa-6">
        <p class="text-body-1">
          Are you sure you want to delete product code:
        </p>
        <p class="text-body-1 font-weight-bold text-error">
          {{ selectedProductCode }}
        </p>
        <p class="text-body-2 text-grey-darken-1 mt-2">
          This action cannot be undone.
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
          Cancel
        </v-btn>
        <v-btn
          color="error"
          variant="elevated"
          @click="deleteProduct"
        >
          <v-icon start>mdi-delete</v-icon>
          Delete
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script setup>
import { ref, computed } from 'vue'

// State
const productCode = ref('')
const products = ref([])
const qrDialog = ref(false)
const deleteDialog = ref(false)
const selectedProductCode = ref('')
const selectedProductId = ref(null)

// Table headers
const headers = [
  { title: 'ID', key: 'id', sortable: true },
  { title: 'Product Code', key: 'productCode', sortable: false },
  { title: 'View', key: 'view', sortable: false },
  { title: 'Delete', key: 'actions', sortable: false }
]

// Computed
const isValidProductCode = computed(() => {
  return /^[A-Z0-9]{5}-[A-Z0-9]{5}-[A-Z0-9]{5}-[A-Z0-9]{5}-[A-Z0-9]{5}-[A-Z0-9]{5}$/.test(productCode.value)
})

// Methods
const formatProductCode = () => {
  // 1. uppercase และลบทุกอย่างที่ไม่ใช่ A-Z0-9 (รวม hyphen ด้วย)
  let value = productCode.value.toUpperCase().replace(/[^A-Z0-9]/g, '')

  // 2. จำกัดแค่ 30 ตัว
  value = value.slice(0, 30)

  // 3. แบ่งเป็นกลุ่มละ 5 แล้วคั่นด้วย -
  value = value.match(/.{1,5}/g)?.join('-') ?? value

  productCode.value = value
}

const addProduct = () => {
  if (!isValidProductCode.value) return
  
  const newProduct = {
    id: products.value.length + 1,
    productCode: productCode.value,
    createdAt: new Date()
  }
  
  products.value.push(newProduct)
  productCode.value = ''
  
  console.log('Product added:', newProduct)
}

const showQRCode = (item) => {
  selectedProductCode.value = item.productCode
  qrDialog.value = true
}

const closeQRDialog = () => {
  qrDialog.value = false
  selectedProductCode.value = ''
}

const confirmDelete = (item) => {
  selectedProductCode.value = item.productCode
  selectedProductId.value = item.id
  deleteDialog.value = true
}

const closeDeleteDialog = () => {
  deleteDialog.value = false
  selectedProductCode.value = ''
  selectedProductId.value = null
}

const deleteProduct = () => {
  const index = products.value.findIndex(p => p.id === selectedProductId.value)
  if (index !== -1) {
    const deletedProduct = products.value.splice(index, 1)[0]
    console.log('Product deleted:', deletedProduct)
  }
  
  closeDeleteDialog()
}

const getQRBlockClass = (index) => {
  // Mock QR code pattern - random black/white blocks
  const patterns = ['black', 'white']
  return patterns[index % 3 === 0 ? 0 : 1]
}
</script>

<style scoped>
.qr-code-container {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.mock-qr-code {
  width: 200px;
  height: 200px;
  border: 2px solid #333;
  display: flex;
  align-items: center;
  justify-content: center;
  background: white;
}

.qr-pattern {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  grid-template-rows: repeat(5, 1fr);
  gap: 2px;
  width: 180px;
  height: 180px;
}

.qr-block {
  width: 100%;
  height: 100%;
}

.qr-block.black {
  background-color: #000;
}

.qr-block.white {
  background-color: #fff;
}

.v-text-field {
  text-transform: uppercase;
}
</style>