<template>
  <section class="relative min-h-screen flex flex-col justify-center overflow-hidden gradient-hero">
    <!-- Background grid -->
    <div class="absolute inset-0 opacity-[0.07]"
      style="background-image: linear-gradient(rgba(255,255,255,0.5) 1px, transparent 1px), linear-gradient(90deg, rgba(255,255,255,0.5) 1px, transparent 1px); background-size: 60px 60px;"
    />
    <!-- Glow effects -->
    <div class="absolute top-1/3 right-1/4 w-96 h-96 bg-blue-600/20 rounded-full blur-[100px] pointer-events-none" />
    <div class="absolute bottom-1/3 left-1/5 w-72 h-72 bg-indigo-500/15 rounded-full blur-[80px] pointer-events-none" />

    <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-28 pb-20">
      <!-- Badge -->
      <div class="inline-flex items-center gap-2 bg-blue-500/15 border border-blue-400/30 rounded-full px-4 py-1.5 mb-8">
        <div class="w-1.5 h-1.5 bg-blue-400 rounded-full animate-pulse" />
        <span class="text-blue-300 text-sm font-medium">AI 기본법 시행 · 지금이 골든타임</span>
      </div>

      <!-- Headline -->
      <div class="max-w-4xl mb-6">
        <h1 class="text-5xl sm:text-6xl lg:text-7xl font-extrabold text-white leading-[1.1] tracking-tight">
          AI 시대의 안전벨트,<br>
          <span class="text-gradient">법률 AI 구독 솔루션</span>
        </h1>
        <h2 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-white leading-[1.1] tracking-tight mt-2">
          'AI 도우미'
        </h2>
      </div>

      <p class="text-lg sm:text-xl text-slate-300 mb-10 max-w-2xl leading-relaxed">
        환각 없는 맞춤형 법률 자문부터 문서 자동화까지.<br>
        <span class="text-white font-semibold">근거 기반(Evidence-based) 정확성</span>으로
        기업의 리스크를 제로(0)로 만듭니다.
      </p>

      <!-- CTAs -->
      <div class="flex flex-col sm:flex-row gap-4 mb-16 sm:mb-20">
        <a
          href="#cta"
          class="inline-flex items-center justify-center gap-2 px-8 py-4 bg-blue-600 text-white font-semibold rounded-xl hover:bg-blue-500 transition-all hover:shadow-lg hover:shadow-blue-500/30 text-base"
        >
          무료 진단 시작하기
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
          </svg>
        </a>
        <a
          href="#solution"
          class="inline-flex items-center justify-center gap-2 px-8 py-4 border border-white/25 text-white font-semibold rounded-xl hover:bg-white/10 transition-all text-base"
        >
          솔루션 알아보기
        </a>
      </div>

      <!-- Stats Grid -->
      <div ref="statsRef" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
        <div
          v-for="(stat, i) in stats"
          :key="stat.label"
          :class="[
            'glass-card rounded-xl p-5 hover:bg-white/15 transition-all duration-300',
            isVisible ? 'animate-fade-up opacity-100' : 'opacity-0',
          ]"
          :style="isVisible ? `animation-delay: ${i * 100}ms` : ''"
        >
          <div class="text-2xl sm:text-3xl font-extrabold text-white mb-1">
            {{ isVisible ? stat.value : '—' }}
          </div>
          <div class="text-sm font-semibold text-slate-200 mb-0.5">{{ stat.label }}</div>
          <div class="text-xs text-slate-400">{{ stat.sub }}</div>
        </div>
      </div>
    </div>

    <!-- Scroll indicator -->
    <div class="absolute bottom-8 left-1/2 -translate-x-1/2 animate-bounce opacity-60">
      <svg class="w-5 h-5 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
      </svg>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const statsRef = ref(null)
const isVisible = ref(false)

const stats = [
  { value: '120+', label: '도입 기관', sub: '교육청 및 공공기관 납품 완료' },
  { value: '98%', label: '법령 정확도', sub: '근거 기반 답변, 환각 제로' },
  { value: '3분', label: '평균 진단 시간', sub: '즉각적 리스크 스크리닝' },
  { value: '1,000만원', label: '최대 과태료', sub: 'AI 기본법 위반 시 리스크' },
]

onMounted(() => {
  const observer = new IntersectionObserver(
    ([entry]) => {
      if (entry.isIntersecting) {
        isVisible.value = true
        observer.disconnect()
      }
    },
    { threshold: 0.3 }
  )
  if (statsRef.value) observer.observe(statsRef.value)
})
</script>
