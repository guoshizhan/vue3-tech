<template>
  <div class="home-container">
    <!-- 星空粒子背景 -->
    <canvas ref="starCanvas" class="star-canvas"></canvas>

    <!-- 流星效果层 -->
    <div class="meteor-layer">
      <div class="meteor" v-for="n in 6" :key="n" :style="getMeteorStyle(n)"></div>
    </div>

    <!-- 主要内容 -->
    <div class="content-wrapper">
      <!-- 科技感光环 -->
      <div class="tech-rings">
        <div class="ring ring-1"></div>
        <div class="ring ring-2"></div>
        <div class="ring ring-3"></div>
      </div>

      <!-- 核心内容区 -->
      <div class="hero-content">
        <div class="glitch-wrapper">
          <h1 class="hero-title glitch" data-text="何年の再遇见">何 年 の 再 遇 见</h1>
        </div>
        <p class="hero-subtitle">
          <span class="typing-text">{{ displayText }}</span>
          <span class="cursor">|</span>
        </p>

        <div class="hero-actions">
          <button class="btn-primary">
            <span class="btn-bg"></span>
            <span class="btn-text">
              <el-icon><Promotion /></el-icon>
              开始探索
            </span>
          </button>
          <button class="btn-outline">
            <span class="btn-border"></span>
            <span class="btn-text">
              <el-icon><InfoFilled /></el-icon>
              了解更多
            </span>
          </button>
        </div>
      </div>

      <!-- 浮动粒子装饰 -->
      <div class="floating-particles">
        <div class="particle" v-for="n in 200" :key="n" :style="getParticleStyle(n)"></div>
      </div>

      <!-- 扫描线效果 -->
      <div class="scan-line"></div>
    </div>

    <!-- 底部渐变遮罩 -->
    <div class="bottom-gradient"></div>

    <!-- 网格背景 -->
    <div class="grid-overlay"></div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const starCanvas = ref(null)
let animationId = null
let ctx = null
let stars = []
let mouseX = 0
let mouseY = 0

// 打字机效果
const fullText = '安全 · 高效 · 智能  · 炫酷的个人博客平台'
const displayText = ref('')
let textIndex = 0

// 统计数据
const stats = ref([
  { value: '99.9', unit: '%', label: '系统可用性' },
  { value: '256', unit: 'bit', label: '加密等级' },
  { value: '10', unit: 'Gbps', label: '传输速度' },
  { value: '∞', unit: '', label: '存储空间' }
])

// 获取流星样式
const getMeteorStyle = (n) => {
  const delay = Math.random() * 10
  const duration = 2 + Math.random() * 3
  const top = Math.random() * 50
  const left = Math.random() * 100
  return {
    animationDelay: `${delay}s`,
    animationDuration: `${duration}s`,
    top: `${top}%`,
    left: `${left}%`
  }
}

// 获取浮动粒子样式
const getParticleStyle = (n) => {
  const size = 2 + Math.random() * 4
  const x = Math.random() * 100
  const y = Math.random() * 100
  const delay = Math.random() * 5
  const duration = 3 + Math.random() * 4
  return {
    width: `${size}px`,
    height: `${size}px`,
    left: `${x}%`,
    top: `${y}%`,
    animationDelay: `${delay}s`,
    animationDuration: `${duration}s`
  }
}

// 初始化星空
const initStars = () => {
  const canvas = starCanvas.value
  if (!canvas) return

  canvas.width = window.innerWidth
  canvas.height = window.innerHeight
  ctx = canvas.getContext('2d')

  // 创建星星
  stars = []
  const starCount = Math.floor((canvas.width * canvas.height) / 3000)

  for (let i = 0; i < starCount; i++) {
    stars.push({
      x: Math.random() * canvas.width,
      y: Math.random() * canvas.height,
      radius: Math.random() * 1.5 + 0.5,
      opacity: Math.random(),
      speed: Math.random() * 0.5 + 0.1,
      twinkleSpeed: Math.random() * 0.02 + 0.01,
      twinkleDirection: Math.random() > 0.5 ? 1 : -1
    })
  }
}

