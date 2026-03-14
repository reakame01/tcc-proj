<template>
  <v-card class="pa-6  social-feed" elevation="3">
    <!-- Green Header Bar -->
    <v-card-title class="text-h4 mb-4">
      IT Case 09 - Social Media Feed
    </v-card-title>
    <!-- White Card Container -->
    <div class="post-container">
      <!-- Post Section -->
      <div class="post-card">
        <!-- User Info -->
        <div class="post-header">
          <div class="user-avatar">C</div>
          <div class="user-info">
            <div class="username">Change can</div>
            <div class="post-time">16 October 2021 16:00</div>
          </div>
        </div>

        <!-- Post Image -->
        <div class="post-image">
          <img 
            src="https://img.equipmentworld.com/files/base/randallreilly/all/image/2013/04/eqw.puppies.png?auto=format%2Ccompress&dpr=2&fit=max&q=70&w=700" 
            alt="Post image"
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
              @keyup.enter="addComment"
              placeholder="Comment"
              class="comment-input"
            />
            <button
              @click="addComment"
              class="send-button"
              :disabled="!newComment.trim()"
            >
              <v-icon size="20">mdi-send</v-icon>
            </button>
          </div>

          <!-- Comments List -->
          <div class="comments-list">
            <!-- Existing Comment -->
            <div class="comment-card">
              <div class="comment-avatar">B</div>
              <div class="comment-content">
                <div class="comment-username">Blend 285</div>
                <div class="comment-text">have a good day</div>
              </div>
            </div>

            <!-- New Comments -->
            <div 
              v-for="comment in comments" 
              :key="comment.id"
              class="comment-card"
            >
              <div class="comment-avatar">B</div>
              <div class="comment-content">
                <div class="comment-username">Blend 285</div>
                <div class="comment-text">{{ comment.text }}</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </v-card>
</template>

<script setup>
import { ref } from 'vue'

// State
const newComment = ref('')
const comments = ref([])
let commentId = 1

// Methods
const addComment = () => {
  if (newComment.value.trim()) {
    comments.value.push({
      id: commentId++,
      text: newComment.value.trim(),
      timestamp: new Date()
    })
    newComment.value = ''
    console.log('New comment added:', comments.value[comments.value.length - 1])
  }
}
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