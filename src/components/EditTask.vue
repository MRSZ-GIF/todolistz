<script setup>
import { ref, reactive, watch } from 'vue'

const props = defineProps({
  todo: {
    type: Object,
    required: true,
  },
})

const emit = defineEmits(['update', 'cancel'])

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

const priorityLabels = {
  high: '高',
  medium: '中',
  low: '低',
}

const dateOptions = ['今天', '明天', '本周', '下周', '已排期']

const form = reactive({
  text: '',
  category: '工作',
  priority: 'medium',
  date: '今天',
  done: false,
})

watch(
  () => props.todo,
  (newTodo) => {
    if (newTodo) {
      form.text = newTodo.text
      form.category = newTodo.category
      form.priority = newTodo.priority
      form.date = newTodo.date
      form.done = newTodo.done
    }
  },
  { immediate: true },
)

const errors = ref({})
const isSubmitting = ref(false)
const showSuccess = ref(false)

const validate = () => {
  errors.value = {}
  if (!form.text.trim()) {
    errors.value.text = '请输入任务内容'
  } else if (form.text.trim().length < 2) {
    errors.value.text = '任务内容至少2个字符'
  }
  return Object.keys(errors.value).length === 0
}

const handleSubmit = () => {
  if (!validate()) return
  isSubmitting.value = true

  setTimeout(() => {
    emit('update', {
      ...props.todo,
      text: form.text.trim(),
      category: form.category,
      priority: form.priority,
      date: form.date,
      done: form.done,
    })

    isSubmitting.value = false
    showSuccess.value = true

    setTimeout(() => {
      showSuccess.value = false
    }, 1200)
  }, 400)
}

const handleCancel = () => {
  emit('cancel')
}
</script>

<template>
  <div class="edit-page">
    <div class="bg-blob blob-1"></div>
    <div class="bg-blob blob-2"></div>
    <div class="bg-blob blob-3"></div>

    <div class="container">
      <div class="page-header">
        <button class="back-btn" @click="handleCancel">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
            <polyline points="15 18 9 12 15 6" />
          </svg>
          返回
        </button>
        <div class="header-main">
          <div class="header-icon">✏️</div>
          <div class="header-text">
            <h1>编辑任务</h1>
            <p>修改任务的相关信息</p>
          </div>
        </div>
      </div>

      <div class="form-layout">
        <div class="form-card">
          <div class="form-badge">
            <span class="badge-dot"></span>
            <span>修改中</span>
            <span class="task-id">ID: #{{ todo.id }}</span>
          </div>

          <form @submit.prevent="handleSubmit" class="task-form">
            <div class="form-group" :class="{ hasError: errors.text }">
              <label class="form-label">
                <span class="label-icon">📝</span>
                任务内容
              </label>
              <div class="input-wrapper">
                <textarea
                  v-model="form.text"
                  class="form-input form-textarea"
                  placeholder="输入任务内容..."
                  maxlength="200"
                  rows="3"
                ></textarea>
                <span class="char-count">{{ form.text.length }}/200</span>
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
                <div class="priority-row">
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

            <div class="status-group">
              <label class="form-label">
                <span class="label-icon">🎯</span>
                任务状态
              </label>
              <div class="status-switch" @click="form.done = !form.done">
                <div class="switch-track" :class="{ on: form.done }">
                  <div class="switch-thumb"></div>
                </div>
                <span class="status-text" :class="{ done: form.done }">
                  {{ form.done ? '已完成 ✅' : '进行中 ⏳' }}
                </span>
              </div>
            </div>

            <div class="form-actions">
              <button type="button" class="btn-ghost" @click="handleCancel">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M18 6L6 18M6 6l12 12" />
                </svg>
                取消
              </button>
              <button
                type="submit"
                class="btn-primary"
                :disabled="isSubmitting"
              >
                <template v-if="isSubmitting">
                  <span class="spinner"></span>
                  保存中...
                </template>
                <template v-else-if="showSuccess">
                  <span class="success-icon">✓</span>
                  保存成功
                </template>
                <template v-else>
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M19 21H5a2 2 0 01-2-2V5a2 2 0 012-2h11l5 5v11a2 2 0 01-2 2z" />
                    <polyline points="17 21 17 13 7 13 7 21" />
                    <polyline points="7 3 7 8 15 8" />
                  </svg>
                  保存修改
                </template>
              </button>
            </div>
          </form>
        </div>

        <div class="preview-card">
          <div class="preview-header">
            <h3>🔍 实时预览</h3>
            <span class="preview-tag">编辑后效果</span>
          </div>

          <div class="preview-item" :class="{ done: form.done }">
            <div class="checkbox" :class="{ checked: form.done }">
              <svg v-if="form.done" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3">
                <polyline points="20 6 9 17 4 12" />
              </svg>
            </div>
            <div class="preview-content">
              <div class="preview-text">{{ form.text || '任务内容预览...' }}</div>
              <div class="preview-meta">
                <span class="tag" :class="'pri-' + form.priority">
                  {{ priorityLabels[form.priority] }}优先
                </span>
                <span class="category-dot" :style="{ background:
                  form.category === '工作' ? '#6366f1' :
                  form.category === '学习' ? '#06b6d4' : '#10b981'
                }"></span>
                <span class="category-name">
                  {{ categoryIcons[form.category] }} {{ form.category }}
                </span>
                <span class="todo-date">🕐 {{ form.date }}</span>
              </div>
            </div>
          </div>

          <div class="info-list">
            <div class="info-item">
              <span class="info-label">任务ID</span>
              <span class="info-value">#{{ todo.id }}</span>
            </div>
            <div class="info-item">
              <span class="info-label">状态</span>
              <span class="info-value" :class="form.done ? 'text-green' : 'text-orange'">
                {{ form.done ? '✅ 已完成' : '⏳ 进行中' }}
              </span>
            </div>
            <div class="info-item">
              <span class="info-label">当前优先级</span>
              <span class="info-value" :class="'text-' + form.priority">
                {{ priorities.find(p => p.key === form.priority)?.label }}
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.edit-page {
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
.blob-3 { width: 300px; height: 300px; background: #6ee7b7; top: 40%; right: 30%; opacity: 0.3; }

.container {
  position: relative;
  z-index: 1;
  max-width: 900px;
  margin: 0 auto;
}

.page-header {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 28px;
}
.back-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 10px 16px;
  background: rgba(255, 255, 255, 0.8);
  border: 1px solid rgba(255, 255, 255, 0.8);
  border-radius: 12px;
  font-size: 13px;
  font-weight: 600;
  color: #6366f1;
  cursor: pointer;
  transition: all 0.2s;
  backdrop-filter: blur(10px);
  font-family: inherit;
}
.back-btn svg {
  width: 16px;
  height: 16px;
}
.back-btn:hover {
  background: #fff;
  transform: translateX(-2px);
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.15);
}

