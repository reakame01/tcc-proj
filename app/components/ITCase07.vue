<template>
  <v-card class="pa-6" elevation="3">
    <v-card-title class="text-h4 mb-4">
      IT Case 07 - Product Code Management System (QR Code Generator)
    </v-card-title>
    
    <v-card-text>
      <!-- Input Section -->
      <v-row class="mb-4">
        <v-col cols="12" md="8">
          <v-text-field
            v-model="productCode"
            label="Product Code"
            variant="outlined"
            prepend-inner-icon="mdi-tag-outline"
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
          <!-- Real QR Code -->
          <div v-if="qrCodeUrl" class="real-qr-code">
            <img :src="qrCodeUrl" alt="QR Code" class="qr-image" />
          </div>
          <div v-else class="loading-qr">
            <v-progress-circular indeterminate color="primary"></v-progress-circular>
            <p class="mt-2">Generating QR Code...</p>
          </div>
          <div class="product-code-display">
            <p class="text-body-1 font-weight-bold">
              Product Code: {{ selectedProductCode }}
            </p>
          </div>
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
import { ref, computed, onMounted } from 'vue'
import QRCode from 'qrcode'
import Swal from 'sweetalert2'

// API Configuration
const API_URL = import.meta.env.VITE_API_BASE_URL

// State
const productCode = ref('')
const products = ref([])
const qrDialog = ref(false)
const deleteDialog = ref(false)
const selectedProductCode = ref('')
const selectedProductId = ref(null)
const qrCodeUrl = ref('')
const loading = ref(false)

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

const fetchProductsQR = async () => {
  loading.value = true
  try {
    const response = await fetch(`${API_URL}/itcase06`)
    
    if (!response.ok) {
      throw new Error('Failed to fetch products')
    }
    
    const result = await response.json()
    console.log('Products Response:', result)
    
    if (result.products && Array.isArray(result.products)) {
      products.value = result.products.map(product => ({
        id: product.id,
        productCode: product.product_code,
      }))
    }
    
  } catch (error) {
    console.error('Fetch products error:', error)
    await Swal.fire({
      icon: 'error',
      title: 'เกิดข้อผิดพลาด!',
      text: 'ไม่สามารถดึงข้อมูลสินค้าได้',
      confirmButtonColor: '#F44336',
      confirmButtonText: 'ตกลง'
    })
  } finally {
    loading.value = false
  }
}

const addProduct = async () => {
  if (!isValidProductCode.value) return
  
  try {
    const response = await fetch(`${API_URL}/itcase06`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        product: productCode.value
      })
    })
    
    const result = await response.json()
    console.log('Add Product Response:', result)
    
    if (!response.ok) {
      if (result.message === 'Product code already exists') {
        await Swal.fire({
          icon: 'warning',
          title: 'รหัสสินค้าซ้ำ!',
          text: 'รหัสสินค้านี้มีอยู่แล้วในระบบ',
          confirmButtonColor: '#FF9800',
          confirmButtonText: 'ตกลง'
        })
        return
      }
      throw new Error(result.message || 'Failed to add product')
    }
    
    // Success - add to local state
    const newProduct = {
      id: result.id,
      productCode: productCode.value,
      createdAt: new Date()
    }
    
    products.value.push(newProduct)
    productCode.value = ''
    
    await Swal.fire({
      icon: 'success',
      title: 'เพิ่มสินค้าสำเร็จ!',
      text: 'เพิ่มรหัสสินค้าเรียบร้อยแล้ว',
      confirmButtonColor: '#4CAF50',
      confirmButtonText: 'ตกลง',
      timer: 2000,
      timerProgressBar: true
    })
    
  } catch (error) {
    console.error('Add product error:', error)
    await Swal.fire({
      icon: 'error',
      title: 'เกิดข้อผิดพลาด!',
      text: error.message || 'ไม่สามารถเพิ่มสินค้าได้ กรุณาลองใหม่',
      confirmButtonColor: '#F44336',
      confirmButtonText: 'ตกลง'
    })
  }
}

const showQRCode = async (item) => {
  selectedProductCode.value = item.productCode
  qrCodeUrl.value = await generateQRCode(item.productCode)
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

const deleteProduct = async () => {
  // Store the ID before closing dialog
  const productIdToDelete = selectedProductId.value
  
  // Close dialog immediately to prevent overlapping
  closeDeleteDialog()
  
  try {
    const response = await fetch(`${API_URL}/itcase06/${productIdToDelete}`, {
      method: 'DELETE'
    })
    
    const result = await response.json()
    console.log('Delete Product Response:', result)
    
    if (!response.ok) {
      if (result.message === 'Product not found') {
        await Swal.fire({
          icon: 'error',
          title: 'ไม่พบสินค้า!',
          text: 'ไม่พบสินค้าที่ต้องการลบในระบบ',
          confirmButtonColor: '#F44336',
          confirmButtonText: 'ตกลง'
        })
        return
      }
      throw new Error(result.message || 'Failed to delete product')
    }
    
    // Success - remove from local state
    const index = products.value.findIndex(p => p.id === productIdToDelete)
    if (index !== -1) {
      products.value.splice(index, 1)
    }
    
    await Swal.fire({
      icon: 'success',
      title: 'ลบสินค้าสำเร็จ!',
      text: 'ลบรหัสสินค้าเรียบร้อยแล้ว',
      confirmButtonColor: '#4CAF50',
      confirmButtonText: 'ตกลง',
      timer: 2000,
      timerProgressBar: true
    })
    
  } catch (error) {
    console.error('Delete product error:', error)
    await Swal.fire({
      icon: 'error',
      title: 'เกิดข้อผิดพลาด!',
      text: error.message || 'ไม่สามารถลบสินค้าได้ กรุณาลองใหม่',
      confirmButtonColor: '#F44336',
      confirmButtonText: 'ตกลง'
    })
  }
}

const generateQRCode = async (text) => {
  try {
    const qrDataUrl = await QRCode.toDataURL(text, {
      width: 200,
      margin: 2,
      color: {
        dark: '#000000',
        light: '#FFFFFF'
      }
    })
    return qrDataUrl
  } catch (err) {
    console.error('Error generating QR:', err)
    return null
  }
}

const getQRBlockClass = (index) => {
  // Mock QR code pattern - random black/white blocks
  const patterns = ['black', 'white']
  return patterns[index % 3 === 0 ? 0 : 1]
}

onMounted(() => {
  fetchProductsQR()
})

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

.real-qr-code {
  width: 200px;
  height: 200px;
  border: 2px solid #333;
  display: flex;
  align-items: center;
  justify-content: center;
  background: white;
  padding: 10px;
}

.qr-image {
  max-width: 100%;
  max-height: 100%;
  border-radius: 4px;
}

.loading-qr {
  width: 200px;
  height: 200px;
  border: 2px solid #333;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: white;
  padding: 20px;
}

.product-code-display {
  margin-top: 15px;
  padding: 10px;
  background-color: #f5f5f5;
  border-radius: 4px;
  border: 1px solid #e0e0e0;
  width: 100%;
}

.v-text-field {
  text-transform: uppercase;
}
</style>