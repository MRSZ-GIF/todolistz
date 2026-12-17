<script setup>
import { ref, reactive } from 'vue'

const emit = defineEmits(['add'])

const categories = ['工作', '学习', '生活']
const priorities = [
  { key: 'high', label: '高优先', color: '#dc2626', bg: '#fee2e2' },
  { key: 'medium', label: '中优先', color: '#d97706', bg: '#fef3c7' },
  { key: 'low', label: '低优先', color: '#059669', bg: '#d1fae5' },
]

const categoryIcons = {
  '工作': '💼',
  '学习': '📚',
  '生活': '🏠',
}

const form = reactive({
  text: '',
  category: '工作',
  priority: 'medium',
  date: '今天',
})

const dateOptions = ['今天', '明天', '本周', '下周', '已排期']

const errors = ref({})

const validate = () => {
  errors.value = {}
  if (!form.text.trim()) {
    errors.value.text = '请输入任务内容'
  } else if (form.text.trim().length < 2) {
    errors.value.text = '任务内容至少2个字符'
  }
  return Object.keys(errors.value).length === 0
}

const isSubmitting = ref(false)
const showSuccess = ref(false)

const handleSubmit = () => {
  if (!validate()) return
  isSubmitting.value = true

  setTimeout(() => {
    emit('add', {
      id: Date.now(),
      text: form.text.trim(),
      category: form.category,
      priority: form.priority,
      date: form.date,
      done: false,
    })

    isSubmitting.value = false
    showSuccess.value = true

    setTimeout(() => {
      showSuccess.value = false
      resetForm()
    }, 1500)
  }, 400)
}

const resetForm = () => {
  form.text = ''
  form.category = '工作'
  form.priority = 'medium'
  form.date = '今天'
  errors.value = {}
}
</script>

