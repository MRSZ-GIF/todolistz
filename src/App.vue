<script setup>
import { ref, computed } from 'vue'
import Xinzeng from './components/Xinzeng.vue'
feature/updates
import EditTask from './components/EditTask.vue'
import Login from './components/login.vue'

const isLoggedIn = ref(false)
const userInfo = ref({ username: '' })
main

const view = ref('list')
const editingTodo = ref(null)

const todos = ref([
  { id: 1, text: '完成项目设计文档', priority: 'high', category: '工作', done: true, date: '今天' },
  { id: 2, text: '回复客户邮件', priority: 'high', category: '工作', done: true, date: '今天' },
  { id: 3, text: '学习 Vue 3 Composition API', priority: 'medium', category: '学习', done: false, date: '今天' },
  { id: 4, text: '健身房训练 1 小时', priority: 'medium', category: '生活', done: false, date: '今天' },
  { id: 5, text: '准备下周会议材料', priority: 'high', category: '工作', done: false, date: '明天' },
  { id: 6, text: '阅读《深入理解计算机系统》', priority: 'low', category: '学习', done: false, date: '明天' },
  { id: 7, text: '超市采购生活用品', priority: 'low', category: '生活', done: false, date: '明天' },
  { id: 8, text: '写一篇技术博客', priority: 'medium', category: '学习', done: false, date: '本周' },
])

const filter = ref('all')

const filters = [
  { key: 'all', label: '全部', icon: '📋' },
  { key: 'active', label: '进行中', icon: '⏳' },
  { key: 'done', label: '已完成', icon: '✅' },
]

const priorityMap = {
  high: { label: '高', class: 'pri-high' },
  medium: { label: '中', class: 'pri-medium' },
  low: { label: '低', class: 'pri-low' },
}

const categoryColors = {
  '工作': '#6366f1',
  '学习': '#06b6d4',
  '生活': '#10b981',
}

const filteredTodos = computed(() => {
  if (filter.value === 'active') return todos.value.filter(t => !t.done)
  if (filter.value === 'done') return todos.value.filter(t => t.done)
  return todos.value
})

const stats = computed(() => {
  const total = todos.value.length
  const done = todos.value.filter(t => t.done).length
  const active = total - done
  const percent = total ? Math.round((done / total) * 100) : 0
  return { total, done, active, percent }
})

const categoryStats = computed(() => {
  const map = {}
  todos.value.forEach(t => {
    if (!map[t.category]) map[t.category] = { total: 0, done: 0 }
    map[t.category].total++
    if (t.done) map[t.category].done++
  })
  return Object.entries(map).map(([name, data]) => ({
    name,
    ...data,
    percent: Math.round((data.done / data.total) * 100),
  }))
})

const toggleTodo = (id) => {
  const todo = todos.value.find(t => t.id === id)
  if (todo) todo.done = !todo.done
}

const deleteTodo = (id) => {
  const index = todos.value.findIndex(t => t.id === id)
  if (index > -1) todos.value.splice(index, 1)
}

const handleAddTodo = (newTodo) => {
  todos.value.unshift(newTodo)
  view.value = 'list'
}

feature/updates
const handleEditTodo = (todo) => {
  editingTodo.value = todo
  view.value = 'edit'
}

const handleUpdateTodo = (updatedTodo) => {
  const index = todos.value.findIndex(t => t.id === updatedTodo.id)
  if (index > -1) {
    todos.value[index] = updatedTodo
  }
  editingTodo.value = null
  view.value = 'list'
}

