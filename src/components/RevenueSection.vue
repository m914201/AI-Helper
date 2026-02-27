<template>
  <section class="section-padding bg-slate-900">
    <div class="max-w-7xl mx-auto">
      <div ref="headerRef" :class="['text-center mb-16', isHeaderVisible ? 'animate-fade-up' : 'opacity-0']">
        <Badge variant="secondary" class="mb-4 bg-white/10 text-slate-300 border-white/10">매출 성장</Badge>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-white mb-4">
          바우처 레버리지와 API 락인 효과로<br>
          <span class="text-blue-400">3년차 매출 67억 원</span>을 달성합니다
        </h2>
        <p class="text-lg text-slate-400 max-w-2xl mx-auto">
          정부 바우처를 통한 초기 스케일업, Enterprise 객단가 상승으로 수직 성장합니다.
        </p>
      </div>

      <!-- Chart + Details -->
      <div ref="chartRef" :class="['grid lg:grid-cols-5 gap-8 items-end', isChartVisible ? 'animate-fade-up' : 'opacity-0']">
        <!-- Bar Chart -->
        <div class="lg:col-span-3">
          <div class="bg-white/5 border border-white/10 rounded-2xl p-8">
            <!-- Y axis labels -->
            <div class="flex items-end gap-6 sm:gap-10 justify-center" style="height: 280px;">
              <div
                v-for="(bar, i) in bars"
                :key="bar.year"
                class="flex flex-col items-center justify-end gap-3 flex-1"
                style="max-width: 140px;"
              >
                <!-- Value label above bar -->
                <div :class="['text-center transition-all duration-500', isChartVisible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-4']"
                  :style="`transition-delay: ${300 + i * 200}ms`"
                >
                  <div class="text-white font-extrabold text-lg sm:text-xl">{{ bar.value }}</div>
                  <div class="text-slate-400 text-xs">{{ bar.sublabel }}</div>
                </div>

                <!-- Bar -->
                <div
                  class="w-full rounded-t-lg relative overflow-hidden"
                  :class="bar.highlight ? 'bg-blue-500' : 'bg-blue-800'"
                  :style="{
                    height: isChartVisible ? `${bar.heightPercent}%` : '0%',
                    maxHeight: '180px',
                    minHeight: isChartVisible ? '24px' : '0px',
                    transition: `height 1.2s cubic-bezier(0.34, 1.56, 0.64, 1) ${i * 200}ms`,
                  }"
                >
                  <div v-if="bar.highlight" class="absolute inset-0 bg-gradient-to-t from-blue-600 to-blue-400 opacity-80" />
                  <div v-if="bar.highlight" class="absolute inset-0">
                    <div class="absolute bottom-0 left-0 right-0 h-px bg-white/20" />
                  </div>
                </div>

                <!-- X axis label -->
                <div class="text-center">
                  <div class="text-white font-semibold text-sm">{{ bar.year }}</div>
                  <div class="text-slate-400 text-xs">{{ bar.label }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Growth milestones -->
        <div class="lg:col-span-2 space-y-4">
          <div
            v-for="(milestone, i) in milestones"
            :key="milestone.year"
            :class="[
              'p-5 rounded-xl border transition-all duration-300',
              milestone.highlight
                ? 'bg-blue-600/20 border-blue-500/40'
                : 'bg-white/5 border-white/10',
            ]"
          >
            <div class="flex items-start gap-4">
              <div :class="['w-8 h-8 rounded-lg flex items-center justify-center flex-shrink-0 text-sm font-bold', milestone.highlight ? 'bg-blue-500 text-white' : 'bg-white/10 text-slate-300']">
                Y{{ i + 1 }}
              </div>
              <div>
                <div :class="['font-bold text-sm mb-1', milestone.highlight ? 'text-blue-300' : 'text-slate-200']">
                  {{ milestone.revenue }}
                </div>
                <div class="text-slate-400 text-xs leading-relaxed">{{ milestone.desc }}</div>
              </div>
            </div>
          </div>

          <div class="p-5 bg-white/5 border border-white/10 rounded-xl">
            <div class="flex items-center gap-2 mb-2">
              <div class="w-2 h-2 rounded-full bg-blue-400" />
              <span class="text-slate-300 text-xs font-semibold">TAM → SAM → SOM</span>
            </div>
            <div class="text-slate-400 text-xs leading-relaxed">
              880만 국내 중소기업 중 규제 노출 80만 법인 타겟.
              3년 내 SOM 10,000개 기업 확보 목표.
            </div>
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
const { elementRef: chartRef, isVisible: isChartVisible } = useIntersectionObserver(0.2)

const bars = [
  { year: '1차년도', label: 'PMF', value: '3.5억', sublabel: '제품-시장 적합', heightPercent: 18, highlight: false },
  { year: '2차년도', label: '스케일업', value: '20.4억', sublabel: '바우처 확대', heightPercent: 55, highlight: false },
  { year: '3차년도', label: '시장 표준', value: '67.2억', sublabel: 'Enterprise 성장', heightPercent: 100, highlight: true },
]

const milestones = [
  {
    year: 1,
    revenue: '1차년도 — 3.5억 (PMF)',
    desc: 'AI 기본법·인사노무 모듈 집중. 초기 고객 확보 및 제품-시장 적합성 검증.',
    highlight: false,
  },
  {
    year: 2,
    revenue: '2차년도 — 20.4억 (Scale-up)',
    desc: '정부 바우처 레버리지 확대. 개인정보보호·IP 모듈 추가.',
    highlight: false,
  },
  {
    year: 3,
    revenue: '3차년도 — 67.2억 (시장 표준)',
    desc: 'Enterprise 객단가 상승 + API 락인 효과. 아시아 크로스보더 법률 플랫폼으로 확장.',
    highlight: true,
  },
]
</script>