<template>
  <div class="xinzen-page">
    <div class="bg-blob blob-1"></div>
    <div class="bg-blob blob-2"></div>

    <div class="container">
      <div class="page-header">
        <div class="header-icon">➕</div>
        <div class="header-text">
          <h1>新增任务</h1>
          <p>添加一个新任务到你的清单中</p>
        </div>
      </div>

      <div class="form-card">
        <div class="form-badge">
          <span class="badge-dot"></span>
          <span>新建任务</span>
        </div>

        <form @submit.prevent="handleSubmit" class="task-form">
          <div class="form-group" :class="{ hasError: errors.text }">
            <label class="form-label">
              <span class="label-icon">📝</span>
              任务内容
            </label>
            <div class="input-wrapper">
              <input
                v-model="form.text"
                type="text"
                class="form-input"
                placeholder="例如：完成项目设计文档..."
                maxlength="100"
                autocomplete="off"
              />
              <span class="char-count">{{ form.text.length }}/100</span>
            </div>
            <div v-if="errors.text" class="error-msg">
              <span>⚠️</span>
              {{ errors.text }}
            </div>
          </div>

          <div class="form-row">
            <div class="form-group">
              <label class="form-label">
                <span class="label-icon">📂</span>
                任务分类
              </label>
              <div class="option-grid">
                <button
                  v-for="cat in categories"
                  :key="cat"
                  type="button"
                  class="option-btn category-btn"
                  :class="{ active: form.category === cat }"
                  @click="form.category = cat"
                >
                  <span class="option-icon">{{ categoryIcons[cat] }}</span>
                  <span class="option-label">{{ cat }}</span>
                </button>
              </div>
            </div>
          </div>

          <div class="form-row">
            <div class="form-group">
              <label class="form-label">
                <span class="label-icon">⚡</span>
                优先级
              </label>
              <div class="option-row">
                <button
                  v-for="p in priorities"
                  :key="p.key"
                  type="button"
                  class="priority-btn"
                  :class="{ active: form.priority === p.key }"
                  :style="{
                    '--pri-color': p.color,
                    '--pri-bg': p.bg,
                  }"
                  @click="form.priority = p.key"
                >
                  <span class="pri-dot" :style="{ background: p.color }"></span>
                  {{ p.label }}
                </button>
              </div>
            </div>
          </div>

          <div class="form-row">
            <div class="form-group">
              <label class="form-label">
                <span class="label-icon">📅</span>
                截止时间
              </label>
              <div class="chip-group">
                <button
                  v-for="d in dateOptions"
                  :key="d"
                  type="button"
                  class="chip-btn"
                  :class="{ active: form.date === d }"
                  @click="form.date = d"
                >
                  {{ d }}
                </button>
              </div>
            </div>
          </div>

          <div class="form-actions">
            <button type="button" class="btn-ghost" @click="resetForm">
              <span>🔄</span>
              重置
            </button>
            <button
              type="submit"
              class="btn-primary"
              :disabled="isSubmitting"
            >
              <template v-if="isSubmitting">
                <span class="spinner"></span>
                提交中...
              </template>
              <template v-else-if="showSuccess">
                <span class="success-icon">✓</span>
                添加成功
              </template>
              <template v-else>
                <span>✨</span>
                添加任务
              </template>
            </button>
          </div>
        </form>
      </div>

      <div class="tips-bar">
        <div class="tips-item">
          <span class="tips-emoji">🎯</span>
          <span>清晰描述任务，越具体越好</span>
        </div>
        <div class="tips-item">
          <span class="tips-emoji">⚡</span>
          <span>合理设置优先级，先做最重要的</span>
        </div>
        <div class="tips-item">
          <span class="tips-emoji">📅</span>
          <span>设定截止时间，保持紧迫感</span>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.xinzen-page {
  position: relative;
  min-height: 100vh;
  background: linear-gradient(135deg, #f5f7fa 0%, #e4e8f0 50%, #e8e0f5 100%);
  overflow: hidden;
  padding: 40px 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif;
}

.bg-blob {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.5;
  z-index: 0;
}
.blob-1 { width: 400px; height: 400px; background: #a5b4fc; top: -100px; right: -100px; }
.blob-2 { width: 350px; height: 350px; background: #f0abfc; bottom: -80px; left: -80px; }

.container {
  position: relative;
  z-index: 1;
  max-width: 600px;
  margin: 0 auto;
}

.page-header {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 28px;
}
.header-icon {
  width: 64px;
  height: 64px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 32px;
  background: linear-gradient(135deg, #6366f1, #a855f7);
  border-radius: 20px;
  box-shadow: 0 8px 24px rgba(99, 102, 241, 0.3);
}
.header-text h1 {
  font-size: 28px;
  font-weight: 700;
  color: #1f2937;
  margin: 0;
  letter-spacing: -0.5px;
}
.header-text p {
  font-size: 14px;
  color: #6b7280;
  margin: 4px 0 0;
}

.form-card {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(12px);
  border-radius: 24px;
  border: 1px solid rgba(255, 255, 255, 0.8);
  box-shadow: 0 8px 40px rgba(0, 0, 0, 0.08);
  padding: 32px;
  position: relative;
}

.form-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 6px 14px;
  background: linear-gradient(135deg, #eef2ff, #f5f3ff);
  border-radius: 20px;
  font-size: 12px;
  font-weight: 600;
  color: #6366f1;
  margin-bottom: 24px;
}
.badge-dot {
  width: 8px;
  height: 8px;
  background: #6366f1;
  border-radius: 50%;
  animation: pulse 2s infinite;
}
@keyframes pulse {
  0%, 100% { opacity: 1; transform: scale(1); }
  50% { opacity: 0.5; transform: scale(0.8); }
}

.task-form {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.form-label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  font-weight: 600;
  color: #374151;
}
.label-icon {
  font-size: 16px;
}

.input-wrapper {
  position: relative;
}
.form-input {
  width: 100%;
  padding: 14px 16px;
  font-size: 15px;
  color: #1f2937;
  background: #f9fafb;
  border: 2px solid #e5e7eb;
  border-radius: 14px;
  outline: none;
  transition: all 0.2s;
  box-sizing: border-box;
  font-family: inherit;
}
.form-input::placeholder {
  color: #9ca3af;
}
.form-input:focus {
  background: #fff;
  border-color: #6366f1;
  box-shadow: 0 0 0 4px rgba(99, 102, 241, 0.1);
}
.form-group.hasError .form-input {
  border-color: #dc2626;
  background: #fef2f2;
}
.form-group.hasError .form-input:focus {
  box-shadow: 0 0 0 4px rgba(220, 38, 38, 0.1);
}

.char-count {
  position: absolute;
  right: 14px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 12px;
  color: #9ca3af;
  background: #f3f4f6;
  padding: 2px 8px;
  border-radius: 10px;
}

.error-msg {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 13px;
  color: #dc2626;
  padding: 8px 12px;
  background: #fef2f2;
  border-radius: 10px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
}

.option-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}
.option-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  padding: 16px 12px;
  background: #f9fafb;
  border: 2px solid #e5e7eb;
  border-radius: 14px;
  cursor: pointer;
  transition: all 0.2s;
}
.option-btn:hover {
  background: #fff;
  border-color: #c7d2fe;
  transform: translateY(-2px);
}
.option-btn.active {
  background: linear-gradient(135deg, #eef2ff, #f5f3ff);
  border-color: #6366f1;
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.15);
}
.option-icon {
  font-size: 24px;
}
.option-label {
  font-size: 13px;
  font-weight: 600;
  color: #374151;
}
.option-btn.active .option-label {
  color: #6366f1;
}

.option-row {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}
.priority-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 18px;
  background: #f9fafb;
  border: 2px solid #e5e7eb;
  border-radius: 12px;
  font-size: 13px;
  font-weight: 600;
  color: #374151;
  cursor: pointer;
  transition: all 0.2s;
}
.priority-btn:hover {
  border-color: var(--pri-color);
  background: var(--pri-bg);
}
.priority-btn.active {
  border-color: var(--pri-color);
  background: var(--pri-bg);
  color: var(--pri-color);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
}
.pri-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
}

