<script setup>
import { ref, reactive } from 'vue'

const emit = defineEmits(['login-success'])

const form = reactive({
  username: '',
  password: '',
  remember: true,
})

const errors = ref({})
const isLoading = ref(false)
const showPwd = ref(false)
const activeTab = ref('password')
const captchaCode = ref('')
const smsCode = ref('')
const countdown = ref(0)

const generateCaptcha = () => {
  const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789'
  let result = ''
  for (let i = 0; i < 4; i++) {
    result += chars.charAt(Math.floor(Math.random() * chars.length))
  }
  captchaCode.value = result
}
generateCaptcha()

const sendSms = () => {
  if (!form.username.trim()) {
    errors.value.username = '请先输入手机号'
    return
  }
  countdown.value = 60
  const timer = setInterval(() => {
    countdown.value--
    if (countdown.value <= 0) clearInterval(timer)
  }, 1000)
}

const validate = () => {
  errors.value = {}
  if (!form.username.trim()) {
    errors.value.username = activeTab.value === 'password' ? '请输入用户名' : '请输入手机号'
  } else if (activeTab.value === 'password' && form.username.trim().length < 3) {
    errors.value.username = '用户名至少 3 个字符'
  } else if (activeTab.value === 'sms' && !/^1[3-9]\d{9}$/.test(form.username.trim())) {
    errors.value.username = '请输入正确的手机号'
  }

  if (activeTab.value === 'password') {
    if (!form.password) {
      errors.value.password = '请输入密码'
    } else if (form.password.length < 6) {
      errors.value.password = '密码至少 6 位'
    }
  } else {
    if (!smsCode.value) {
      errors.value.sms = '请输入验证码'
    } else if (smsCode.value.length !== 6) {
      errors.value.sms = '验证码为 6 位数字'
    }
  }

  return Object.keys(errors.value).length === 0
}

const handleLogin = () => {
  if (!validate()) return
  isLoading.value = true

  setTimeout(() => {
    isLoading.value = false
    emit('login-success', {
      username: form.username.trim(),
      loginType: activeTab.value,
    })
  }, 900)
}

const handleQRLogin = () => {
  isLoading.value = true
  setTimeout(() => {
    isLoading.value = false
    emit('login-success', { username: '扫码用户', loginType: 'qrcode' })
  }, 1200)
}
</script>

