<template>
  <v-card class="pa-6  social-feed" elevation="3">
    <!-- Green Header Bar -->
    <v-card-title class="text-h4 mb-4">
      IT Case 09 - Social Media Feed
    </v-card-title>
    <!-- White Card Container -->
    <div class="post-container">
      <!-- Loading State -->
      <div v-if="loading" class="loading-container">
        <v-progress-circular indeterminate color="primary"></v-progress-circular>
        <p class="mt-4">กำลังโหลดข้อมูล...</p>
      </div>
      
      <!-- Posts List -->
      <div v-else-if="posts.length > 0">
        <div 
          v-for="post in posts" 
          :key="post.id"
          class="post-card"
        >
          <!-- User Info -->
          <div class="post-header">
            <div class="user-avatar">{{ post.username.charAt(0).toUpperCase() }}</div>
            <div class="user-info">
              <div class="username">{{ post.username }}</div>
              <div class="post-time">{{ formatDate(post.createdAt) }}</div>
            </div>
          </div>

          <!-- Post Image -->
          <div class="post-image">
            <img 
              :src="post.imageUrl" 
              :alt="`Post by ${post.username}`"
              class="post-img"
            />
          </div>

          <!-- Comment Section -->
          <div class="comment-section">
            <!-- Comment Input -->
            <div class="comment-input-container">
              <div class="comment-avatar">B</div>
              <input
                v-model="newComment"
                @keyup.enter="addComment(post.id)"
                placeholder="Comment"
                class="comment-input"
              />
              <button
                @click="addComment(post.id)"
                class="send-button"
                :disabled="!newComment.trim()"
              >
                <v-icon size="20">mdi-send</v-icon>
              </button>
            </div>

            <!-- Comments List -->
            <div class="comments-list">
              <!-- Existing Comments -->
              <div 
                v-for="comment in comments[post.id] || []" 
                :key="comment.id"
                class="comment-card"
              >
                <div class="comment-avatar">{{ comment.username.charAt(0).toUpperCase() }}</div>
                <div class="comment-content">
                  <div class="comment-username">{{ comment.username }}</div>
                  <div class="comment-text">{{ formatDate(new Date(comment.created_at))}}</div>
                  <div class="comment-time">{{ comment.message  }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Empty State -->
      <div v-else class="empty-state">
        <v-icon size="64" color="grey-lighten-1" class="mb-4">
          mdi-image-multiple
        </v-icon>
        <h3 class="text-h6 mb-2">ยังไม่มีโพสต์</h3>
        <p class="text-grey-darken-1">ไม่มีโพสต์ให้แสดงในขณะนี้</p>
      </div>
    </div>
  </v-card>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import Swal from 'sweetalert2'

// API Configuration
const API_URL = import.meta.env.VITE_API_BASE_URL

// State
const posts = ref([])
const loading = ref(false)
const newComment = ref('')
const comments = ref({}) // Store comments per post
let commentId = 1

// API Methods
const fetchPosts = async () => {
  loading.value = true
  try {
    const response = await fetch(`${API_URL}/itcase09`)
    
    if (!response.ok) {
      throw new Error('Failed to fetch posts')
    }
    
    const result = await response.json()
    console.log('Posts Response:', result)
    
    if (result.data && Array.isArray(result.data)) {
      posts.value = result.data.map(post => ({
        id: post.id,
        username: post.username,
        imageUrl: post.image_url,
        createdAt: new Date(post.created_at),
        comments: post.comments || []
      }))
      
      // Initialize comments state for each post
      posts.value.forEach(post => {
        comments.value[post.id] = post.comments
      })
    }
    
  } catch (error) {
    console.error('Fetch posts error:', error)
    await Swal.fire({
      icon: 'error',
      title: 'เกิดข้อผิดพลาด!',
      text: 'ไม่สามารถโหลดข้อมูลโพสต์ได้',
      confirmButtonColor: '#F44336',
      confirmButtonText: 'ตกลง'
    })
  } finally {
    loading.value = false
  }
}

// Methods
const addComment = async (postId) => {
  const commentText = newComment.value.trim()
  if (!commentText) return
  
  try {
    const response = await fetch(`${API_URL}/itcase09/${postId}/comment`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        Username: 'Blend 285',
        Message: commentText
      })
    })
    
    const result = await response.json()
    console.log('Add Comment Response:', result)
    
    if (!response.ok) {
      throw new Error(result.message || 'Failed to add comment')
    }
    
    // Success - add comment to local state
    const newCommentObj = {
      id: result.id,
      username: 'Blend 285',
      message: commentText,
      created_at: new Date().toISOString()
    }
    
    if (!comments.value[postId]) {
      comments.value[postId] = []
    }
    
    comments.value[postId].push(newCommentObj)
    newComment.value = ''
    
  } catch (error) {
    console.error('Add comment error:', error)
    await Swal.fire({
      icon: 'error',
      title: 'เกิดข้อผิดพลาด!',
      text: error.message || 'ไม่สามารถเพิ่มคอมเมนต์ได้ กรุณาลองใหม่',
      confirmButtonColor: '#F44336',
      confirmButtonText: 'ตกลง'
    })
  }
}

