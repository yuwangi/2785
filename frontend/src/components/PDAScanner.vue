<template>
  <view class="pda-scanner-container" v-if="debug">
    <text class="pda-debug-text">PDA 扫描器已激活</text>
  </view>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const props = defineProps({
  debug: {
    type: Boolean,
    default: false
  }
});

const emit = defineEmits(['scan']);

// 用于记录按键时间和键值
let lastCode = '';
let lastTime = 0;
let code = '';
// 扫描枪一般两次按键间隔在 50ms 以内
const SCAN_INTERVAL = 50; 

const handleKeyup = (e) => {
  const nextTime = new Date().getTime();
  const nextCode = e.key;
  
  // 回车键通常作为扫描结束的标志
  if (nextCode === 'Enter') {
    if (code.length > 0 && (nextTime - lastTime) < 500) {
      // 触发扫码成功事件
      emit('scan', code);
      code = '';
      lastCode = '';
      lastTime = 0;
    } else {
      // 如果只有回车，或者间隔过长，则认为是普通按键或手动输入
      code = '';
    }
  } else {
    // 第一次按键
    if (lastTime === 0) {
      code = nextCode;
    } else {
      // 连续按键，判断间隔
      if (nextTime - lastTime < SCAN_INTERVAL) {
        // 如果 nextCode 长度大于 1 比如 'Shift' 等控制键，这里简单跳过，只拼接单个字符
        if (nextCode.length === 1) {
          code += nextCode;
        }
      } else {
        // 间隔超过，认为是手动输入，重新开始记录
        if (nextCode.length === 1) {
          code = nextCode;
        } else {
          code = '';
        }
      }
    }
    lastCode = nextCode;
    lastTime = nextTime;
  }
};

onMounted(() => {
  // `#ifdef H5`
  window.addEventListener('keyup', handleKeyup);
  // `#endif`
});

onUnmounted(() => {
  // `#ifdef H5`
  window.removeEventListener('keyup', handleKeyup);
  // `#endif`
});
</script>

<style scoped>
.pda-scanner-container {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 8rpx;
  background: rgba(16, 185, 129, 0.1);
  border-radius: 8rpx;
  margin-bottom: 20rpx;
}
.pda-debug-text {
  font-size: 24rpx;
  color: #10b981;
}
</style>