<template>
  <div class="login-page">
    <div class="bg-blob blob-1"></div>
    <div class="bg-blob blob-2"></div>
    <div class="bg-blob blob-3"></div>
    <div class="bg-blob blob-4"></div>

    <div class="container">
      <div class="left-side">
        <div class="brand">
          <div class="brand-logo">🎯</div>
          <div class="brand-title">TodoFlow</div>
          <div class="brand-subtitle">高效管理你的每一天</div>
        </div>

        <div class="feature-list">
          <div class="feature-item">
            <div class="feature-icon">✨</div>
            <div class="feature-text">
              <div class="feature-title">智能任务管理</div>
              <div class="feature-desc">让每一件事都井井有条</div>
            </div>
          </div>
          <div class="feature-item">
            <div class="feature-icon">📊</div>
            <div class="feature-text">
              <div class="feature-title">数据可视化</div>
              <div class="feature-desc">直观追踪你的进度</div>
            </div>
          </div>
          <div class="feature-item">
            <div class="feature-icon">⚡</div>
            <div class="feature-text">
              <div class="feature-title">极简高效</div>
              <div class="feature-desc">专注当下，轻松达成目标</div>
            </div>
          </div>
        </div>

        <div class="decoration-tasks">
          <div class="float-task ft-1">
            <span class="ft-check checked">✓</span>
            <span class="ft-text">完成晨会</span>
          </div>
          <div class="float-task ft-2">
            <span class="ft-check checked">✓</span>
            <span class="ft-text">回复邮件</span>
          </div>
          <div class="float-task ft-3">
            <span class="ft-check"></span>
            <span class="ft-text">写周报</span>
          </div>
        </div>
      </div>

      <div class="right-side">
        <div class="login-card">
          <div class="card-header">
            <h2>欢迎回来 👋</h2>
            <p>登录你的账户继续使用</p>
          </div>

          <div class="tab-switch">
            <button
              class="tab-btn"
              :class="{ active: activeTab === 'password' }"
              @click="activeTab = 'password'"
            >
              账号密码
            </button>
            <button
              class="tab-btn"
              :class="{ active: activeTab === 'sms' }"
              @click="activeTab = 'sms'"
            >
              手机验证码
            </button>
            <div class="tab-indicator" :class="activeTab === 'sms' ? 'tab-right' : ''"></div>
          </div>

          <form @submit.prevent="handleLogin" class="login-form">
            <div class="form-group" :class="{ hasError: errors.username }">
              <div class="input-icon-wrap">
                <span class="input-icon">
                  {{ activeTab === 'password' ? '👤' : '📱' }}
                </span>
                <input
                  v-model="form.username"
                  type="text"
                  class="form-input"
                  :placeholder="activeTab === 'password' ? '请输入用户名' : '请输入手机号'"
                  autocomplete="off"
                />
              </div>
              <div v-if="errors.username" class="error-msg">
                <span>⚠️</span>{{ errors.username }}
              </div>
            </div>

            <template v-if="activeTab === 'password'">
              <div class="form-group" :class="{ hasError: errors.password }">
                <div class="input-icon-wrap">
                  <span class="input-icon">🔒</span>
                  <input
                    v-model="form.password"
                    :type="showPwd ? 'text' : 'password'"
                    class="form-input"
                    placeholder="请输入密码"
                  />
                  <button
                    type="button"
                    class="toggle-pwd"
                    @click="showPwd = !showPwd"
                  >
                    {{ showPwd ? '🙈' : '👁️' }}
                  </button>
                </div>
                <div v-if="errors.password" class="error-msg">
                  <span>⚠️</span>{{ errors.password }}
                </div>
              </div>
            </template>

            <template v-else>
              <div class="form-group" :class="{ hasError: errors.sms }">
                <div class="input-icon-wrap">
                  <span class="input-icon">✉️</span>
                  <input
                    v-model="smsCode"
                    type="text"
                    class="form-input"
                    placeholder="请输入 6 位验证码"
                    maxlength="6"
                  />
                  <button
                    type="button"
                    class="sms-btn"
                    :disabled="countdown > 0"
                    @click="sendSms"
                  >
                    {{ countdown > 0 ? `${countdown}s 后重发` : '获取验证码' }}
                  </button>
                </div>
                <div v-if="errors.sms" class="error-msg">
                  <span>⚠️</span>{{ errors.sms }}
                </div>
              </div>
            </template>

            <div class="form-options">
              <label class="remember-me">
                <span class="custom-check" :class="{ checked: form.remember }">
                  <svg v-if="form.remember" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3">
                    <polyline points="20 6 9 17 4 12" />
                  </svg>
                </span>
                记住我
              </label>
              <a href="#" class="forgot-link">忘记密码？</a>
            </div>

            <button
              type="submit"
              class="btn-submit"
              :disabled="isLoading"
            >
              <template v-if="isLoading">
                <span class="spinner"></span>
                登录中...
              </template>
              <template v-else>
                登 录
              </template>
            </button>

            <div class="divider">
              <span class="divider-line"></span>
              <span class="divider-text">或使用以下方式</span>
              <span class="divider-line"></span>
            </div>

            <div class="social-login">
              <button type="button" class="social-btn" @click="handleQRLogin">
                <span class="social-icon">📱</span>
                <span>扫码登录</span>
              </button>
              <button type="button" class="social-btn wechat">
                <span class="social-icon">💬</span>
                <span>微信</span>
              </button>
              <button type="button" class="social-btn github">
                <span class="social-icon">🐙</span>
                <span>GitHub</span>
              </button>
            </div>
          </form>

          <div class="card-footer">
            还没有账号？
            <a href="#" class="register-link">立即注册</a>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.login-page {
  position: relative;
  min-height: 100vh;
  background: linear-gradient(135deg, #ede9fe 0%, #fce7f3 50%, #e0f2fe 100%);
  overflow: hidden;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
}

.bg-blob {
  position: absolute;
  border-radius: 50%;
  filter: blur(90px);
  opacity: 0.5;
  z-index: 0;
}
.blob-1 { width: 500px; height: 500px; background: #a5b4fc; top: -150px; left: -150px; }
.blob-2 { width: 450px; height: 450px; background: #f9a8d4; top: 30%; right: -120px; }
.blob-3 { width: 400px; height: 400px; background: #7dd3fc; bottom: -100px; left: 20%; }
.blob-4 { width: 300px; height: 300px; background: #fcd34d; top: 10%; left: 45%; opacity: 0.3; }

.container {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  max-width: 1000px;
  width: 100%;
  align-items: center;
}

.left-side {
  padding-right: 20px;
  animation: slideUp 0.7s ease-out;
}

@keyframes slideUp {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

.brand {
  margin-bottom: 48px;
}
.brand-logo {
  width: 72px;
  height: 72px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 36px;
  background: linear-gradient(135deg, #6366f1, #a855f7);
  border-radius: 22px;
  box-shadow: 0 12px 32px rgba(99, 102, 241, 0.35);
  margin-bottom: 20px;
}
.brand-title {
  font-size: 36px;
  font-weight: 800;
  background: linear-gradient(135deg, #4f46e5, #a855f7);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  letter-spacing: -0.5px;
  margin-bottom: 8px;
}
.brand-subtitle {
  font-size: 16px;
  color: #6b7280;
}

.feature-list {
  display: flex;
  flex-direction: column;
  gap: 20px;
}
.feature-item {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 16px;
  background: rgba(255, 255, 255, 0.5);
  backdrop-filter: blur(10px);
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.6);
  transition: transform 0.2s, box-shadow 0.2s;
}
.feature-item:hover {
  transform: translateX(4px);
  box-shadow: 0 8px 24px rgba(99, 102, 241, 0.1);
}
.feature-icon {
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  background: linear-gradient(135deg, #eef2ff, #f5f3ff);
  border-radius: 14px;
  flex-shrink: 0;
}
.feature-title {
  font-size: 15px;
  font-weight: 600;
  color: #1f2937;
  margin-bottom: 2px;
}
.feature-desc {
  font-size: 13px;
  color: #6b7280;
}

.decoration-tasks {
  position: relative;
  margin-top: 32px;
  height: 80px;
}
.float-task {
  position: absolute;
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 16px;
  background: rgba(255, 255, 255, 0.9);
  border-radius: 24px;
  font-size: 13px;
  font-weight: 500;
  color: #374151;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.06);
  animation: float 3s ease-in-out infinite;
}
.ft-check {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  border: 2px solid #d1d5db;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 11px;
  color: #d1d5db;
}
.ft-check.checked {
  background: linear-gradient(135deg, #6366f1, #a855f7);
  border-color: transparent;
  color: #fff;
}
.ft-text { white-space: nowrap; }
.ft-1 { top: 0; left: 10px; animation-delay: 0s; }
.ft-2 { top: 20px; left: 140px; animation-delay: 0.5s; }
.ft-3 { top: 10px; left: 270px; animation-delay: 1s; }

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}

.right-side {
  animation: slideUp 0.7s ease-out 0.15s both;
}

.login-card {
  background: rgba(255, 255, 255, 0.92);
  backdrop-filter: blur(20px);
  border-radius: 28px;
  padding: 40px 36px 32px;
  box-shadow:
    0 4px 20px rgba(0, 0, 0, 0.04),
    0 24px 60px rgba(99, 102, 241, 0.15);
  border: 1px solid rgba(255, 255, 255, 0.8);
}

.card-header {
  margin-bottom: 28px;
}
.card-header h2 {
  font-size: 26px;
  font-weight: 700;
  color: #1f2937;
  margin: 0 0 6px;
}
.card-header p {
  font-size: 14px;
  color: #6b7280;
  margin: 0;
}

.tab-switch {
  position: relative;
  display: flex;
  background: #f3f4f6;
  padding: 5px;
  border-radius: 14px;
  margin-bottom: 28px;
}
.tab-btn {
  flex: 1;
  padding: 10px 16px;
  border: none;
  background: transparent;
  border-radius: 10px;
  font-size: 13px;
  font-weight: 600;
  color: #6b7280;
  cursor: pointer;
  transition: color 0.2s;
  font-family: inherit;
  position: relative;
  z-index: 1;
}
.tab-btn.active {
  color: #6366f1;
}
.tab-indicator {
  position: absolute;
  top: 5px;
  left: 5px;
  width: calc(50% - 5px);
  height: calc(100% - 10px);
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(99, 102, 241, 0.1);
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
.tab-indicator.tab-right {
  left: calc(50% + 0px);
}

.login-form {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.form-group.hasError .input-icon-wrap {
  border-color: #dc2626;
  background: #fef2f2;
}

.input-icon-wrap {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 0 16px;
  background: #f9fafb;
  border: 2px solid #e5e7eb;
  border-radius: 14px;
  transition: all 0.2s;
}
.input-icon-wrap:focus-within {
  background: #fff;
  border-color: #6366f1;
  box-shadow: 0 0 0 4px rgba(99, 102, 241, 0.1);
}
.input-icon {
  font-size: 16px;
  flex-shrink: 0;
}
.form-input {
  flex: 1;
  padding: 14px 0;
  font-size: 15px;
  color: #1f2937;
  background: transparent;
  border: none;
  outline: none;
  font-family: inherit;
}
.form-input::placeholder {
  color: #9ca3af;
}

.toggle-pwd {
  width: 32px;
  height: 32px;
  border: none;
  background: transparent;
  cursor: pointer;
  font-size: 16px;
  padding: 0;
  border-radius: 8px;
  transition: background 0.2s;
}
.toggle-pwd:hover {
  background: #f3f4f6;
}

.sms-btn {
  flex-shrink: 0;
  padding: 8px 14px;
  font-size: 12px;
  font-weight: 600;
  color: #6366f1;
  background: #eef2ff;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s;
  font-family: inherit;
  white-space: nowrap;
}
.sms-btn:hover:not(:disabled) {
  background: #6366f1;
  color: #fff;
}
.sms-btn:disabled {
  color: #9ca3af;
  background: #f3f4f6;
  cursor: not-allowed;
}

.error-msg {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 12px;
  color: #dc2626;
}

.form-options {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 13px;
}
.remember-me {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #4b5563;
  cursor: pointer;
  user-select: none;
}
.custom-check {
  width: 18px;
  height: 18px;
  border: 2px solid #d1d5db;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}
.custom-check.checked {
  background: linear-gradient(135deg, #6366f1, #a855f7);
  border-color: transparent;
}
.custom-check svg {
  width: 12px;
  height: 12px;
  color: #fff;
}
.forgot-link {
  color: #6366f1;
  text-decoration: none;
  font-weight: 500;
  transition: color 0.2s;
}
.forgot-link:hover { color: #4f46e5; }

.btn-submit {
  width: 100%;
  padding: 15px;
  background: linear-gradient(135deg, #6366f1, #a855f7);
  border: none;
  border-radius: 14px;
  font-size: 15px;
  font-weight: 600;
  color: #fff;
  cursor: pointer;
  box-shadow: 0 6px 20px rgba(99, 102, 241, 0.35);
  transition: all 0.2s;
  font-family: inherit;
  letter-spacing: 2px;
  margin-top: 8px;
}
.btn-submit:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 10px 28px rgba(99, 102, 241, 0.45);
}
.btn-submit:active:not(:disabled) {
  transform: translateY(0);
}
.btn-submit:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.spinner {
  width: 18px;
  height: 18px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-top-color: #fff;
  border-radius: 50%;
  animation: spin 0.6s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }

.divider {
  display: flex;
  align-items: center;
  gap: 12px;
  margin: 6px 0;
}
.divider-line {
  flex: 1;
  height: 1px;
  background: #e5e7eb;
}
.divider-text {
  font-size: 12px;
  color: #9ca3af;
  white-space: nowrap;
}

.social-login {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}
.social-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  padding: 14px 8px;
  background: #f9fafb;
  border: 1px solid #e5e7eb;
  border-radius: 14px;
  cursor: pointer;
  transition: all 0.2s;
  font-family: inherit;
  font-size: 12px;
  font-weight: 500;
  color: #4b5563;
}
.social-btn:hover {
  background: #fff;
  border-color: #c7d2fe;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
}
.social-icon {
  font-size: 22px;
}

.card-footer {
  text-align: center;
  font-size: 13px;
  color: #6b7280;
  margin-top: 24px;
}
.register-link {
  color: #6366f1;
  text-decoration: none;
  font-weight: 600;
  transition: color 0.2s;
}
.register-link:hover { color: #4f46e5; }

@media (max-width: 800px) {
  .container {
    grid-template-columns: 1fr;
    gap: 32px;
  }
  .left-side {
    text-align: center;
    padding-right: 0;
  }
  .feature-list {
    display: none;
  }
  .decoration-tasks {
    display: none;
  }
  .login-card {
    padding: 32px 24px;
  }
}

@media (max-width: 400px) {
  .social-login {
    grid-template-columns: 1fr;
  }
}
</style>