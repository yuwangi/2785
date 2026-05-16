<template>
  <view class="container">
    <PDAScanner :debug="true" @scan="handleScan" />

    <view class="header">
      <text class="title">仓储物流管理系统</text>
      <text class="subtitle">请使用设备扫描或手动输入条码</text>
    </view>

    <view class="card">
      <view class="form-group">
        <text class="label">产品条码 <text class="required">*</text></text>
        <view class="input-wrapper">
          <input 
            class="input-field" 
            v-model="formData.barcode" 
            placeholder="请使用设备扫描条码..." 
            placeholder-class="input-placeholder"
          />
        </view>
      </view>

      <button class="submit-btn" :class="{ 'btn-loading': loading }" @click="submitForm">
        <text class="btn-text" v-if="!loading">确认录入</text>
        <text class="btn-text" v-else>正在提交...</text>
      </button>
    </view>

    <!-- 自定义 Toast 提示 -->
    <view class="toast-overlay" v-if="toast.show" :class="toast.type">
      <text class="toast-text">{{ toast.message }}</text>
    </view>
  </view>
</template>

<script setup>
import { ref, reactive } from 'vue';
import PDAScanner from '../../components/PDAScanner.vue';

const formData = reactive({
  barcode: ''
});

const loading = ref(false);

const toast = reactive({
  show: false,
  message: '',
  type: 'success' // success, error, warning
});

const showToast = (message, type = 'success', duration = 2000) => {
  toast.message = message;
  toast.type = type;
  toast.show = true;
  setTimeout(() => {
    toast.show = false;
  }, duration);
};

const handleScan = (code) => {
  formData.barcode = code;
  showToast(`扫码获取: ${code}`, 'success');
  // 语音播报（可选，这里用系统API模拟）
  // #ifdef APP-PLUS || H5
  uni.vibrateShort && uni.vibrateShort({
      success: function () {
          // 震动成功
      }
  });
  // #endif
};

const validateForm = () => {
  if (!formData.barcode.trim()) {
    showToast('条码为空，请使用设备扫码', 'error');
    return false;
  }
  return true;
};

const submitForm = () => {
  if (!validateForm()) return;

  loading.ref = true;
  // 模拟网络请求
  setTimeout(() => {
    loading.ref = false;
    showToast(`录入成功！条码: ${formData.barcode}`, 'success');
    // 清空表单
    formData.barcode = '';
  }, 1000);
};
</script>

<style>
/* 全局基础样式 */
page {
  background-color: #f4f7fe;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
}

.container {
  padding: 40rpx 30rpx;
  min-height: 100vh;
  box-sizing: border-box;
  background: linear-gradient(135deg, #f4f7fe 0%, #eef2fa 100%);
}

.header {
  margin-bottom: 50rpx;
  padding: 20rpx 0;
}

.title {
  font-size: 48rpx;
  font-weight: 700;
  color: #1a202c;
  display: block;
  margin-bottom: 12rpx;
  letter-spacing: -0.5px;
}

.subtitle {
  font-size: 28rpx;
  color: #718096;
  display: block;
  font-weight: 500;
}

.card {
  background: #ffffff;
  border-radius: 32rpx;
  padding: 40rpx;
  box-shadow: 0 20rpx 50rpx -12rpx rgba(0, 0, 0, 0.05);
  border: 1px solid rgba(226, 232, 240, 0.8);
}

.form-group {
  margin-bottom: 40rpx;
}

.label {
  display: block;
  font-size: 28rpx;
  font-weight: 600;
  color: #2d3748;
  margin-bottom: 16rpx;
}

.required {
  color: #e53e3e;
  margin-left: 4rpx;
}

.input-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.input-field {
  width: 100%;
  height: 96rpx;
  background: #f7fafc;
  border: 2rpx solid #e2e8f0;
  border-radius: 20rpx;
  padding: 0 32rpx;
  font-size: 30rpx;
  color: #1a202c;
  transition: all 0.3s ease;
  box-sizing: border-box;
}

.input-field:focus {
  background: #ffffff;
  border-color: #4299e1;
  box-shadow: 0 0 0 6rpx rgba(66, 153, 225, 0.15);
}

.input-placeholder {
  color: #a0aec0;
  font-size: 28rpx;
}

.scan-icon-wrapper {
  position: absolute;
  right: 16rpx;
  top: 50%;
  transform: translateY(-50%);
  width: 72rpx;
  height: 72rpx;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #ebf8ff;
  border-radius: 16rpx;
  cursor: pointer;
}

.scan-icon {
  font-size: 36rpx;
}

.textarea-field {
  width: 100%;
  min-height: 180rpx;
  background: #f7fafc;
  border: 2rpx solid #e2e8f0;
  border-radius: 20rpx;
  padding: 24rpx 32rpx;
  font-size: 30rpx;
  color: #1a202c;
  transition: all 0.3s ease;
  box-sizing: border-box;
}

.submit-btn {
  width: 100%;
  height: 100rpx;
  background: linear-gradient(135deg, #4299e1 0%, #3182ce 100%);
  border-radius: 24rpx;
  display: flex;
  justify-content: center;
  align-items: center;
  margin-top: 60rpx;
  box-shadow: 0 12rpx 24rpx -6rpx rgba(66, 153, 225, 0.4);
  transition: transform 0.2s, box-shadow 0.2s;
  border: none;
}

.submit-btn:active {
  transform: scale(0.98);
  box-shadow: 0 6rpx 12rpx -6rpx rgba(66, 153, 225, 0.4);
}

.btn-loading {
  opacity: 0.8;
  background: linear-gradient(135deg, #a0aec0 0%, #718096 100%);
  box-shadow: none;
}

.btn-text {
  color: #ffffff;
  font-size: 32rpx;
  font-weight: 600;
  letter-spacing: 1px;
}

/* 自定义 Toast */
.toast-overlay {
  position: fixed;
  top: 8vh;
  left: 50%;
  transform: translateX(-50%);
  padding: 24rpx 48rpx;
  border-radius: 100rpx;
  z-index: 9999;
  box-shadow: 0 20rpx 40rpx -10rpx rgba(0, 0, 0, 0.15);
  animation: slideDown 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  display: flex;
  align-items: center;
  justify-content: center;
  min-width: 400rpx;
  max-width: 80%;
}

.toast-text {
  font-size: 28rpx;
  font-weight: 600;
  color: #ffffff;
  text-align: center;
}

.toast-overlay.success {
  background: rgba(16, 185, 129, 0.95);
  backdrop-filter: blur(8px);
}

.toast-overlay.error {
  background: rgba(229, 62, 62, 0.95);
  backdrop-filter: blur(8px);
}

.toast-overlay.warning {
  background: rgba(237, 137, 54, 0.95);
  backdrop-filter: blur(8px);
}

@keyframes slideDown {
  from {
    opacity: 0;
    transform: translate(-50%, -40rpx);
  }
  to {
    opacity: 1;
    transform: translate(-50%, 0);
  }
}
</style>
