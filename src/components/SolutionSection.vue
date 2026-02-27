<template>
  <section id="solution" class="section-padding bg-slate-50">
    <div class="max-w-7xl mx-auto">
      <!-- Header -->
      <div ref="headerRef" :class="['text-center mb-16', isHeaderVisible ? 'animate-fade-up' : 'opacity-0']">
        <Badge class="mb-4">올인원 솔루션</Badge>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-4">
          AI 도우미가 <span class="text-blue-600">해결합니다</span>
        </h2>
        <p class="text-lg text-slate-500 max-w-2xl mx-auto">
          단 하나의 구독으로 누리는 올인원 법률 서비스.<br>
          법률 리스크 제로(0), 비즈니스 집중 100%.
        </p>
      </div>

      <!-- 3 Feature Cards -->
      <div ref="featuresRef" class="grid md:grid-cols-3 gap-6 mb-16">
        <div
          v-for="(feature, i) in features"
          :key="feature.title"
          :class="[
            'bg-white rounded-2xl border border-slate-100 p-8 shadow-sm hover:shadow-md hover:-translate-y-1 transition-all duration-300',
            isFeatureVisible ? 'animate-fade-up' : 'opacity-0',
          ]"
          :style="isFeatureVisible ? `animation-delay: ${i * 150}ms` : ''"
        >
          <div class="w-12 h-12 bg-blue-100 rounded-xl flex items-center justify-center mb-5">
            <span class="text-2xl">{{ feature.icon }}</span>
          </div>
          <h3 class="text-lg font-bold text-slate-900 mb-3">{{ feature.title }}</h3>
          <p class="text-slate-500 text-sm leading-relaxed mb-5">{{ feature.desc }}</p>
          <ul class="space-y-2">
            <li v-for="point in feature.points" :key="point" class="flex items-start gap-2 text-sm text-slate-600">
              <svg class="w-4 h-4 text-blue-500 flex-shrink-0 mt-0.5" fill="currentColor" viewBox="0 0 20 20">
                <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
              </svg>
              {{ point }}
            </li>
          </ul>
        </div>
      </div>

      <!-- Facta Traffic Light -->
      <div ref="factaRef" :class="['bg-slate-900 rounded-2xl overflow-hidden', isFactaVisible ? 'animate-fade-up' : 'opacity-0']">
        <div class="grid md:grid-cols-2 gap-0">
          <!-- Left: Description -->
          <div class="p-10 lg:p-12 flex flex-col justify-center">
            <Badge variant="secondary" class="mb-4 w-fit bg-white/10 text-slate-300 border-white/10">Facta UX</Badge>
            <h3 class="text-2xl sm:text-3xl font-extrabold text-white mb-4">
              리스크를 시각화하는<br>
              <span class="text-blue-400">'신호등 시스템'</span>
            </h3>
            <p class="text-slate-400 leading-relaxed mb-6">
              AI의 한계를 인정하고, 법적 책임을 방어하는 안전한 프로세스.
              확증할 수 없는 해석 영역에서는 즉시 전문가에게 연결합니다.
            </p>
            <div class="flex items-center gap-3 p-4 bg-white/5 rounded-xl border border-white/10">
              <svg class="w-5 h-5 text-blue-400" fill="currentColor" viewBox="0 0 20 20">
                <path d="M11 3a1 1 0 10-2 0v1a1 1 0 102 0V3zM15.657 5.757a1 1 0 00-1.414-1.414l-.707.707a1 1 0 001.414 1.414l.707-.707zM18 10a1 1 0 01-1 1h-1a1 1 0 110-2h1a1 1 0 011 1zM5.05 6.464A1 1 0 106.464 5.05l-.707-.707a1 1 0 00-1.414 1.414l.707.707zM5 10a1 1 0 01-1 1H3a1 1 0 110-2h1a1 1 0 011 1zM8 16v-1h4v1a2 2 0 11-4 0zM12 14c.015-.34.208-.646.477-.859a4 4 0 10-4.954 0c.27.213.462.519.476.859h4.001z"/>
              </svg>
              <span class="text-slate-300 text-sm">Insight: AI 의 한계를 인정하고, 법적 책임을 방어하는 안전한 프로세스 구축</span>
            </div>
          </div>

          <!-- Right: Traffic Light Visual -->
          <div class="p-10 lg:p-12 flex flex-col justify-center gap-4 border-l border-white/5">
            <div v-for="light in trafficLights" :key="light.color"
              class="flex items-start gap-4 p-4 rounded-xl bg-white/5 hover:bg-white/10 transition-colors"
            >
              <div :class="['w-5 h-5 rounded-full flex-shrink-0 mt-0.5 ring-4', light.dotClass]" />
              <div>
                <div :class="['font-bold text-sm mb-1', light.titleColor]">{{ light.label }}</div>
                <div class="text-slate-400 text-sm leading-relaxed">{{ light.desc }}</div>
              </div>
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
const { elementRef: featuresRef, isVisible: isFeatureVisible } = useIntersectionObserver()
const { elementRef: factaRef, isVisible: isFactaVisible } = useIntersectionObserver()

const features = [
  {
    icon: '📊',
    title: '규제 자가진단',
    desc: 'AI 기본법 및 근로감독 대비 자동 리포트. 신호등 등급으로 리스크 수준을 즉시 파악합니다.',
    points: ['AI 기본법 준수 체크리스트', '근로감독 대비 사전 진단', '맞춤형 개선 가이드 제공', '정기 모니터링 알림'],
  },
  {
    icon: '💬',
    title: '근거 기반 Q&A',
    desc: 'RAG + Legal MCP 기반으로 법령·판례·가이드라인을 직접 인용하여 답변. 환각 없는 정확한 자문.',
    points: ['5대 정부 가이드라인 탑재', '법령 조문 직접 인용', '판례 기반 답변 생성', '24시간 즉시 응답'],
  },
  {
    icon: '📄',
    title: '실무 문서 생성',
    desc: '근로계약서, 개인정보처리방침, AI 이용약관 등 법적으로 검증된 실무 문서를 자동 생성합니다.',
    points: ['근로계약서 자동 생성', 'AI 이용약관 작성', '개인정보처리방침 생성', '사내 규정 RAG 학습'],
  },
]

const trafficLights = [
  {
    color: 'green',
    label: '🟢 Green — 안전',
    desc: '명확한 규제 준수 상태. 즉시 개발 진행 가능.',
    dotClass: 'bg-emerald-500 ring-emerald-500/20',
    titleColor: 'text-emerald-400',
  },
  {
    color: 'yellow',
    label: '🟡 Yellow — 검토 필요',
    desc: '해석의 여지가 있음. 내부 검토 권고.',
    dotClass: 'bg-amber-400 ring-amber-400/20',
    titleColor: 'text-amber-400',
  },
  {
    color: 'red',
    label: '🔴 Red — 위험 / 전문가 연결',
    desc: '확증할 수 없는 해석의 영역. 제휴 로펌 등 인간 전문가의 2차 검토를 유도.',
    dotClass: 'bg-red-500 ring-red-500/20',
    titleColor: 'text-red-400',
  },
]
</script>
