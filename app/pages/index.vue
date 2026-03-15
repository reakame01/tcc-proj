<template>
  <div class="pa-4">
    <default-layout>
      <!-- ITCase Overview Card -->
      <v-card class="mt-6" elevation="3">
        <v-card-title class="text-h5 mb-4">
          <v-icon class="mr-2" color="primary">mdi-application-cog</v-icon>
          ITCase Systems Overview
        </v-card-title>
        
        <v-card-text>
          <v-row>
            <!-- ITCase01 -->
            <v-col cols="12" md="6" lg="4">
              <v-card variant="outlined" class="mb-4">
                <v-card-title class="text-h6">
                  <v-icon class="mr-2" color="blue">mdi-numeric-1-circle</v-icon>
                  ITCase01 - Data Table
                </v-card-title>
                <v-card-text>
                  <p><strong>ระบบ:</strong> ตารางข้อมูลบุคคล</p>
                  <p><strong>ฟีเจอร์:</strong></p>
                  <ul>
                    <li>แสดงข้อมูลบุคคลในตาราง</li>
                    <li>เพิ่มข้อมูลบุคคลใหม่</li>
                    <li>ดูรายละเอียดข้อมูล</li>
                    <li>คำนวณอายุอัตโนมัติ</li>
                    <li>API integration (GET/POST)</li>
                    <li>จัดเรียงและค้นหาข้อมูล</li>
                    <li>ฟอร์ม validation</li>
                  </ul>
                </v-card-text>
              </v-card>
            </v-col>
            
            <!-- ITCase02 -->
            <v-col cols="12" md="6" lg="4">
              <v-card variant="outlined" class="mb-4">
                <v-card-title class="text-h6">
                  <v-icon class="mr-2" color="green">mdi-numeric-2-circle</v-icon>
                  ITCase02 - Login System
                </v-card-title>
                <v-card-text>
                  <p><strong>ระบบ:</strong> ระบบล็อกอินและสมัครสมาชิก</p>
                  <p><strong>ฟีเจอร์:</strong></p>
                  <ul>
                    <li>ฟอร์มล็อกอินด้วย username/password</li>
                    <li>ฟอร์มสมัครสมาชิก</li>
                    <li>แสดง/ซ่อนรหัสผ่าน</li>
                    <li>ยืนยันรหัสผ่าน</li>
                    <li>API integration (POST login/register)</li>
                    <li>JWT token storage</li>
                    <li>ฟอร์ม validation</li>
                  </ul>
                </v-card-text>
              </v-card>
            </v-col>
            
            <!-- ITCase03 -->
            <v-col cols="12" md="6" lg="4">
              <v-card variant="outlined" class="mb-4">
                <v-card-title class="text-h6">
                  <v-icon class="mr-2" color="orange">mdi-numeric-3-circle</v-icon>
                  ITCase03 - Approval System
                </v-card-title>
                <v-card-text>
                  <p><strong>ระบบ:</strong> ระบบอนุมัติรายการ</p>
                  <p><strong>ฟีเจอร์:</strong></p>
                  <ul>
                    <li>แสดงรายการที่ต้องอนุมัติ</li>
                    <li>เลือกรายการหลายรายการ</li>
                    <li>อนุมัติ/ไม่อนุมัติรายการ</li>
                    <li>บันทึกเหตุผลการอนุมัติ</li>
                    <li>แสดงสถานะ (รอดำเนินการ/อนุมัติ/ไม่อนุมัติ)</li>
                    <li>API integration (GET/POST)</li>
                    <li>Real-time status update</li>
                  </ul>
                </v-card-text>
              </v-card>
            </v-col>
            
            <!-- ITCase04 -->
            <v-col cols="12" md="6" lg="4">
              <v-card variant="outlined" class="mb-4">
                <v-card-title class="text-h6">
                  <v-icon class="mr-2" color="red">mdi-numeric-4-circle</v-icon>
                  ITCase04 - Registration Form
                </v-card-title>
                <v-card-text>
                  <p><strong>ระบบ:</strong> ฟอร์มลงทะเบียน</p>
                  <p><strong>ฟีเจอร์:</strong></p>
                  <ul>
                    <li>ฟอร์มลงทะเบียนแบบสมบูรณ์</li>
                    <li>อัปโหลดรูปโปรไฟล์</li>
                    <li>เลือกวันเกิดด้วย date picker</li>
                    <li>เลือกอาชีพจาก API</li>
                    <li>เลือกเพศ (Male/Female)</li>
                    <li>แปลงรูปเป็น base64</li>
                    <li>API integration (GET/POST)</li>
                    <li>ฟอร์ม validation ครบถ้วน</li>
                  </ul>
                </v-card-text>
              </v-card>
            </v-col>
            
            <!-- ITCase05 -->
            <v-col cols="12" md="6" lg="4">
              <v-card variant="outlined" class="mb-4">
                <v-card-title class="text-h6">
                  <v-icon class="mr-2" color="purple">mdi-numeric-5-circle</v-icon>
                  ITCase05 - Queue Management System
                </v-card-title>
                <v-card-text>
                  <p><strong>ระบบ:</strong> ระบบจัดการคิว</p>
                  <p><strong>ฟีเจอร์:</strong></p>
                  <ul>
                    <li>แสดงหมายเลขคิวปัจจุบัน</li>
                    <li>รับบัตรคิว (Next Queue)</li>
                    <li>ล้างคิว (Reset)</li>
                    <li>แสดงหน้าจอแสดงผลคิว</li>
                    <li>API integration (GET/POST)</li>
                    <li>Queue history tracking</li>
                    <li>Real-time queue updates</li>
                  </ul>
                </v-card-text>
              </v-card>
            </v-col>
            
            <!-- ITCase06 -->
            <v-col cols="12" md="6" lg="4">
              <v-card variant="outlined" class="mb-4">
                <v-card-title class="text-h6">
                  <v-icon class="mr-2" color="teal">mdi-numeric-6-circle</v-icon>
                  ITCase06 - Product Code Management
                </v-card-title>
                <v-card-text>
                  <p><strong>ระบบ:</strong> จัดการรหัสสินค้าและบาร์โค้ด</p>
                  <p><strong>ฟีเจอร์:</strong></p>
                  <ul>
                    <li>เพิ่ม/ลบ รหัสสินค้า</li>
                    <li>สร้างบาร์โค้ดอัตโนมัติ</li>
                    <li>จัดรูปแบบรหัสสินค้า</li>
                    <li>แสดงรายการในตาราง</li>
                    <li>API integration (GET/POST/DELETE)</li>
                    <li>JsBarcode library</li>
                    <li>Product code validation</li>
                  </ul>
                </v-card-text>
              </v-card>
            </v-col>
            
            <!-- ITCase07 -->
            <v-col cols="12" md="6" lg="4">
              <v-card variant="outlined" class="mb-4">
                <v-card-title class="text-h6">
                  <v-icon class="mr-2" color="indigo">mdi-numeric-7-circle</v-icon>
                  ITCase07 - Product Code Management (QR Code)
                </v-card-title>
                <v-card-text>
                  <p><strong>ระบบ:</strong> จัดการรหัสสินค้าและ QR Code</p>
                  <p><strong>ฟีเจอร์:</strong></p>
                  <ul>
                    <li>เพิ่ม/ลบ รหัสสินค้า</li>
                    <li>สร้าง QR Code จริง</li>
                    <li>แสดง QR Code ใน Dialog</li>
                    <li>จัดรูปแบบรหัสสินค้า</li>
                    <li>API integration (GET/POST/DELETE)</li>
                    <li>QRCode library</li>
                    <li>Product code validation</li>
                  </ul>
                </v-card-text>
              </v-card>
            </v-col>
            
            <!-- ITCase08 -->
            <v-col cols="12" md="6" lg="4">
              <v-card variant="outlined" class="mb-4">
                <v-card-title class="text-h6">
                  <v-icon class="mr-2" color="pink">mdi-numeric-8-circle</v-icon>
                  ITCase08 - Exam Management System
                </v-card-title>
                <v-card-text>
                  <p><strong>ระบบ:</strong> จัดการข้อสอบ</p>
                  <p><strong>ฟีเจอร์:</strong></p>
                  <ul>
                    <li>เพิ่ม/ลบ ข้อสอบ</li>
                    <li>ดึงข้อสอบทั้งหมด</li>
                    <li>แสดงคำตอบที่ถูกต้อง</li>
                    <li>จัดเรียงหมายเลขข้อสอบ</li>
                    <li>API integration (GET/POST/DELETE)</li>
                    <li>Form validation</li>
                    <li>Empty state handling</li>
                  </ul>
                </v-card-text>
              </v-card>
            </v-col>
            
            <!-- ITCase09 -->
            <v-col cols="12" md="6" lg="4">
              <v-card variant="outlined" class="mb-4">
                <v-card-title class="text-h6">
                  <v-icon class="mr-2" color="cyan">mdi-numeric-9-circle</v-icon>
                  ITCase09 - Social Media Feed
                </v-card-title>
                <v-card-text>
                  <p><strong>ระบบ:</strong> ฟีดโซเชียลมีเดีย</p>
                  <p><strong>ฟีเจอร์:</strong></p>
                  <ul>
                    <li>แสดงโพสต์พร้อมรูปภาพ</li>
                    <li>คอมเมนต์ต่อโพสต์</li>
                    <li>API integration (GET/POST)</li>
                    <li>Real-time comment updates</li>
                    <li>Loading/Empty states</li>
                    <li>Thai date formatting</li>
                    <li>Hardcoded username (Blend 285)</li>
                  </ul>
                </v-card-text>
              </v-card>
            </v-col>
            
            <!-- ITCase10 -->
            <v-col cols="12" md="6" lg="4">
              <v-card variant="outlined" class="mb-4">
                <v-card-title class="text-h6">
                  <v-icon class="mr-2" color="amber">mdi-numeric-10-circle</v-icon>
                  ITCase10 - Examination System
                </v-card-title>
                <v-card-text>
                  <p><strong>ระบบ:</strong> ระบบสอบออนไลน์</p>
                  <p><strong>ฟีเจอร์:</strong></p>
                  <ul>
                    <li>ดึงข้อสอบจาก API</li>
                    <li>ทำข้อสอบแบบ multiple choice</li>
                    <li>คำนวณคะแนนอัตโนมัติ</li>
                    <li>แสดงผลลัพธ์พร้อมเปอร์เซ็นต์</li>
                    <li>API integration (GET)</li>
                    <li>Loading/Empty states</li>
                    <li>Answer validation</li>
                    <li>Retake exam functionality</li>
                  </ul>
                </v-card-text>
              </v-card>
            </v-col>
          </v-row>
        </v-card-text>
      </v-card>
    </default-layout>
  </div>
</template>

<script setup>
// Home page with ITCase overview
</script>