// Utility Functions
const formatDate = (date) => {
  if (!date) return ''
  
  const options = { 
    day: 'numeric', 
    month: 'short', 
    year: 'numeric', 
    hour: '2-digit', 
    minute: '2-digit' 
  }
  
  return new Intl.DateTimeFormat('th-TH', options).format(date)
}

// Initialize posts on component mount
onMounted(() => {
  fetchPosts()
})
</script>

<style scoped>
.social-feed {
  min-height: 100vh;
}

/* Header Bar */
.header-bar {
  background-color: #4CAF50;
  padding: 16px;
  text-align: center;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.header-title {
  color: white;
  margin: 0;
  font-size: 20px;
  font-weight: 600;
}

/* Post Container */
.post-container {
  max-width: 600px;
  margin: 20px auto;
  padding: 0 16px;
}

.post-card {
  background-color: white;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  border: 1px solid #e0e0e0;
  overflow: hidden;
}

/* Post Header */
.post-header {
  display: flex;
  align-items: center;
  padding: 16px;
  gap: 12px;
}

.user-avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background-color: #2196F3;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
  font-size: 16px;
}

.user-info {
  flex: 1;
}

.username {
  font-weight: 600;
  font-size: 15px;
  color: #333;
}

.post-time {
  font-size: 13px;
  color: #666;
  margin-top: 2px;
}

/* Post Image */
.post-image {
  width: 100%;
}

.post-img {
  width: 100%;
  height: auto;
  display: block;
}

/* Comment Section */
.comment-section {
  padding: 16px;
  border-top: 1px solid #e0e0e0;
}

.comment-input-container {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
}

.comment-avatar {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background-color: #2196F3;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
  font-size: 14px;
  flex-shrink: 0;
}

.comment-input {
  flex: 1;
  padding: 12px 16px;
  border: 1px solid #e0e0e0;
  border-radius: 20px;
  font-size: 14px;
  outline: none;
  transition: border-color 0.2s;
}

.comment-input:focus {
  border-color: #2196F3;
}

.comment-input::placeholder {
  color: #999;
}

/* Comments List */
.comments-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.comment-card {
  display: flex;
  gap: 12px;
  padding: 12px 0;
}

.comment-content {
  flex: 1;
}

.comment-username {
  font-weight: 600;
  font-size: 14px;
  color: #333;
  margin-bottom: 4px;
}

.comment-text {
  font-size: 14px;
  color: #555;
  line-height: 1.4;
}

/* Send Button */
.send-button {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: none;
  background-color: #2196F3;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.2s ease;
  flex-shrink: 0;
}

.send-button:hover:not(:disabled) {
  background-color: #1976D2;
  transform: scale(1.05);
}

.send-button:disabled {
  background-color: #ccc;
  cursor: not-allowed;
  opacity: 0.6;
}

.send-button:active:not(:disabled) {
  transform: scale(0.95);
}

/* Loading State */
.loading-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 60px 20px;
  text-align: center;
}

/* Empty State */
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 60px 20px;
  text-align: center;
}

/* Responsive */
@media (max-width: 768px) {
  .post-container {
    margin: 16px auto;
    padding: 0 12px;
  }
  
  .header-title {
    font-size: 18px;
  }
  
  .post-header {
    padding: 12px;
  }
  
  .comment-section {
    padding: 12px;
  }
}
</style>