const handleCancelEdit = () => {
  editingTodo.value = null
const handleLoginSuccess = (info) => {
  userInfo.value = info
  isLoggedIn.value = true
}

const handleLogout = () => {
  isLoggedIn.value = false
  userInfo.value = { username: '' }
main
  view.value = 'list'
}
</script>

<template>
  <Login v-if="!isLoggedIn" @login-success="handleLoginSuccess" />

  <EditTask
    v-else-if="view === 'edit' && editingTodo"
    :todo="editingTodo"
    @update="handleUpdateTodo"
    @cancel="handleCancelEdit"
  />

  <template v-else>
  <Xinzeng v-if="view === 'add'" @add="handleAddTodo" />
    <div class="page">
      <div class="bg-blob blob-1"></div>
      <div class="bg-blob blob-2"></div>
      <div class="bg-blob blob-3"></div>

      <div class="container">
        <header class="header">
          <div class="header-left">
            <div class="logo">🎯</div>
            <div>
              <h1>任务清单</h1>
              <p class="subtitle">高效管理你的每一天</p>
            </div>
          </div>
          <div class="header-actions">
            <button class="btn-add" @click="view = 'add'">
              <span class="add-icon">＋</span>
              新增任务
            </button>
            <div class="header-date">
              <span class="date-icon">📅</span>
              <span>2026年12月17日 · 星期四</span>
            </div>
            <div class="user-profile">
              <div class="user-avatar">
                {{ userInfo.username.charAt(0).toUpperCase() || 'U' }}
              </div>
              <span class="user-name">{{ userInfo.username }}</span>
              <button class="logout-btn" @click="handleLogout" title="退出登录">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M9 21H5a2 2 0 01-2-2V5a2 2 0 012-2h4M16 17l5-5-5-5M21 12H9" />
                </svg>
              </button>
            </div>
          </div>
        </header>

        <section class="stats-cards">
          <div class="stat-card stat-primary">
            <div class="stat-icon">📊</div>
            <div class="stat-info">
              <div class="stat-value">{{ stats.percent }}%</div>
              <div class="stat-label">完成进度</div>
            </div>
            <div class="progress-ring">
              <svg viewBox="0 0 36 36" class="circular-chart">
                <path class="circle-bg" d="M18 2.0845 a 15.9155 15.9155 0 0 1 0 31.831 a 15.9155 15.9155 0 0 1 0 -31.831" />
                <path
                  class="circle"
                  :stroke-dasharray="`${stats.percent}, 100`"
                  d="M18 2.0845 a 15.9155 15.9155 0 0 1 0 31.831 a 15.9155 15.9155 0 0 1 0 -31.831"
                />
              </svg>
            </div>
          </div>

          <div class="stat-card">
            <div class="stat-icon stat-active">⏳</div>
            <div class="stat-info">
              <div class="stat-value">{{ stats.active }}</div>
              <div class="stat-label">进行中</div>
            </div>
          </div>

          <div class="stat-card">
            <div class="stat-icon stat-done">✨</div>
            <div class="stat-info">
              <div class="stat-value">{{ stats.done }}</div>
              <div class="stat-label">已完成</div>
            </div>
          </div>

          <div class="stat-card">
            <div class="stat-icon stat-total">📌</div>
            <div class="stat-info">
              <div class="stat-value">{{ stats.total }}</div>
              <div class="stat-label">全部任务</div>
            </div>
          </div>
        </section>

        <section class="main-grid">
          <div class="todo-panel panel">
            <div class="panel-header">
              <h2>我的任务</h2>
              <div class="filters">
                <button
                  v-for="f in filters"
                  :key="f.key"
                  class="filter-btn"
                  :class="{ active: filter === f.key }"
                  @click="filter = f.key"
                >
                  <span>{{ f.icon }}</span>
                  <span>{{ f.label }}</span>
                </button>
              </div>
            </div>

            <div class="todo-list" v-if="filteredTodos.length">
              <div
                v-for="todo in filteredTodos"
                :key="todo.id"
                class="todo-item"
                :class="{ done: todo.done }"
              >
                <div class="checkbox" :class="{ checked: todo.done }" @click="toggleTodo(todo.id)">
                  <svg v-if="todo.done" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3">
                    <polyline points="20 6 9 17 4 12" />
                  </svg>
                </div>
                <div class="todo-content">
                  <div class="todo-text">{{ todo.text }}</div>
                  <div class="todo-meta">
                    <span class="tag" :class="priorityMap[todo.priority].class">
                      {{ priorityMap[todo.priority].label }}优先
                    </span>
                    <span class="category-dot" :style="{ background: categoryColors[todo.category] }"></span>
                    <span class="category-name">{{ todo.category }}</span>
                    <span class="todo-date">🕐 {{ todo.date }}</span>
                  </div>
                </div>
                <div class="item-actions">
                  <button class="edit-btn" @click="handleEditTodo(todo)" title="编辑">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <path d="M11 4H4a2 2 0 00-2 2v14a2 2 0 002 2h14a2 2 0 002-2v-7" />
                      <path d="M18.5 2.5a2.121 2.121 0 013 3L12 15l-4 1 1-4 9.5-9.5z" />
                    </svg>
                  </button>
                  <button class="delete-btn" @click="deleteTodo(todo.id)" title="删除">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <path d="M3 6h18M8 6V4a2 2 0 012-2h4a2 2 0 012 2v2m3 0v14a2 2 0 01-2 2H7a2 2 0 01-2-2V6h14z" />
                    </svg>
                  </button>
                </div>
              </div>
            </div>

            <div class="empty-state" v-else>
              <div class="empty-icon">🌿</div>
              <div class="empty-title">暂无任务</div>
              <div class="empty-desc">点击上方"新增任务"按钮，开始你的高效一天吧！</div>
              <button class="btn-add-empty" @click="view = 'add'">
                <span>✨</span>
                立即添加
              </button>
            </div>
          </div>

          <div class="side-panel">
            <div class="panel category-panel">
              <div class="panel-header">
                <h2>分类统计</h2>
              </div>
              <div class="category-list">
                <div v-for="cat in categoryStats" :key="cat.name" class="category-item">
                  <div class="category-head">
                    <span class="category-icon" :style="{ background: categoryColors[cat.name] + '20', color: categoryColors[cat.name] }">
                      {{ cat.name === '工作' ? '💼' : cat.name === '学习' ? '📚' : '🏠' }}
                    </span>
                    <div class="category-detail">
                      <div class="category-title">{{ cat.name }}</div>
                      <div class="category-count">{{ cat.done }}/{{ cat.total }} 已完成</div>
                    </div>
                    <div class="category-percent">{{ cat.percent }}%</div>
                  </div>
                  <div class="mini-progress">
                    <div class="mini-bar" :style="{ width: cat.percent + '%', background: categoryColors[cat.name] }"></div>
                  </div>
                </div>
              </div>
            </div>

            <div class="panel tips-panel">
              <div class="panel-header">
                <h2>💡 今日小贴士</h2>
              </div>
              <div class="tips-content">
                <p>把大任务拆分成小步骤，每完成一步都会给你带来成就感。</p>
                <div class="tips-checklist">
                  <div class="tips-item">
                    <span class="tips-num">1</span>
                    <span>每天开始前规划 3 个最重要的任务</span>
                  </div>
                  <div class="tips-item">
                    <span class="tips-num">2</span>
                    <span>专注模式：25分钟工作 + 5分钟休息</span>
                  </div>
                  <div class="tips-item">
                    <span class="tips-num">3</span>
                    <span>完成后给自己一个小小的奖励 🎉</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>
      </div>
    </div>
  </template>
</template>

<style scoped>
.page {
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
.blob-1 { width: 400px; height: 400px; background: #a5b4fc; top: -100px; left: -100px; }
.blob-2 { width: 350px; height: 350px; background: #f0abfc; top: 40%; right: -80px; }
.blob-3 { width: 300px; height: 300px; background: #6ee7b7; bottom: -80px; left: 30%; }

.container {
  position: relative;
  z-index: 1;
  max-width: 1200px;
  margin: 0 auto;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 32px;
  flex-wrap: wrap;
  gap: 16px;
}
.header-left {
  display: flex;
  align-items: center;
  gap: 16px;
}
.logo {
  width: 56px;
  height: 56px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 28px;
  background: linear-gradient(135deg, #6366f1, #a855f7);
  border-radius: 16px;
  box-shadow: 0 8px 24px rgba(99, 102, 241, 0.3);
}
.header h1 {
  font-size: 32px;
  font-weight: 700;
  color: #1f2937;
  margin: 0;
  letter-spacing: -0.5px;
}
.subtitle {
  font-size: 14px;
  color: #6b7280;
  margin: 4px 0 0;
}
.header-actions {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}
.header-date {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px 20px;
  background: rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(10px);
  border-radius: 12px;
  font-size: 14px;
  color: #4b5563;
  border: 1px solid rgba(255, 255, 255, 0.8);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
}
.date-icon { font-size: 16px; }

.btn-add {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px 22px;
  background: linear-gradient(135deg, #6366f1, #a855f7);
  border: none;
  border-radius: 12px;
  font-size: 14px;
  font-weight: 600;
  color: #fff;
  cursor: pointer;
  box-shadow: 0 4px 16px rgba(99, 102, 241, 0.35);
  transition: all 0.2s;
  font-family: inherit;
}
.btn-add:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(99, 102, 241, 0.45);
}
.add-icon {
  font-size: 18px;
  font-weight: 700;
}

.stats-cards {
  display: grid;
  grid-template-columns: 1.4fr 1fr 1fr 1fr;
  gap: 20px;
  margin-bottom: 28px;
}
.stat-card {
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(12px);
  border-radius: 20px;
  padding: 24px;
  display: flex;
  align-items: center;
  gap: 16px;
  border: 1px solid rgba(255, 255, 255, 0.8);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.04);
  transition: transform 0.2s, box-shadow 0.2s;
}
.stat-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.08);
}
.stat-primary {
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.95), rgba(168, 85, 247, 0.95));
  color: #fff;
  position: relative;
  overflow: hidden;
}
.stat-primary::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -20%;
  width: 200px;
  height: 200px;
  background: radial-gradient(circle, rgba(255,255,255,0.2) 0%, transparent 70%);
}
.stat-primary .stat-label { color: rgba(255, 255, 255, 0.85); }

