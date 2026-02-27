<template>
  <section id="roadmap" class="section-padding gradient-hero relative overflow-hidden">
    <!-- Background pattern -->
    <div class="absolute inset-0 opacity-[0.05]"
      style="background-image: linear-gradient(rgba(255,255,255,0.5) 1px, transparent 1px), linear-gradient(90deg, rgba(255,255,255,0.5) 1px, transparent 1px); background-size: 50px 50px;"
    />

    <div class="relative max-w-7xl mx-auto">
      <div ref="headerRef" :class="['text-center mb-16', isHeaderVisible ? 'animate-fade-up' : 'opacity-0']">
        <Badge variant="secondary" class="mb-4 bg-white/10 text-slate-300 border-white/10">확장 로드맵</Badge>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-white mb-4">
          단순 진단을 넘어<br>
          <span class="text-blue-400">통합 리스크 관리로</span>
        </h2>
        <p class="text-lg text-slate-400 max-w-2xl mx-auto">
          국내 컴플라이언스를 넘어, 아시아의 크로스보더 법률 플랫폼으로 확장합니다.
        </p>
      </div>

      <!-- Desktop: Horizontal timeline -->
      <div ref="roadmapRef" class="hidden md:block">
        <!-- Connector -->
        <div class="relative flex items-start justify-between gap-0 mb-0">
          <div class="absolute top-10 left-[16.66%] right-[16.66%] h-0.5 bg-gradient-to-r from-blue-600 via-blue-400 to-blue-300/50" />

          <div
            v-for="(phase, i) in phases"
            :key="phase.title"
            :class="[
              'flex flex-col items-center text-center flex-1 px-4',
              isRoadmapVisible ? 'animate-fade-up' : 'opacity-0',
            ]"
            :style="isRoadmapVisible ? `animation-delay: ${i * 200}ms` : ''"
          >
            <!-- Node -->
            <div :class="[
              'relative w-20 h-20 rounded-2xl flex flex-col items-center justify-center mb-6 z-10',
              phase.active
                ? 'bg-blue-600 shadow-lg shadow-blue-500/30'
                : 'bg-white/10 border border-white/20',
            ]">
              <span class="text-2xl mb-1">{{ phase.icon }}</span>
              <span :class="['text-xs font-bold', phase.active ? 'text-white' : 'text-blue-300']">
                {{ phase.tag }}
              </span>
            </div>

            <div :class="['text-xs font-semibold uppercase tracking-wider mb-2', phase.active ? 'text-blue-400' : 'text-slate-500']">
              {{ phase.label }}
            </div>
            <h3 class="text-lg font-extrabold text-white mb-3">{{ phase.title }}</h3>
            <p class="text-slate-400 text-sm leading-relaxed max-w-xs">{{ phase.desc }}</p>

            <!-- Feature tags -->
            <div class="mt-4 flex flex-wrap gap-2 justify-center">
              <span
                v-for="tag in phase.tags"
                :key="tag"
                :class="[
                  'text-xs px-2.5 py-1 rounded-full font-medium',
                  phase.active ? 'bg-blue-500/30 text-blue-300' : 'bg-white/10 text-slate-400',
                ]"
              >
                {{ tag }}
              </span>
            </div>
          </div>
        </div>
      </div>

      <!-- Mobile: Vertical timeline -->
      <div ref="mobileRoadmapRef" class="md:hidden space-y-4">
        <div
          v-for="(phase, i) in phases"
          :key="phase.title"
          :class="[
            'flex gap-5 p-6 rounded-2xl border',
            phase.active ? 'bg-blue-600/20 border-blue-500/40' : 'bg-white/5 border-white/10',
            isMobileRoadmapVisible ? 'animate-fade-up' : 'opacity-0',
          ]"
          :style="isMobileRoadmapVisible ? `animation-delay: ${i * 150}ms` : ''"
        >
          <div :class="['w-12 h-12 rounded-xl flex items-center justify-center flex-shrink-0 text-xl', phase.active ? 'bg-blue-600' : 'bg-white/10']">
            {{ phase.icon }}
          </div>
          <div>
            <div :class="['text-xs font-semibold mb-1', phase.active ? 'text-blue-400' : 'text-slate-500']">
              {{ phase.label }}
            </div>
            <h3 class="text-base font-bold text-white mb-2">{{ phase.title }}</h3>
            <p class="text-slate-400 text-sm">{{ phase.desc }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { useIntersectionObserver } from '@/composables/useIntersectionObserver'
import Badge from './ui/Badge.vue'

const { elementRef: headerRef, isVisible: isHeaderVisible } = useIntersectionObserver()
const { elementRef: roadmapRef, isVisible: isRoadmapVisible } = useIntersectionObserver()
const { elementRef: mobileRoadmapRef, isVisible: isMobileRoadmapVisible } = useIntersectionObserver()

const phases = [
  {
    icon: '📋',
    tag: 'Now',
    label: 'Phase 1 — Current',
    title: '기본법 준수 점검',
    desc: '5대 정부 가이드라인 기반 1차 스크리닝. AI 기본법·인사노무 모듈 집중. PMF 확보.',
    tags: ['AI 기본법', '인사노무', '5대 가이드라인'],
    active: true,
  },
  {
    icon: '🔍',
    tag: 'Next',
    label: 'Phase 2 — Scale-up',
    title: '영향평가 도구화',
    desc: '고영향 인공지능 사업자 책무 및 영향평가 가이드라인 자동화. 개인정보보호·IP 모듈 확장.',
    tags: ['영향평가', '개인정보', 'IP 모듈', '바우처 활용'],
    active: false,
  },
  {
    icon: '🌏',
    tag: 'Future',
    label: 'Phase 3 — Global',
    title: 'AI 리스크 관리 플랫폼',
    desc: '자율주행, 금융 등 전 산업 분야의 Legal Risk Management System(LRMS) 구축. 북미/아시아 진출.',
    tags: ['LRMS', '크로스보더', '글로벌', '금융/의료'],
    active: false,
  },
]
</script>
