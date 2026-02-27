<template>
  <section id="problem" class="section-padding bg-white">
    <div class="max-w-7xl mx-auto">
      <!-- Header -->
      <div ref="headerRef" :class="['text-center mb-16', isHeaderVisible ? 'animate-fade-up' : 'opacity-0']">
        <Badge class="mb-4">위기 상황</Badge>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-4">
          지금 기업 앞에 놓인 <span class="text-blue-600">3가지 위기</span>
        </h2>
        <p class="text-lg text-slate-500 max-w-2xl mx-auto">
          AI 기본법 시행 이후, '모르면 괜찮다'는 시대는 끝났습니다.<br>
          더 이상 법적 무지는 면죄부가 되지 않습니다.
        </p>
      </div>

      <!-- Timeline bar -->
      <div ref="timelineRef" :class="['mb-16 overflow-x-auto', isTimelineVisible ? 'animate-fade-up' : 'opacity-0']">
        <div class="min-w-[600px] relative flex items-center justify-between bg-slate-50 rounded-2xl p-6 border border-slate-100">
          <div class="absolute left-6 right-6 top-1/2 -translate-y-1/2 h-0.5 bg-slate-200" />
          <div v-for="(point, i) in timeline" :key="point.label" class="relative flex flex-col items-center gap-3 z-10">
            <div :class="['w-4 h-4 rounded-full border-2 border-white ring-2 ring-offset-2', point.active ? 'bg-blue-600 ring-blue-600 scale-125' : 'bg-slate-300 ring-slate-300']" />
            <div class="text-center">
              <div :class="['text-xs font-semibold', point.active ? 'text-blue-600' : 'text-slate-400']">{{ point.period }}</div>
              <div :class="['text-sm font-bold mt-0.5', point.active ? 'text-slate-900' : 'text-slate-500']">{{ point.label }}</div>
            </div>
          </div>
        </div>
      </div>

      <!-- 3 Problem Cards -->
      <div ref="cardsRef" class="grid md:grid-cols-3 gap-6">
        <div
          v-for="(problem, i) in problems"
          :key="problem.title"
          :class="[
            'relative rounded-2xl border p-8 overflow-hidden group hover:shadow-lg transition-all duration-300',
            problem.borderColor,
            isCardsVisible ? 'animate-fade-up' : 'opacity-0',
          ]"
          :style="isCardsVisible ? `animation-delay: ${i * 150}ms` : ''"
        >
          <!-- Background accent -->
          <div :class="['absolute top-0 right-0 w-32 h-32 rounded-bl-[100px] opacity-5 group-hover:opacity-10 transition-opacity', problem.bgAccent]" />

          <div :class="['inline-flex items-center justify-center w-12 h-12 rounded-xl mb-5', problem.iconBg]">
            <span class="text-2xl">{{ problem.icon }}</span>
          </div>

          <div :class="['text-4xl font-extrabold mb-2', problem.statColor]">{{ problem.stat }}</div>
          <h3 class="text-xl font-bold text-slate-900 mb-3">{{ problem.title }}</h3>
          <p class="text-slate-500 text-sm leading-relaxed">{{ problem.desc }}</p>

          <div :class="['mt-5 pt-5 border-t text-sm font-medium', problem.tagBorder, problem.tagColor]">
            {{ problem.tag }}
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
const { elementRef: timelineRef, isVisible: isTimelineVisible } = useIntersectionObserver()
const { elementRef: cardsRef, isVisible: isCardsVisible } = useIntersectionObserver()

const timeline = [
  { period: '과거', label: '자율 규제 중심', active: false },
  { period: '1개월 전', label: 'AI 기본법 발효', active: false },
  { period: '지금 (Now)', label: '가이드라인 구체화', active: true },
  { period: '미래', label: '강력한 처벌 적용', active: false },
]

const problems = [
  {
    icon: '❓',
    stat: '98%',
    title: 'Panic — 준비 부족',
    desc: '스타트업의 98%가 AI 기본법 대응 준비 전무. 무엇을 해야 할지 모르는 정보 비대칭 상태. \'모르쇠\'가 더 이상 통하지 않는 시기입니다.',
    tag: '스타트업 98%가 AI 기본법 대응 준비 없음',
    borderColor: 'border-red-100 bg-red-50/30',
    bgAccent: 'bg-red-500',
    iconBg: 'bg-red-100',
    statColor: 'text-red-600',
    tagBorder: 'border-red-100',
    tagColor: 'text-red-500',
  },
  {
    icon: '⚖️',
    stat: '1,000만원',
    title: 'Risk — 치명적 제재',
    desc: 'AI 생성물 표시 의무 위반 시 최대 1천만원 과태료. \'고영향 인공지능\' 지정 시 강력한 책무 및 시정명령 대상이 됩니다.',
    tag: 'AI 기본법 위반 시 과태료 + 시정명령',
    borderColor: 'border-orange-100 bg-orange-50/30',
    bgAccent: 'bg-orange-500',
    iconBg: 'bg-orange-100',
    statColor: 'text-orange-600',
    tagBorder: 'border-orange-100',
    tagColor: 'text-orange-500',
  },
  {
    icon: '⏳',
    stat: 'Slow & Costly',
    title: 'Inefficiency — 대응의 한계',
    desc: '대형 로펌의 오프라인 자문은 수천만원 비용과 긴 시간 소요. 실무진이 즉시 참고할 \'Fast Guide\'가 존재하지 않습니다.',
    tag: '전통 로펌 자문: 수천만원 + 수개월',
    borderColor: 'border-amber-100 bg-amber-50/30',
    bgAccent: 'bg-amber-500',
    iconBg: 'bg-amber-100',
    statColor: 'text-amber-600',
    tagBorder: 'border-amber-100',
    tagColor: 'text-amber-500',
  },
]
</script>