// 绘制星空
const drawStars = () => {
  if (!ctx || !starCanvas.value) return

  const canvas = starCanvas.value

  // 创建深空背景渐变
  const gradient = ctx.createRadialGradient(
    canvas.width / 2, canvas.height / 2, 0,
    canvas.width / 2, canvas.height / 2, canvas.width
  )
  gradient.addColorStop(0, '#0a0a1a')
  gradient.addColorStop(0.5, '#050510')
  gradient.addColorStop(1, '#000005')

  ctx.fillStyle = gradient
  ctx.fillRect(0, 0, canvas.width, canvas.height)

  // 绘制星云效果
  drawNebula()

  // 绘制星星
  stars.forEach(star => {
    // 闪烁效果
    star.opacity += star.twinkleSpeed * star.twinkleDirection
    if (star.opacity >= 1 || star.opacity <= 0.2) {
      star.twinkleDirection *= -1
    }

    // 缓慢移动
    star.y += star.speed
    if (star.y > canvas.height) {
      star.y = 0
      star.x = Math.random() * canvas.width
    }

    // 鼠标视差效果
    const parallaxX = (mouseX - canvas.width / 2) * star.radius * 0.01
    const parallaxY = (mouseY - canvas.height / 2) * star.radius * 0.01

    // 绘制星星光晕
    const glow = ctx.createRadialGradient(
      star.x + parallaxX, star.y + parallaxY, 0,
      star.x + parallaxX, star.y + parallaxY, star.radius * 3
    )
    glow.addColorStop(0, `rgba(150, 180, 255, ${star.opacity})`)
    glow.addColorStop(0.5, `rgba(100, 150, 255, ${star.opacity * 0.3})`)
    glow.addColorStop(1, 'transparent')

    ctx.beginPath()
    ctx.arc(star.x + parallaxX, star.y + parallaxY, star.radius * 3, 0, Math.PI * 2)
    ctx.fillStyle = glow
    ctx.fill()

    // 绘制星星核心
    ctx.beginPath()
    ctx.arc(star.x + parallaxX, star.y + parallaxY, star.radius, 0, Math.PI * 2)
    ctx.fillStyle = `rgba(255, 255, 255, ${star.opacity})`
    ctx.fill()
  })

  animationId = requestAnimationFrame(drawStars)
}

// 绘制星云效果
const drawNebula = () => {
  const canvas = starCanvas.value
  const time = Date.now() * 0.0001

  // 紫色星云
  const nebula1 = ctx.createRadialGradient(
    canvas.width * 0.3 + Math.sin(time) * 50,
    canvas.height * 0.4 + Math.cos(time) * 30,
    0,
    canvas.width * 0.3, canvas.height * 0.4,
    canvas.width * 0.4
  )
  nebula1.addColorStop(0, 'rgba(100, 50, 150, 0.15)')
  nebula1.addColorStop(0.5, 'rgba(80, 40, 120, 0.08)')
  nebula1.addColorStop(1, 'transparent')

  ctx.fillStyle = nebula1
  ctx.fillRect(0, 0, canvas.width, canvas.height)

  // 蓝色星云
  const nebula2 = ctx.createRadialGradient(
    canvas.width * 0.7 + Math.cos(time * 1.5) * 40,
    canvas.height * 0.6 + Math.sin(time * 1.5) * 40,
    0,
    canvas.width * 0.7, canvas.height * 0.6,
    canvas.width * 0.35
  )
  nebula2.addColorStop(0, 'rgba(50, 100, 200, 0.12)')
  nebula2.addColorStop(0.5, 'rgba(30, 80, 180, 0.06)')
  nebula2.addColorStop(1, 'transparent')

  ctx.fillStyle = nebula2
  ctx.fillRect(0, 0, canvas.width, canvas.height)
}

// 鼠标移动事件
const handleMouseMove = (e) => {
  mouseX = e.clientX
  mouseY = e.clientY
}

// 窗口大小改变
const handleResize = () => {
  initStars()
}

// 打字机效果
const typeWriter = () => {
  if (textIndex < fullText.length) {
    displayText.value += fullText.charAt(textIndex)
    textIndex++
    setTimeout(typeWriter, 100)
  } else {
    // 打完后等待一段时间重新开始
    setTimeout(() => {
      displayText.value = ''
      textIndex = 0
      typeWriter()
    }, 3000)
  }
}

onMounted(() => {
  initStars()
  drawStars()
  typeWriter()

  window.addEventListener('mousemove', handleMouseMove)
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
  window.removeEventListener('mousemove', handleMouseMove)
  window.removeEventListener('resize', handleResize)
})
</script>

<style lang="scss" scoped>
.home-container {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  background: #000;
}

.star-canvas {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}

// 网格背景
.grid-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image:
    linear-gradient(rgba(50, 100, 200, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(50, 100, 200, 0.03) 1px, transparent 1px);
  background-size: 50px 50px;
  pointer-events: none;
}

// 流星效果
.meteor-layer {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  pointer-events: none;
}