.stat-icon {
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  background: #f3f4f6;
  border-radius: 14px;
}
.stat-primary .stat-icon { background: rgba(255, 255, 255, 0.2); }
.stat-active { background: #fef3c7 !important; }
.stat-done { background: #d1fae5 !important; }
.stat-total { background: #e0e7ff !important; }

.stat-info { flex: 1; }
.stat-value {
  font-size: 28px;
  font-weight: 700;
  line-height: 1;
  color: #1f2937;
}
.stat-primary .stat-value { color: #fff; }
.stat-label {
  font-size: 13px;
  color: #6b7280;
  margin-top: 4px;
}

.progress-ring { width: 60px; height: 60px; }
.circular-chart { width: 100%; height: 100%; }
.circle-bg {
  fill: none;
  stroke: rgba(255, 255, 255, 0.25);
  stroke-width: 3;
}
.circle {
  fill: none;
  stroke: #fff;
  stroke-width: 3;
  stroke-linecap: round;
  transition: stroke-dasharray 0.5s;
}

.main-grid {
  display: grid;
  grid-template-columns: 1fr 340px;
  gap: 24px;
}

.panel {
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(12px);
  border-radius: 20px;
  border: 1px solid rgba(255, 255, 255, 0.8);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.04);
  padding: 24px;
}
.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}
.panel-header h2 {
  font-size: 18px;
  font-weight: 700;
  color: #1f2937;
  margin: 0;
}

.filters {
  display: flex;
  gap: 6px;
  background: #f3f4f6;
  padding: 4px;
  border-radius: 10px;
}
.filter-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 8px 14px;
  border: none;
  background: transparent;
  border-radius: 8px;
  font-size: 13px;
  color: #6b7280;
  cursor: pointer;
  transition: all 0.2s;
  font-family: inherit;
}
.filter-btn:hover { color: #1f2937; }
.filter-btn.active {
  background: #fff;
  color: #6366f1;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.06);
  font-weight: 600;
}

.todo-list { display: flex; flex-direction: column; gap: 12px; }
.todo-item {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 16px 18px;
  background: #fafbfc;
  border-radius: 14px;
  border: 1px solid #f0f1f3;
  transition: all 0.2s;
}
.todo-item:hover {
  background: #fff;
  border-color: #e5e7eb;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
  transform: translateX(4px);
}
.todo-item.done { opacity: 0.65; }
.todo-item.done .todo-text { text-decoration: line-through; color: #9ca3af; }

.checkbox {
  width: 24px;
  height: 24px;
  border-radius: 8px;
  border: 2px solid #d1d5db;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: all 0.2s;
  cursor: pointer;
}
.checkbox:hover { border-color: #6366f1; }
.checkbox.checked {
  background: linear-gradient(135deg, #6366f1, #a855f7);
  border-color: transparent;
  color: #fff;
}
.checkbox svg {
  width: 14px;
  height: 14px;
}

.todo-content { flex: 1; min-width: 0; }
.todo-text {
  font-size: 15px;
  color: #1f2937;
  font-weight: 500;
  margin-bottom: 8px;
}
.todo-meta {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 12px;
  color: #6b7280;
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

.item-actions {
  display: flex;
  align-items: center;
  gap: 6px;
}
.edit-btn,
.delete-btn {
  width: 32px;
  height: 32px;
  border: none;
  background: transparent;
  color: #d1d5db;
  border-radius: 8px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
  font-family: inherit;
}
.edit-btn svg,
.delete-btn svg { width: 16px; height: 16px; }
.edit-btn:hover {
  background: #e0e7ff;
  color: #6366f1;
  transform: scale(1.05);
}
.delete-btn:hover {
  background: #fee2e2;
  color: #dc2626;
  transform: scale(1.05);
}

.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 60px 20px;
  text-align: center;
}
.empty-icon {
  font-size: 56px;
  margin-bottom: 16px;
}
.empty-title {
  font-size: 18px;
  font-weight: 600;
  color: #374151;
  margin-bottom: 8px;
}
.empty-desc {
  font-size: 14px;
  color: #9ca3af;
  margin-bottom: 24px;
}
.btn-add-empty {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px 24px;
  background: linear-gradient(135deg, #6366f1, #a855f7);
  border: none;
  border-radius: 12px;
  font-size: 14px;
  font-weight: 600;
  color: #fff;
  cursor: pointer;
  box-shadow: 0 4px 16px rgba(99, 102, 241, 0.35);
  transition: all 0.2s;
  font-family: inherit;
}
.btn-add-empty:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(99, 102, 241, 0.45);
}

.side-panel {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.category-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.category-item {
  padding: 14px;
  background: #fafbfc;
  border-radius: 12px;
  border: 1px solid #f0f1f3;
}
.category-head {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 10px;
}
.category-icon {
  width: 40px;
  height: 40px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
}
.category-detail { flex: 1; }
.category-title {
  font-size: 14px;
  font-weight: 600;
  color: #1f2937;
}
.category-count {
  font-size: 12px;
  color: #9ca3af;
  margin-top: 2px;
}
.category-percent {
  font-size: 18px;
  font-weight: 700;
  color: #1f2937;
}

.mini-progress {
  height: 6px;
  background: #e5e7eb;
  border-radius: 3px;
  overflow: hidden;
}
.mini-bar {
  height: 100%;
  border-radius: 3px;
  transition: width 0.5s;
}

.tips-content p {
  font-size: 14px;
  color: #4b5563;
  line-height: 1.7;
  margin-bottom: 16px;
  padding: 14px;
  background: linear-gradient(135deg, #fef3c7, #fde68a);
  border-radius: 12px;
  border-left: 4px solid #f59e0b;
}
.tips-checklist {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.tips-item {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 13px;
  color: #4b5563;
}
.tips-num {
  width: 24px;
  height: 24px;
  background: linear-gradient(135deg, #6366f1, #a855f7);
  color: #fff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  font-weight: 700;
  flex-shrink: 0;
}

.user-profile {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 8px 8px 14px;
  background: rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(10px);
  border-radius: 14px;
  border: 1px solid rgba(255, 255, 255, 0.8);
  transition: box-shadow 0.2s;
}
.user-profile:hover {
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.15);
}
.user-avatar {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background: linear-gradient(135deg, #6366f1, #a855f7);
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
  font-weight: 700;
}
.user-name {
  font-size: 14px;
  font-weight: 600;
  color: #374151;
  max-width: 100px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.logout-btn {
  width: 30px;
  height: 30px;
  border: none;
  background: transparent;
  border-radius: 8px;
  color: #9ca3af;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}
.logout-btn:hover {
  background: #fee2e2;
  color: #dc2626;
}
.logout-btn svg { width: 16px; height: 16px; }

@media (max-width: 900px) {
  .stats-cards {
    grid-template-columns: 1fr 1fr;
  }
  .main-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 500px) {
  .stats-cards {
    grid-template-columns: 1fr;
  }
  .filter-btn span:last-child { display: none; }
  .header {
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>