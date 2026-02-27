<template>
  <section class="section-padding bg-white">
    <div class="max-w-7xl mx-auto">
      <div ref="headerRef" :class="['text-center mb-16', isHeaderVisible ? 'animate-fade-up' : 'opacity-0']">
        <Badge class="mb-4">간단한 시작</Badge>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-4">
          입력에서 진단까지, <span class="text-blue-600">단 3단계</span>
        </h2>
        <p class="text-lg text-slate-500 max-w-xl mx-auto">
          복잡한 설정 없이 바로 시작하세요. 3분 안에 법적 리스크를 파악할 수 있습니다.
        </p>
      </div>

      <div ref="stepsRef" class="relative">
        <!-- Connector line (desktop) -->
        <div class="hidden md:block absolute top-16 left-1/4 right-1/4 h-0.5 bg-gradient-to-r from-blue-200 via-blue-400 to-blue-200" style="left: calc(16.66% + 2rem); right: calc(16.66% + 2rem);" />

        <div class="grid md:grid-cols-3 gap-8 relative z-10">
          <div
            v-for="(step, i) in steps"
            :key="step.title"
            :class="[
              'flex flex-col items-center text-center',
              isStepsVisible ? 'animate-fade-up' : 'opacity-0',
            ]"
            :style="isStepsVisible ? `animation-delay: ${i * 200}ms` : ''"
          >
            <!-- Step number circle -->
            <div class="relative mb-6">
              <div class="w-16 h-16 bg-blue-600 rounded-2xl flex items-center justify-center shadow-lg shadow-blue-500/25">
                <span class="text-3xl">{{ step.icon }}</span>
              </div>
              <div class="absolute -top-2 -right-2 w-6 h-6 bg-white border-2 border-blue-600 rounded-full flex items-center justify-center">
                <span class="text-xs font-bold text-blue-600">{{ i + 1 }}</span>
              </div>
            </div>

            <div class="inline-flex items-center gap-1.5 mb-3">
              <Badge variant="secondary" class="text-xs">Step {{ i + 1 }}</Badge>
            </div>
            <h3 class="text-lg font-bold text-slate-900 mb-3">{{ step.title }}</h3>
            <p class="text-slate-500 text-sm leading-relaxed max-w-xs">{{ step.desc }}</p>
          </div>
        </div>
      </div>

      <!-- Bottom note -->
      <div ref="noteRef" :class="['mt-16 bg-blue-50 border border-blue-100 rounded-2xl p-6 text-center', isNoteVisible ? 'animate-fade-up' : 'opacity-0']">
        <p class="text-blue-700 font-medium">
          💡 <strong>평균 진단 시간 3분</strong> — 기획/개발 단계에서 즉시 규제 저촉 여부를 확인하세요.
          5대 정부 가이드라인이 자동으로 대조 분석됩니다.
        </p>
      </div>
    </div>
  </section>
</template>

<script setup>
import { useIntersectionObserver } from '@/composables/useIntersectionObserver'
import Badge from './ui/Badge.vue'

const { elementRef: headerRef, isVisible: isHeaderVisible } = useIntersectionObserver()
const { elementRef: stepsRef, isVisible: isStepsVisible } = useIntersectionObserver()
const { elementRef: noteRef, isVisible: isNoteVisible } = useIntersectionObserver()

const steps = [
  {
    icon: '💡',
    title: 'Step 1: 아이디어 입력',
    desc: '개발자가 신규 서비스 기능이나 기획안을 자연어로 입력합니다. Slack, JANDI, Flex 등 업무 툴에서도 바로 사용 가능.',
  },
  {
    icon: '⚖️',
    title: 'Step 2: LawGPT RAG 분석',
    desc: 'AI 기본법 및 최신 가이드라인 데이터베이스와 대조 분석. 5대 정부 가이드라인이 자동으로 검토됩니다.',
  },
  {
    icon: '📋',
    title: 'Step 3: 진단 및 가이드',
    desc: '신호등 등급(Risk Level) 판정 및 구체적인 수정 가이드라인 제시. 법령 조문 직접 인용으로 근거 명확화.',
  },
]
</script>
