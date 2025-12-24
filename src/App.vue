<template>
  <div class="app-container">
    <!-- 首页内容 -->
    <Home />

    <!-- 顶部导航栏 -->
    <header class="navbar">
      <div class="navbar-content">
        <div class="logo">
          <!--<div class="logo-icon">
            <el-icon :size="28"><Upload /></el-icon>
          </div>
          <span class="logo-text">何年の再遇见</span> -->
          <img src="/src/assets/logo.svg" alt="何年の再遇见">
        </div>

        <nav class="nav-menu">
          <a
            v-for="item in menuItems"
            :key="item.path"
            href="javascript:;"
            class="nav-item"
            :class="{ active: currentPath === item.path }"
            @click="currentPath = item.path"
          >
            <el-icon :size="18"><component :is="item.icon" /></el-icon>
            <span>{{ item.title }}</span>
            <div class="nav-indicator"></div>
          </a>
        </nav>

        <div class="nav-actions">
          <a href="javascript:;" class="login-btn">
            <el-icon :size="18"><User /></el-icon>
            <span>登录</span>
          </a>
        </div>
      </div>
    </header>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Home from './views/Home.vue'

const currentPath = ref('/')

const menuItems = ref([
  { path: '/', title: '首页', icon: 'HomeFilled' },
  { path: '/article', title: '文章', icon: 'EditPen' },
  { path: '/upload', title: '文件上传', icon: 'UploadFilled' },
  { path: '/files', title: '文件管理', icon: 'FolderOpened' },
  { path: '/about', title: '关于我们', icon: 'InfoFilled' }
])
</script>

<style lang="scss" scoped>
.app-container {
  min-height: 100vh;
  background: #000;
}

.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  background: rgba(10, 10, 30, 0.75);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid rgba(100, 150, 255, 0.1);
  box-shadow: 0 4px 30px rgba(0, 0, 0, 0.3);
}

.navbar-content {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 40px;
  height: 72px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  display: flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
  transition: transform 0.3s ease;

  &:hover {
    transform: scale(1.02);
  }
}

.logo-icon {
  width: 48px;
  height: 48px;
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  box-shadow: 0 8px 24px rgba(99, 102, 241, 0.35);
}

.logo-text {
  font-family: 'Outfit', sans-serif;
  font-size: 1.5rem;
  font-weight: 700;
  background: linear-gradient(135deg, #00ffff, #7b68ee);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  text-shadow: 0 0 30px rgba(100, 200, 255, 0.3);
}

.nav-menu {
  display: flex;
  gap: 8px;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px 20px;
  border-radius: 12px;
  text-decoration: none;
  color: rgba(180, 200, 255, 0.7);
  font-weight: 500;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;

  &:hover {
    color: #00ffff;
    background: rgba(100, 150, 255, 0.1);
  }

  &.active {
    color: #00ffff;
    background: rgba(100, 150, 255, 0.15);
    text-shadow: 0 0 10px rgba(0, 255, 255, 0.5);

    .nav-indicator {
      transform: translateX(-50%) scaleX(1);
    }
  }
}

.nav-indicator {
  position: absolute;
  bottom: 6px;
  left: 50%;
  transform: translateX(-50%) scaleX(0);
  width: 24px;
  height: 3px;
  background: linear-gradient(90deg, #00ffff, #7b68ee);
  border-radius: 2px;
  transition: transform 0.3s ease;
  box-shadow: 0 0 10px rgba(0, 255, 255, 0.5);
}

.nav-actions {
  display: flex;
  align-items: center;
  gap: 16px;
}

.login-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 20px;
  border-radius: 8px;
  background: rgba(100, 150, 255, 0.1);
  border: 1px solid rgba(100, 150, 255, 0.3);
  color: rgba(200, 220, 255, 0.9);
  font-weight: 500;
  text-decoration: none;
  cursor: pointer;
  transition: all 0.3s ease;

  &:hover {
    background: rgba(100, 150, 255, 0.2);
    border-color: #00ffff;
    color: #00ffff;
    box-shadow: 0 0 15px rgba(0, 255, 255, 0.3);
  }
}

// 响应式适配
@media (max-width: 768px) {
  .navbar-content {
    padding: 0 16px;
  }

  .nav-menu {
    display: none;
  }

  .logo-text {
    font-size: 1.2rem;
  }
}
</style>
