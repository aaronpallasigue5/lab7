<template>
  <div class="fb-body">
    <div class="fb-container">
      <div class="health-check-bar" @click="checkHealth">
        Click to check API Health Status
      </div>

      <div class="fb-card post-box">
        <div class="post-header">
          <div class="avatar">JM</div>
          <span class="placeholder-text">What's your mood, {{ name || 'Aaron' }}?</span>
        </div>
        <div class="post-inputs">
          <input v-model="name" class="fb-input-name" placeholder="Full Name" />
          <textarea v-model="mood" class="fb-textarea" placeholder="Describe how you feel..."></textarea>
        </div>
        <div class="post-actions">
          <button @click="submitMood" class="fb-post-btn">Post Mood</button>
        </div>
        <p v-if="errorMessage" class="error-msg">{{ errorMessage }}</p>
      </div>

      <div class="fb-feed">
        <h3 class="feed-title">Recent Updates</h3>
        <div v-if="moods.length === 0" class="fb-card empty-state">No posts yet. Share your mood!</div>
        <div v-for="m in moods" :key="m.id" class="fb-card feed-item">
          <div class="feed-header">
            <div class="avatar small">{{ m.user_name ? m.user_name.charAt(0).toUpperCase() : 'A' }}</div>
            <div class="user-info">
              <span class="user-name">{{ m.user_name }}</span>
              <span class="post-date">{{ m.created_at || 'Just now' }} · 🌎</span>
            </div>
          </div>
          <div class="feed-content">
            <p>Feeling <span class="mood-highlight">{{ m.message }}</span></p>
            <div v-if="m.ai_response" class="ai-reply">🤖 <b>AI Response:</b> {{ m.ai_response }}</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import api from "../services/api"; 

export default {
  data() {
    return { 
      name: "", 
      mood: "", 
      moods: [], 
      errorMessage: "" 
    };
  },
  methods: {
    async submitMood() {
      console.log("User mood value:", moodValue);


      // 🔴 BUG #1 - Intentional ReferenceError (PART 1)
      // I-uncomment ang line sa ibaba para sa screenshot ng bug
      // console.log("User mood value:", moodValue); 

      console.log("User clicked submit button");
      console.log("Name entered:", this.name);
      console.log("Mood value entered:", this.mood);

      // --- SQL INJECTION TEST (PART 3) ---
      // Try entering: ' OR 1=1 --
      if (!this.name || !this.mood) { 
        this.errorMessage = "Fill both fields"; 
        return; 
      }

      try {
        const response = await api.post("/mood", { 
          full_name: this.name, 
          mood_text: this.mood 
        });
        
        // --- NETWORK ANALYSIS (PART 2) ---
        console.log("API response status:", response.status);

        this.name = ""; 
        this.mood = ""; 
        this.errorMessage = "";
        this.loadMoods(); 
      } catch (err) {
        // I-capture ang SQL Errors (Bug #3) at Credentials Errors (Bug #2)
        this.errorMessage = "Error submitting mood. Please check backend console.";
        console.error("Post Error Log:", err.response ? err.response.data : err);
      }
    },

    async loadMoods() {
      try {
        const res = await api.get("/mood");
        this.moods = res.data;
        console.log("Moods loaded successfully. Status: 200 OK");
      } catch (err) { 
        console.error("Load Error (Check if table exists):", err); 
      }
    },

    // --- SYSTEM HEALTH CHECK (PART 4) ---
    async checkHealth() {
      try {
        const res = await api.get("/health");
        alert(`API Status: ${res.data.status} - ${res.data.message}`);
      } catch (err) {
        alert("API is Offline or Health Endpoint not found");
      }
    }
  },
  mounted() { 
    this.loadMoods(); 
  }
};
</script>

<style scoped>
/* Idinagdag na style para sa Health Check Bar */
.health-check-bar {
  background: #e7f3ff;
  color: #1877f2;
  text-align: center;
  padding: 10px;
  border-radius: 8px;
  margin-bottom: 15px;
  cursor: pointer;
  font-weight: bold;
  font-size: 14px;
}
.health-check-bar:hover { background: #dbeaff; }

/* Existing Styles */
.fb-body { background: #f0f2f5; min-height: 100vh; padding: 20px; font-family: Helvetica, Arial, sans-serif; }
.fb-container { max-width: 500px; margin: 0 auto; }
.fb-card { background: white; border-radius: 8px; padding: 16px; margin-bottom: 16px; box-shadow: 0 1px 2px rgba(0,0,0,0.1); }
.post-header { display: flex; align-items: center; gap: 10px; margin-bottom: 12px; }
.avatar { width: 40px; height: 40px; background: #1877f2; color: white; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: bold; }
.avatar.small { width: 30px; height: 30px; font-size: 12px; }
.placeholder-text { color: #65676b; font-size: 17px; }
.fb-input-name, .fb-textarea { width: 100%; border: 1px solid #dddfe2; border-radius: 6px; padding: 10px; margin-bottom: 8px; box-sizing: border-box; font-size: 14px; }
.fb-textarea { min-height: 80px; resize: none; }
.fb-post-btn { width: 100%; background: #1877f2; color: white; border: none; border-radius: 6px; padding: 10px; font-weight: bold; cursor: pointer; font-size: 15px; }
.fb-post-btn:hover { background: #166fe5; }
.feed-title { font-size: 18px; color: #65676b; margin: 20px 0 10px 0; }
.user-name { font-weight: bold; color: #050505; }
.post-date { font-size: 12px; color: #65676b; }
.feed-content { margin-top: 10px; font-size: 15px; }
.mood-highlight { font-weight: bold; color: #1877f2; }
.ai-reply { background: #f0f2f5; padding: 10px; border-radius: 8px; margin-top: 10px; font-size: 14px; border-left: 4px solid #1877f2; color: #050505; }
.error-msg { color: #f02849; text-align: center; font-size: 13px; margin-top: 8px; }
.empty-state { text-align: center; color: #65676b; }
</style>