.meteor {
  position: absolute;
  width: 2px;
  height: 100px;
  background: linear-gradient(to bottom, rgba(255, 255, 255, 0), rgba(150, 200, 255, 0.8), rgba(255, 255, 255, 0));
  transform: rotate(-45deg);
  animation: meteor-fall linear infinite;
  opacity: 0;
}

@keyframes meteor-fall {
  0% {
    opacity: 0;
    transform: rotate(-45deg) translateY(-100px);
  }
  10% {
    opacity: 1;
  }
  90% {
    opacity: 1;
  }
  100% {
    opacity: 0;
    transform: rotate(-45deg) translateY(1000px);
  }
}

// 内容包装器
.content-wrapper {
  position: relative;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
}

// 科技感光环
.tech-rings {
  position: absolute;
  width: 600px;
  height: 600px;
  pointer-events: none;
}

.ring {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  border-radius: 50%;
  border: 1px solid rgba(100, 150, 255, 0.1);

  &.ring-1 {
    width: 300px;
    height: 300px;
    animation: ring-pulse 4s ease-in-out infinite;
  }

  &.ring-2 {
    width: 450px;
    height: 450px;
    animation: ring-pulse 4s ease-in-out infinite 0.5s;
    border-style: dashed;
  }

  &.ring-3 {
    width: 600px;
    height: 600px;
    animation: ring-pulse 4s ease-in-out infinite 1s;
  }
}

@keyframes ring-pulse {
  0%, 100% {
    opacity: 0.3;
    transform: translate(-50%, -50%) scale(1);
  }
  50% {
    opacity: 0.6;
    transform: translate(-50%, -50%) scale(1.05);
  }
}

// 核心内容
.hero-content {
  text-align: center;
  z-index: 20;
}

// Glitch 效果标题
.glitch-wrapper {
  position: relative;
  margin-bottom: 24px;
}

.hero-title {
  font-family: 'Orbitron', 'Rajdhani', sans-serif;
  font-size: 5rem;
  font-weight: 900;
  color: #fff;
  text-shadow:
    0 0 10px rgba(100, 150, 255, 0.8),
    0 0 20px rgba(100, 150, 255, 0.6),
    0 0 40px rgba(100, 150, 255, 0.4),
    0 0 80px rgba(100, 150, 255, 0.2);
  letter-spacing: 8px;
  position: relative;

  &.glitch {
    animation: glitch 3s infinite;

    &::before,
    &::after {
      content: attr(data-text);
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
    }

    &::before {
      color: #ff00ff;
      animation: glitch-1 2s infinite;
      clip-path: polygon(0 0, 100% 0, 100% 45%, 0 45%);
      transform: translate(-2px, -2px);
      opacity: 0.8;
    }

    &::after {
      color: #00ffff;
      animation: glitch-2 2s infinite;
      clip-path: polygon(0 55%, 100% 55%, 100% 100%, 0 100%);
      transform: translate(2px, 2px);
      opacity: 0.8;
    }
  }
}

@keyframes glitch {
  0%, 90%, 100% {
    transform: translate(0);
  }
  92% {
    transform: translate(-2px, 1px);
  }
  94% {
    transform: translate(2px, -1px);
  }
  96% {
    transform: translate(-1px, 2px);
  }
  98% {
    transform: translate(1px, -2px);
  }
}

@keyframes glitch-1 {
  0%, 90%, 100% {
    transform: translate(0);
    opacity: 0;
  }
  92%, 94% {
    transform: translate(-3px, 0);
    opacity: 0.5;
  }
  96%, 98% {
    transform: translate(3px, 0);
    opacity: 0;
  }
}

@keyframes glitch-2 {
  0%, 90%, 100% {
    transform: translate(0);
    opacity: 0;
  }
  91%, 93% {
    transform: translate(3px, 0);
    opacity: 0.5;
  }
  95%, 97% {
    transform: translate(-3px, 0);
    opacity: 0;
  }
}

// 副标题（打字机效果）
.hero-subtitle {
  font-family: 'Fira Code', 'Monaco', monospace;
  font-size: 1.25rem;
  color: rgba(150, 200, 255, 0.9);
  margin-bottom: 48px;
  letter-spacing: 4px;
  height: 30px;
}

.cursor {
  animation: blink 1s infinite;
  color: #00ffff;
}

@keyframes blink {
  0%, 50% { opacity: 1; }
  51%, 100% { opacity: 0; }
}

// 统计数据
.hero-stats {
  display: flex;
  justify-content: center;
  gap: 60px;
  margin-bottom: 48px;
}

