<template>
  <section class="section-padding bg-white">
    <div class="max-w-7xl mx-auto">
      <div ref="headerRef" :class="['text-center mb-16', isHeaderVisible ? 'animate-fade-up' : 'opacity-0']">
        <Badge class="mb-4">검증된 솔루션</Badge>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-4">
          이미 가장 보수적인 현장에서<br>
          <span class="text-blue-600">검증을 마쳤습니다</span>
        </h2>
        <p class="text-lg text-slate-500 max-w-2xl mx-auto">
          공공기관의 엄격한 보안·환각 기준을 통과한 AI 도우미.<br>
          공공 시장에서의 검증은 B2B 시장 진입의 가장 강력한 보증수표입니다.
        </p>
      </div>

      <!-- Traction Stats -->
      <div ref="statsRef" class="grid grid-cols-2 lg:grid-cols-4 gap-5 mb-16">
        <div
          v-for="(stat, i) in tractionStats"
          :key="stat.label"
          :class="[
            'text-center p-6 rounded-2xl border',
            stat.highlight ? 'bg-blue-600 border-blue-600 text-white' : 'bg-slate-50 border-slate-100',
            isStatsVisible ? 'animate-fade-up' : 'opacity-0',
          ]"
          :style="isStatsVisible ? `animation-delay: ${i * 100}ms` : ''"
        >
          <div :class="['text-3xl sm:text-4xl font-extrabold mb-2', stat.highlight ? 'text-white' : 'text-slate-900']">
            {{ stat.value }}
          </div>
          <div :class="['text-sm font-semibold mb-1', stat.highlight ? 'text-blue-100' : 'text-slate-700']">
            {{ stat.label }}
          </div>
          <div :class="['text-xs', stat.highlight ? 'text-blue-200' : 'text-slate-400']">{{ stat.sub }}</div>
        </div>
      </div>

      <!-- Proof points -->
      <div ref="proofRef" class="grid md:grid-cols-2 gap-6">
        <div
          v-for="(proof, i) in proofPoints"
          :key="proof.title"
          :class="[
            'flex items-start gap-5 p-7 rounded-2xl border border-slate-100 bg-slate-50 hover:shadow-md transition-all duration-300',
            isProofVisible ? 'animate-fade-up' : 'opacity-0',
          ]"
          :style="isProofVisible ? `animation-delay: ${i * 150}ms` : ''"
        >
          <div class="w-12 h-12 bg-blue-100 rounded-xl flex items-center justify-center flex-shrink-0">
            <span class="text-2xl">{{ proof.icon }}</span>
          </div>
          <div>
            <div class="font-bold text-slate-900 mb-2">{{ proof.title }}</div>
            <div class="text-slate-500 text-sm leading-relaxed">{{ proof.desc }}</div>
          </div>
        </div>
      </div>

      <!-- Channels -->
      <div ref="channelsRef" :class="['mt-12 text-center', isChannelsVisible ? 'animate-fade-up' : 'opacity-0']">
        <p class="text-sm text-slate-400 mb-5">고객이 있는 곳으로 찾아갑니다 — 독립 앱이 아닌 '업무 툴' 속으로</p>
        <div class="flex items-center justify-center gap-6 sm:gap-10 flex-wrap">
          <div v-for="channel in channels" :key="channel.name"
            class="flex items-center gap-2 text-slate-500 font-semibold text-sm hover:text-blue-600 transition-colors"
          >
            <span class="text-xl">{{ channel.icon }}</span>
            {{ channel.name }}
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
const { elementRef: statsRef, isVisible: isStatsVisible } = useIntersectionObserver()
const { elementRef: proofRef, isVisible: isProofVisible } = useIntersectionObserver()
const { elementRef: channelsRef, isVisible: isChannelsVisible } = useIntersectionObserver()

const tractionStats = [
  { value: '120+', label: '도입 기관', sub: '교육청·학교 공급 완료', highlight: true },
  { value: '3곳', label: '지역 교육청', sub: '경기, 강원, 부산', highlight: false },
  { value: '99%', label: '보안 기준 통과', sub: '공공기관 엄격 심사', highlight: false },
  { value: '0건', label: '환각 오류', sub: '공공 배포 이후', highlight: false },
]

const proofPoints = [
  {
    icon: '🏫',
    title: '교육청 및 120개 학교 공급 완료',
    desc: '경기·강원·부산 교육청 및 120개 학교에 AI 나누미로 납품 완료. 공공기관의 엄격한 보안/환각 기준을 통과했습니다.',
  },
  {
    icon: '🛡️',
    title: '공공기관 보안 검증 통과',
    desc: '가장 보수적인 공공 교육 현장에서의 검증은 B2B 시장 진입의 가장 강력한 보증수표입니다.',
  },
  {
    icon: '📜',
    title: '5대 정부 가이드라인 탑재',
    desc: '투명성, 안전성, 고영향 AI 판단 등 5대 정부 가이드라인이 완벽 통합된 Legal MCP 파이프라인 구축.',
  },
  {
    icon: '🤝',
    title: 'B2B2B 파트너십 전략',
    desc: 'VC/TIPS/AC 포트폴리오사 일괄 도입. K-비대면·AI 바우처로 고객 부담금 0원 가능. 초기 진입 장벽 완전 제거.',
  },
]

const channels = [
  { name: 'Slack', icon: '💬' },
  { name: 'JANDI', icon: '📱' },
  { name: 'Flex', icon: '⚡' },
  { name: 'API 연동', icon: '🔌' },
  { name: 'Web App', icon: '🌐' },
]
</script>
