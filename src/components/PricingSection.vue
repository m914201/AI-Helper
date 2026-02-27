<template>
  <section id="pricing" class="section-padding bg-white">
    <div class="max-w-7xl mx-auto">
      <div ref="headerRef" :class="['text-center mb-16', isHeaderVisible ? 'animate-fade-up' : 'opacity-0']">
        <Badge class="mb-4">요금제</Badge>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-4">
          진입 장벽은 없애고,<br>
          <span class="text-blue-600">의존도는 높이는 3단계 티어링</span>
        </h2>
        <p class="text-lg text-slate-500 max-w-2xl mx-auto">
          무료로 시작해 가치를 경험하세요. 업그레이드는 자연스럽게 따라옵니다.
        </p>
      </div>

      <div ref="plansRef" class="grid md:grid-cols-3 gap-6 lg:gap-8">
        <div
          v-for="(plan, i) in plans"
          :key="plan.name"
          :class="[
            'relative rounded-2xl p-8 transition-all duration-300 flex flex-col',
            plan.highlight
              ? 'bg-blue-600 text-white shadow-2xl shadow-blue-500/25 scale-[1.02]'
              : 'bg-white border border-slate-200 hover:shadow-lg hover:border-blue-200',
            isPlansVisible ? 'animate-fade-up' : 'opacity-0',
          ]"
          :style="isPlansVisible ? `animation-delay: ${i * 150}ms` : ''"
        >
          <!-- Recommended badge -->
          <div v-if="plan.highlight" class="absolute -top-4 left-1/2 -translate-x-1/2">
            <span class="bg-amber-400 text-amber-900 text-xs font-bold px-4 py-1.5 rounded-full shadow-md">
              ✨ 가장 인기
            </span>
          </div>

          <!-- Plan header -->
          <div class="mb-6">
            <div :class="['text-xs font-bold uppercase tracking-wider mb-2', plan.highlight ? 'text-blue-200' : 'text-slate-400']">
              {{ plan.tier }}
            </div>
            <h3 :class="['text-2xl font-extrabold mb-1', plan.highlight ? 'text-white' : 'text-slate-900']">
              {{ plan.name }}
            </h3>
            <div class="flex items-end gap-1 mt-3">
              <span :class="['text-4xl font-extrabold', plan.highlight ? 'text-white' : 'text-slate-900']">
                {{ plan.price }}
              </span>
              <span v-if="plan.period" :class="['text-sm mb-1.5', plan.highlight ? 'text-blue-200' : 'text-slate-400']">
                {{ plan.period }}
              </span>
            </div>
            <p :class="['text-sm mt-2', plan.highlight ? 'text-blue-200' : 'text-slate-500']">{{ plan.desc }}</p>
          </div>

          <!-- Divider -->
          <div :class="['h-px mb-6', plan.highlight ? 'bg-blue-500' : 'bg-slate-100']" />

          <!-- Features list -->
          <ul class="space-y-3 mb-8">
            <li v-for="feature in plan.features" :key="feature" class="flex items-start gap-3">
              <svg
                :class="['w-4 h-4 flex-shrink-0 mt-0.5', plan.highlight ? 'text-blue-200' : 'text-blue-500']"
                fill="currentColor" viewBox="0 0 20 20"
              >
                <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
              </svg>
              <span :class="['text-sm', plan.highlight ? 'text-blue-100' : 'text-slate-600']">{{ feature }}</span>
            </li>
          </ul>

          <!-- CTA -->
          <a
            :href="plan.ctaHref"
            :class="[
              'block w-full py-3 px-6 text-center text-sm font-semibold rounded-xl transition-all',
              plan.highlight
                ? 'bg-white text-blue-600 hover:bg-blue-50'
                : 'bg-blue-600 text-white hover:bg-blue-700',
            ]"
          >
            {{ plan.cta }}
          </a>
        </div>
      </div>

      <!-- Government voucher note -->
      <div ref="voucherRef" :class="['mt-10 text-center', isVoucherVisible ? 'animate-fade-up' : 'opacity-0']">
        <div class="inline-flex items-center gap-3 bg-emerald-50 border border-emerald-200 rounded-xl px-6 py-4">
          <span class="text-2xl">🏛️</span>
          <div class="text-left">
            <div class="font-semibold text-emerald-800 text-sm">K-비대면 바우처 / AI 바우처 사용 가능</div>
            <div class="text-emerald-600 text-xs mt-0.5">정부 지원금으로 고객 부담금 0원! B2G2B 모델로 초기 비용 없이 도입하세요.</div>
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
const { elementRef: plansRef, isVisible: isPlansVisible } = useIntersectionObserver()
const { elementRef: voucherRef, isVisible: isVoucherVisible } = useIntersectionObserver()

const plans = [
  {
    tier: 'Starter',
    name: '무료',
    price: '₩0',
    period: '',
    desc: '지금 바로 법적 리스크를 진단해보세요',
    highlight: false,
    features: [
      '규제 자가진단 요약본 제공',
      'AI 기본법 준수 체크리스트',
      '진단 결과 PDF 다운로드',
      '고객 DB 등록 (연락처 수집)',
    ],
    cta: '무료로 시작하기',
    ctaHref: '#cta',
  },
  {
    tier: 'Pro — 가장 인기',
    name: 'Pro',
    price: '₩50,000',
    period: '/ 월',
    desc: '실무에 바로 쓰는 완전한 법률 AI',
    highlight: true,
    features: [
      '무제한 법령 Q&A',
      '근로계약서 자동 생성',
      'AI 이용약관 자동 작성',
      '개인정보처리방침 생성',
      '신호등 리스크 등급 판정',
      'Slack / JANDI / Flex 연동',
      '월간 규제 업데이트 알림',
    ],
    cta: 'Pro 시작하기',
    ctaHref: '#cta',
  },
  {
    tier: 'Enterprise',
    name: 'Enterprise',
    price: '₩200,000',
    period: '/ 월~',
    desc: '사내 법무팀을 AI로 대체하세요',
    highlight: false,
    features: [
      'Pro 플랜 모든 기능 포함',
      '사내 규정 RAG 학습',
      'API 연동 (Docubrain 등)',
      '전담 컨설팅 지원',
      '사용량 기반 과금 가능',
      '온프레미스 배포 옵션',
    ],
    cta: '도입 문의하기',
    ctaHref: 'mailto:ceo@ai-helper.com',
  },
]
</script>