.stat-item {
  text-align: center;

  .stat-value {
    font-family: 'Orbitron', monospace;
    font-size: 2rem;
    font-weight: 700;
    color: #fff;
    text-shadow: 0 0 20px rgba(100, 200, 255, 0.6);
    margin-bottom: 8px;
  }

  .stat-number {
    background: linear-gradient(135deg, #00ffff, #7b68ee);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .stat-unit {
    font-size: 0.875rem;
    color: rgba(150, 200, 255, 0.7);
    margin-left: 4px;
  }

  .stat-label {
    font-size: 0.875rem;
    color: rgba(150, 200, 255, 0.6);
    letter-spacing: 2px;
  }
}

// 按钮组
.hero-actions {
  display: flex;
  justify-content: center;
  gap: 24px;
}

.btn-primary,
.btn-outline {
  position: relative;
  padding: 16px 40px;
  font-size: 1rem;
  font-weight: 600;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  overflow: hidden;
  transition: all 0.3s ease;

  .btn-text {
    position: relative;
    z-index: 2;
    display: flex;
    align-items: center;
    gap: 8px;
  }
}

.btn-primary {
  background: transparent;
  color: #fff;

  .btn-bg {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: linear-gradient(135deg, #6366f1, #8b5cf6, #ec4899);
    background-size: 200% 200%;
    animation: gradient-shift 3s ease infinite;
    z-index: 1;
  }

  &::before {
    content: '';
    position: absolute;
    top: -2px;
    left: -2px;
    right: -2px;
    bottom: -2px;
    background: linear-gradient(135deg, #6366f1, #8b5cf6, #ec4899, #6366f1);
    background-size: 400% 400%;
    border-radius: 10px;
    z-index: 0;
    animation: gradient-shift 3s ease infinite;
    filter: blur(8px);
    opacity: 0.6;
  }

  &:hover {
    transform: translateY(-2px);
    box-shadow: 0 10px 40px rgba(99, 102, 241, 0.4);

    &::before {
      opacity: 1;
    }
  }
}

.btn-outline {
  background: rgba(255, 255, 255, 0.05);
  color: rgba(200, 220, 255, 0.9);
  backdrop-filter: blur(10px);

  .btn-border {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    border: 1px solid rgba(100, 150, 255, 0.3);
    border-radius: 8px;
    transition: all 0.3s ease;
  }

  &:hover {
    transform: translateY(-2px);

    .btn-border {
      border-color: rgba(100, 150, 255, 0.6);
      box-shadow: 0 0 20px rgba(100, 150, 255, 0.2);
    }
  }
}

@keyframes gradient-shift {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

// 浮动粒子
.floating-particles {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.particle {
  position: absolute;
  background: radial-gradient(circle, rgba(100, 200, 255, 0.8), transparent);
  border-radius: 50%;
  animation: float-particle linear infinite;
}

@keyframes float-particle {
  0% {
    transform: translateY(0) scale(1);
    opacity: 0;
  }
  10% {
    opacity: 1;
  }
  90% {
    opacity: 1;
  }
  100% {
    transform: translateY(-100vh) scale(0.5);
    opacity: 0;
  }
}

// 扫描线效果
.scan-line {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 2px;
  background: linear-gradient(90deg, transparent, rgba(100, 200, 255, 0.5), transparent);
  animation: scan 4s linear infinite;
  pointer-events: none;
}

@keyframes scan {
  0% {
    top: 0;
    opacity: 0;
  }
  10% {
    opacity: 1;
  }
  90% {
    opacity: 1;
  }
  100% {
    top: 100%;
    opacity: 0;
  }
}

// 底部渐变
.bottom-gradient {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 200px;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.8), transparent);
  pointer-events: none;
}

// 响应式
@media (max-width: 768px) {
  .hero-title {
    font-size: 3rem;
    letter-spacing: 4px;
  }

  .hero-subtitle {
    font-size: 1rem;
  }

  .hero-stats {
    flex-wrap: wrap;
    gap: 30px;
  }

  .stat-item .stat-value {
    font-size: 1.5rem;
  }

  .hero-actions {
    flex-direction: column;
    align-items: center;
  }

  .btn-primary,
  .btn-outline {
    width: 100%;
    max-width: 280px;
  }

  .tech-rings {
    width: 300px;
    height: 300px;

    .ring-1 { width: 150px; height: 150px; }
    .ring-2 { width: 225px; height: 225px; }
    .ring-3 { width: 300px; height: 300px; }
  }
}
</style>