.header-main {
  display: flex;
  align-items: center;
  gap: 16px;
}
.header-icon {
  width: 64px;
  height: 64px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 32px;
  background: linear-gradient(135deg, #f59e0b, #ef4444);
  border-radius: 20px;
  box-shadow: 0 8px 24px rgba(245, 158, 11, 0.3);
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

.form-layout {
  display: grid;
  grid-template-columns: 1.5fr 1fr;
  gap: 24px;
}

.form-card, .preview-card {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(12px);
  border-radius: 24px;
  border: 1px solid rgba(255, 255, 255, 0.8);
  box-shadow: 0 8px 40px rgba(0, 0, 0, 0.08);
  padding: 32px;
}

.form-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 6px 14px;
  background: linear-gradient(135deg, #fef3c7, #fde68a);
  border-radius: 20px;
  font-size: 12px;
  font-weight: 600;
  color: #d97706;
  margin-bottom: 24px;
}
.badge-dot {
  width: 8px;
  height: 8px;
  background: #f59e0b;
  border-radius: 50%;
  animation: pulse 2s infinite;
}
.task-id {
  margin-left: 4px;
  padding-left: 8px;
  border-left: 1px dashed rgba(217, 119, 6, 0.4);
  color: #92400e;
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
  resize: none;
}
.form-input::placeholder {
  color: #9ca3af;
}
.form-input:focus {
  background: #fff;
  border-color: #f59e0b;
  box-shadow: 0 0 0 4px rgba(245, 158, 11, 0.1);
}
.form-textarea {
  min-height: 80px;
  line-height: 1.6;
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
  bottom: 12px;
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

.priority-row {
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

.status-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.status-switch {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 14px 18px;
  background: #f9fafb;
  border: 2px solid #e5e7eb;
  border-radius: 14px;
  cursor: pointer;
  transition: all 0.2s;
}
.status-switch:hover {
  background: #fff;
  border-color: #c7d2fe;
}
.switch-track {
  width: 48px;
  height: 26px;
  background: #d1d5db;
  border-radius: 13px;
  position: relative;
  transition: all 0.3s;
  flex-shrink: 0;
}
.switch-track.on {
  background: linear-gradient(135deg, #10b981, #059669);
}
.switch-thumb {
  width: 22px;
  height: 22px;
  background: #fff;
  border-radius: 50%;
  position: absolute;
  top: 2px;
  left: 2px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
  transition: all 0.3s;
}
.switch-track.on .switch-thumb {
  left: 24px;
}
.status-text {
  font-size: 14px;
  font-weight: 600;
  color: #6b7280;
}
.status-text.done {
  color: #10b981;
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
.btn-ghost svg {
  width: 16px;
  height: 16px;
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
  background: linear-gradient(135deg, #f59e0b, #ef4444);
  border: none;
  border-radius: 14px;
  font-size: 15px;
  font-weight: 600;
  color: #fff;
  cursor: pointer;
  transition: all 0.2s;
  box-shadow: 0 4px 16px rgba(245, 158, 11, 0.35);
  font-family: inherit;
}
.btn-primary svg {
  width: 16px;
  height: 16px;
}
.btn-primary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(245, 158, 11, 0.45);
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

.preview-card {
  align-self: start;
  position: sticky;
  top: 20px;
}

.preview-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}
.preview-header h3 {
  font-size: 16px;
  font-weight: 700;
  color: #1f2937;
  margin: 0;
}
.preview-tag {
  font-size: 11px;
  font-weight: 600;
  padding: 4px 10px;
  background: linear-gradient(135deg, #fef3c7, #fde68a);
  color: #d97706;
  border-radius: 10px;
}

.preview-item {
  display: flex;
  align-items: flex-start;
  gap: 14px;
  padding: 18px;
  background: #fafbfc;
  border-radius: 14px;
  border: 1px solid #f0f1f3;
  margin-bottom: 20px;
  transition: all 0.3s;
}
.preview-item.done {
  opacity: 0.65;
}
.preview-item.done .preview-text {
  text-decoration: line-through;
  color: #9ca3af;
}

.checkbox {
  width: 22px;
  height: 22px;
  border-radius: 8px;
  border: 2px solid #d1d5db;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: all 0.2s;
  margin-top: 2px;
}
.checkbox.checked {
  background: linear-gradient(135deg, #10b981, #059669);
  border-color: transparent;
  color: #fff;
}
.checkbox svg {
  width: 12px;
  height: 12px;
}

.preview-content {
  flex: 1;
  min-width: 0;
}
.preview-text {
  font-size: 15px;
  color: #1f2937;
  font-weight: 500;
  margin-bottom: 10px;
  line-height: 1.5;
  word-break: break-word;
}
.preview-meta {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 12px;
  color: #6b7280;
  flex-wrap: wrap;
}

.tag {
  padding: 3px 10px;
  border-radius: 6px;
  font-size: 11px;
  font-weight: 600;
}
.pri-high { background: #fee2e2; color: #dc2626; }
.pri-medium { background: #fef3c7; color: #d97706; }
.pri-low { background: #d1fae5; color: #059669; }

.category-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
}
.category-name { font-weight: 500; }
.todo-date { margin-left: auto; color: #9ca3af; }

.info-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding-top: 16px;
  border-top: 1px dashed #e5e7eb;
}
.info-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 13px;
}
.info-label {
  color: #9ca3af;
  font-weight: 500;
}
.info-value {
  color: #374151;
  font-weight: 600;
}
.text-green { color: #10b981; }
.text-orange { color: #f59e0b; }
.text-high { color: #dc2626; }
.text-medium { color: #d97706; }
.text-low { color: #059669; }

@media (max-width: 800px) {
  .form-layout {
    grid-template-columns: 1fr;
  }
  .preview-card {
    position: static;
  }
}

@media (max-width: 500px) {
  .option-grid {
    grid-template-columns: repeat(3, 1fr);
  }
  .form-card, .preview-card {
    padding: 24px 20px;
  }
  .form-actions {
    flex-direction: column;
  }
  .btn-ghost, .btn-primary {
    flex: 1;
  }
}
</style>