.chip-group {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}
.chip-btn {
  padding: 10px 18px;
  background: #f9fafb;
  border: 2px solid #e5e7eb;
  border-radius: 24px;
  font-size: 13px;
  font-weight: 500;
  color: #4b5563;
  cursor: pointer;
  transition: all 0.2s;
}
.chip-btn:hover {
  border-color: #c7d2fe;
  color: #6366f1;
}
.chip-btn.active {
  background: linear-gradient(135deg, #6366f1, #a855f7);
  border-color: transparent;
  color: #fff;
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
}

.form-actions {
  display: flex;
  gap: 12px;
  padding-top: 8px;
}

.btn-ghost {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 14px 20px;
  background: #f3f4f6;
  border: none;
  border-radius: 14px;
  font-size: 14px;
  font-weight: 600;
  color: #6b7280;
  cursor: pointer;
  transition: all 0.2s;
  font-family: inherit;
}
.btn-ghost:hover {
  background: #e5e7eb;
  color: #374151;
}

.btn-primary {
  flex: 2;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 14px 20px;
  background: linear-gradient(135deg, #6366f1, #a855f7);
  border: none;
  border-radius: 14px;
  font-size: 15px;
  font-weight: 600;
  color: #fff;
  cursor: pointer;
  transition: all 0.2s;
  box-shadow: 0 4px 16px rgba(99, 102, 241, 0.35);
  font-family: inherit;
}
.btn-primary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(99, 102, 241, 0.45);
}
.btn-primary:active:not(:disabled) {
  transform: translateY(0);
}
.btn-primary:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.spinner {
  width: 16px;
  height: 16px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-top-color: #fff;
  border-radius: 50%;
  animation: spin 0.6s linear infinite;
}
@keyframes spin {
  to { transform: rotate(360deg); }
}

.success-icon {
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 50%;
  font-size: 12px;
}

.tips-bar {
  margin-top: 24px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.tips-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 16px;
  background: rgba(255, 255, 255, 0.6);
  border-radius: 12px;
  font-size: 13px;
  color: #6b7280;
  backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.5);
}
.tips-emoji {
  font-size: 18px;
}

@media (max-width: 500px) {
  .option-grid {
    grid-template-columns: repeat(3, 1fr);
  }
  .form-card {
    padding: 24px 20px;
  }
  .form-actions {
    flex-direction: column;
  }
  .btn-ghost,
  .btn-primary {
    flex: 1;
  }
}
</style>