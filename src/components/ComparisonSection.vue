<template>
  <section id="comparison" class="section-padding bg-slate-50">
    <div class="max-w-7xl mx-auto">

      <!-- Header -->
      <div ref="headerRef" :class="['text-center mb-16', isHeaderVisible ? 'animate-fade-up' : 'opacity-0']">
        <Badge class="mb-4">경쟁 우위</Badge>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-4">
          로펌의 전문성 + AI의 속도<br>
          <span class="text-blue-600">AI 도우미만이 가능합니다</span>
        </h2>
        <p class="text-lg text-slate-500 max-w-2xl mx-auto">
          기존 대안은 너무 비싸거나, 위험합니다. AI 도우미는 그 사이의 유일한 해답입니다.
        </p>
      </div>

      <!-- Comparison Grid -->
      <div ref="tableRef" :class="[isTableVisible ? 'animate-fade-up' : 'opacity-0']">

        <!-- Column headers -->
        <div class="grid grid-cols-4 mb-3 px-1">
          <div class="col-span-1" />
          <div class="col-span-1 text-center">
            <div class="text-sm font-semibold text-slate-500">전통 로펌</div>
            <div class="text-xs text-slate-400 mt-0.5">Law Firms</div>
          </div>
          <div class="col-span-1 text-center">
            <div class="text-sm font-semibold text-slate-500">범용 LLM</div>
            <div class="text-xs text-slate-400 mt-0.5">ChatGPT 등</div>
          </div>
          <div class="col-span-1 text-center relative pt-6">
            <div class="absolute top-0 left-1/2 -translate-x-1/2">
              <span class="bg-blue-600 text-white text-[10px] font-bold px-2.5 py-1 rounded-full whitespace-nowrap">추천</span>
            </div>
            <div class="text-sm font-bold text-blue-600">AI 도우미</div>
            <div class="text-xs text-blue-400 mt-0.5">Our Solution</div>
          </div>
        </div>

        <!-- Rows -->
        <div class="rounded-2xl border border-slate-200 overflow-hidden bg-white shadow-sm">
          <div
            v-for="(row, i) in comparisonRows"
            :key="row.feature"
            :class="['grid grid-cols-4 border-b border-slate-100 last:border-b-0', i % 2 === 0 ? 'bg-white' : 'bg-slate-50/60']"
          >
            <!-- Feature name -->
            <div class="col-span-1 px-4 py-4 flex items-center">
              <span class="text-sm font-semibold text-slate-700 leading-tight">{{ row.feature }}</span>
            </div>

            <!-- Law Firm -->
            <div class="col-span-1 px-2 py-4 flex flex-col items-center justify-center gap-1">
              <span
                :class="[
                  'w-7 h-7 rounded-full flex items-center justify-center text-xs font-bold',
                  row.lawFirm === 'yes' ? 'bg-emerald-100 text-emerald-600' :
                  row.lawFirm === 'no'  ? 'bg-red-100 text-red-500' :
                                          'bg-amber-100 text-amber-600'
                ]"
              >
                {{ row.lawFirm === 'yes' ? '✓' : row.lawFirm === 'no' ? '✕' : '△' }}
              </span>
              <span class="text-xs text-slate-400 text-center leading-tight">{{ row.lawFirmLabel }}</span>
            </div>

            <!-- LLM -->
            <div class="col-span-1 px-2 py-4 flex flex-col items-center justify-center gap-1">
              <span
                :class="[
                  'w-7 h-7 rounded-full flex items-center justify-center text-xs font-bold',
                  row.llm === 'yes' ? 'bg-emerald-100 text-emerald-600' :
                  row.llm === 'no'  ? 'bg-red-100 text-red-500' :
                                      'bg-amber-100 text-amber-600'
                ]"
              >
                {{ row.llm === 'yes' ? '✓' : row.llm === 'no' ? '✕' : '△' }}
              </span>
              <span class="text-xs text-slate-400 text-center leading-tight">{{ row.llmLabel }}</span>
            </div>

            <!-- AI Helper (highlighted) -->
            <div class="col-span-1 px-2 py-4 flex flex-col items-center justify-center gap-1 bg-blue-50/70 border-x border-blue-100">
              <span class="w-7 h-7 rounded-full flex items-center justify-center text-xs font-bold bg-blue-600 text-white">✓</span>
              <span class="text-xs text-blue-700 font-semibold text-center leading-tight">{{ row.aiHelperLabel }}</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Bottom positioning notes -->
      <div ref="positionRef" :class="['mt-8 grid sm:grid-cols-2 gap-4', isPositionVisible ? 'animate-fade-up' : 'opacity-0']">
        <div class="flex items-start gap-4 bg-white rounded-xl p-5 border border-slate-100 shadow-sm">
          <div class="w-9 h-9 bg-blue-100 rounded-lg flex items-center justify-center flex-shrink-0">
            <svg class="w-4 h-4 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
            </svg>
          </div>
          <div>
            <div class="font-semibold text-slate-900 text-sm mb-1">vs 대형 로펌</div>
            <div class="text-slate-500 text-xs leading-relaxed">SaaS/API 형태로 실시간 제공, 압도적 비용 절감. 개발 속도를 따라가는 즉각 피드백.</div>
          </div>
        </div>
        <div class="flex items-start gap-4 bg-white rounded-xl p-5 border border-slate-100 shadow-sm">
          <div class="w-9 h-9 bg-blue-100 rounded-lg flex items-center justify-center flex-shrink-0">
            <svg class="w-4 h-4 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
            </svg>
          </div>
          <div>
            <div class="font-semibold text-slate-900 text-sm mb-1">vs 일반 LLM</div>
            <div class="text-slate-500 text-xs leading-relaxed">법률 도메인 특화 파이프라인으로 환각 리스크 제거. 최신 한국 법령 완전 학습.</div>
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
const { elementRef: tableRef, isVisible: isTableVisible } = useIntersectionObserver()
const { elementRef: positionRef, isVisible: isPositionVisible } = useIntersectionObserver()

const comparisonRows = [
  {
    feature: '법령 정확도',
    lawFirm: 'yes', lawFirmLabel: '높음',
    llm: 'no', llmLabel: '환각 위험',
    aiHelperLabel: '높음 (근거 인용)',
  },
  {
    feature: '처리 속도',
    lawFirm: 'no', lawFirmLabel: '수일~수주',
    llm: 'yes', llmLabel: '즉시',
    aiHelperLabel: '즉시 (3분)',
  },
  {
    feature: '비용',
    lawFirm: 'no', lawFirmLabel: '수천만원+',
    llm: 'warn', llmLabel: '무료지만 위험',
    aiHelperLabel: '월 5만원~',
  },
  {
    feature: '24/7 이용',
    lawFirm: 'no', lawFirmLabel: '업무시간만',
    llm: 'yes', llmLabel: '가능',
    aiHelperLabel: '가능',
  },
  {
    feature: '한국 법령 최신화',
    lawFirm: 'yes', lawFirmLabel: '가능',
    llm: 'no', llmLabel: '미학습',
    aiHelperLabel: '실시간 업데이트',
  },
  {
    feature: '문서 자동 생성',
    lawFirm: 'no', lawFirmLabel: '불가',
    llm: 'warn', llmLabel: '정확성 미보장',
    aiHelperLabel: '법적 검증 완료',
  },
  {
    feature: '업무 툴 연동',
    lawFirm: 'no', lawFirmLabel: '불가',
    llm: 'warn', llmLabel: '제한적',
    aiHelperLabel: 'Slack / JANDI / Flex',
  },
]
</script>
