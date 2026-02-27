<template>
  <section id="diagnosis" class="section-padding bg-white">
    <div class="max-w-4xl mx-auto">

      <!-- Header -->
      <div ref="headerRef" :class="['text-center mb-12', isHeaderVisible ? 'animate-fade-up' : 'opacity-0']">
        <Badge class="mb-4">무료 자가진단</Badge>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-4">
          지금 우리 기업,<br>
          <span class="text-blue-600">법적으로 안전한가요?</span>
        </h2>
        <p class="text-lg text-slate-500 max-w-xl mx-auto">
          5가지 질문에 답하면 AI 기본법 리스크 수준을 즉시 확인할 수 있습니다.
          <strong class="text-slate-700">평균 소요 시간 1분.</strong>
        </p>
      </div>

      <!-- Diagnosis Card -->
      <div ref="cardRef" :class="['bg-white rounded-2xl border border-slate-200 shadow-lg overflow-hidden', isCardVisible ? 'animate-fade-up' : 'opacity-0']">

        <!-- Not started -->
        <div v-if="step === 0" class="p-8 sm:p-12 text-center">
          <div class="w-20 h-20 bg-blue-600 rounded-2xl flex items-center justify-center mx-auto mb-6 shadow-lg shadow-blue-500/25">
            <svg class="w-10 h-10 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>
            </svg>
          </div>
          <h3 class="text-2xl font-extrabold text-slate-900 mb-3">AI 기본법 리스크 자가진단</h3>
          <p class="text-slate-500 leading-relaxed mb-3 max-w-md mx-auto">
            귀사의 AI 서비스 현황에 맞는 질문에 답하면
            <strong class="text-slate-700">신호등 등급(Green / Yellow / Red)</strong>으로
            리스크 수준을 즉시 알려드립니다.
          </p>
          <div class="flex items-center justify-center gap-6 mb-8 text-sm text-slate-400">
            <span class="flex items-center gap-1.5"><span class="w-4 h-4 rounded-full bg-slate-200 inline-block" />총 5문항</span>
            <span class="flex items-center gap-1.5"><span class="w-4 h-4 rounded-full bg-slate-200 inline-block" />약 1분 소요</span>
            <span class="flex items-center gap-1.5"><span class="w-4 h-4 rounded-full bg-slate-200 inline-block" />무료</span>
          </div>
          <button
            @click="startDiagnosis"
            class="inline-flex items-center gap-2 px-8 py-4 bg-blue-600 text-white font-bold rounded-xl hover:bg-blue-700 transition-all hover:shadow-lg hover:shadow-blue-500/20 text-base"
          >
            자가진단 시작하기
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
            </svg>
          </button>
        </div>

        <!-- Question -->
        <div v-else-if="step >= 1 && step <= questions.length">
          <!-- Progress bar -->
          <div class="h-1.5 bg-slate-100">
            <div
              class="h-full bg-blue-600 transition-all duration-500 ease-out"
              :style="`width: ${((step - 1) / questions.length) * 100}%`"
            />
          </div>

          <div class="p-8 sm:p-10">
            <!-- Step indicator -->
            <div class="flex items-center justify-between mb-8">
              <div class="flex items-center gap-2">
                <span v-for="i in questions.length" :key="i"
                  :class="[
                    'w-2 h-2 rounded-full transition-all duration-300',
                    i < step ? 'bg-blue-600' : i === step ? 'bg-blue-600 w-5' : 'bg-slate-200'
                  ]"
                />
              </div>
              <span class="text-sm text-slate-400 font-medium">{{ step }} / {{ questions.length }}</span>
            </div>

            <!-- Question content -->
            <Transition :name="direction === 'forward' ? 'slide-left' : 'slide-right'" mode="out-in">
              <div :key="step">
                <div class="inline-flex items-center gap-2 bg-blue-50 text-blue-600 text-xs font-bold px-3 py-1.5 rounded-full mb-5">
                  {{ currentQuestion.category }}
                </div>
                <h3 class="text-xl sm:text-2xl font-extrabold text-slate-900 mb-2 leading-snug">
                  {{ currentQuestion.question }}
                </h3>
                <p v-if="currentQuestion.desc" class="text-slate-500 text-sm mb-7">{{ currentQuestion.desc }}</p>
                <div v-else class="mb-7" />

                <!-- Answer options -->
                <div class="space-y-3">
                  <button
                    v-for="(option, i) in currentQuestion.options"
                    :key="i"
                    @click="selectAnswer(i)"
                    :class="[
                      'w-full text-left px-5 py-4 rounded-xl border-2 transition-all duration-200 group',
                      answers[step - 1] === i
                        ? 'border-blue-600 bg-blue-50 text-blue-900'
                        : 'border-slate-200 bg-white hover:border-blue-300 hover:bg-slate-50 text-slate-700',
                    ]"
                  >
                    <div class="flex items-center gap-3">
                      <div :class="[
                        'w-5 h-5 rounded-full border-2 flex items-center justify-center flex-shrink-0 transition-all',
                        answers[step - 1] === i ? 'border-blue-600 bg-blue-600' : 'border-slate-300'
                      ]">
                        <div v-if="answers[step - 1] === i" class="w-2 h-2 rounded-full bg-white" />
                      </div>
                      <span class="text-sm font-medium leading-snug">{{ option.text }}</span>
                    </div>
                  </button>
                </div>
              </div>
            </Transition>

            <!-- Navigation -->
            <div class="flex items-center justify-between mt-8 pt-6 border-t border-slate-100">
              <button
                v-if="step > 1"
                @click="prevStep"
                class="flex items-center gap-2 text-slate-400 hover:text-slate-700 text-sm font-medium transition-colors"
              >
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 17l-5-5m0 0l5-5m-5 5h12"/>
                </svg>
                이전
              </button>
              <div v-else />

              <button
                @click="nextStep"
                :disabled="answers[step - 1] === undefined"
                :class="[
                  'flex items-center gap-2 px-6 py-2.5 rounded-xl text-sm font-bold transition-all',
                  answers[step - 1] !== undefined
                    ? 'bg-blue-600 text-white hover:bg-blue-700 hover:shadow-md hover:shadow-blue-500/20'
                    : 'bg-slate-100 text-slate-400 cursor-not-allowed',
                ]"
              >
                {{ step === questions.length ? '결과 보기' : '다음' }}
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
                </svg>
              </button>
            </div>
          </div>
        </div>

        <!-- Result -->
        <div v-else-if="step === questions.length + 1">
          <!-- Progress bar: complete -->
          <div class="h-1.5 bg-blue-600" />

          <div class="p-8 sm:p-10">
            <Transition name="fade-up-result" appear>
              <div>
                <!-- Risk level badge -->
                <div class="flex flex-col sm:flex-row items-start sm:items-center gap-5 mb-8">
                  <div :class="['w-20 h-20 rounded-2xl flex flex-col items-center justify-center flex-shrink-0 shadow-lg', riskConfig.iconBg]">
                    <span class="text-3xl mb-0.5">{{ riskConfig.emoji }}</span>
                    <span :class="['text-xs font-bold', riskConfig.labelColor]">{{ riskConfig.badge }}</span>
                  </div>
                  <div>
                    <div :class="['text-sm font-bold uppercase tracking-wider mb-1', riskConfig.labelColor]">진단 완료</div>
                    <h3 class="text-2xl font-extrabold text-slate-900">{{ riskConfig.title }}</h3>
                    <p class="text-slate-500 text-sm mt-1">{{ riskConfig.subtitle }}</p>
                  </div>
                </div>

                <!-- Score bar -->
                <div class="mb-8">
                  <div class="flex items-center justify-between text-xs text-slate-400 mb-2">
                    <span>안전</span>
                    <span class="font-semibold text-slate-600">리스크 점수: {{ totalScore }}점 / 15점</span>
                    <span>위험</span>
                  </div>
                  <div class="h-3 bg-slate-100 rounded-full overflow-hidden">
                    <div
                      :class="['h-full rounded-full transition-all duration-1000 ease-out', riskConfig.barColor]"
                      :style="`width: ${(totalScore / 15) * 100}%`"
                    />
                  </div>
                </div>

                <!-- Answer summary -->
                <div class="space-y-3 mb-8">
                  <div
                    v-for="(q, i) in questions"
                    :key="i"
                    class="flex items-start gap-3 p-3.5 rounded-xl bg-slate-50 border border-slate-100"
                  >
                    <div :class="[
                      'w-5 h-5 rounded-full flex items-center justify-center text-xs font-bold flex-shrink-0 mt-0.5',
                      q.options[answers[i]].risk >= 2 ? 'bg-red-100 text-red-500' :
                      q.options[answers[i]].risk === 1 ? 'bg-amber-100 text-amber-600' : 'bg-emerald-100 text-emerald-600'
                    ]">
                      {{ q.options[answers[i]].risk >= 2 ? '!' : q.options[answers[i]].risk === 1 ? '△' : '✓' }}
                    </div>
                    <div class="min-w-0">
                      <div class="text-xs text-slate-400 mb-0.5">{{ q.category }}</div>
                      <div class="text-sm font-medium text-slate-700 truncate">{{ q.options[answers[i]].text }}</div>
                    </div>
                  </div>
                </div>

                <!-- Risk-specific message -->
                <div :class="['p-5 rounded-xl border mb-8', riskConfig.msgBg, riskConfig.msgBorder]">
                  <p :class="['text-sm leading-relaxed', riskConfig.msgText]">
                    {{ riskConfig.message }}
                  </p>
                </div>

                <!-- CTAs -->
                <div class="flex flex-col sm:flex-row gap-3">
                  <button
                    @click="openModal"
                    class="flex-1 flex items-center justify-center gap-2 py-3.5 bg-blue-600 text-white font-bold rounded-xl hover:bg-blue-700 transition-all hover:shadow-lg hover:shadow-blue-500/20"
                  >
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/>
                    </svg>
                    무료 상세 진단 리포트 받기
                  </button>
                  <button
                    @click="resetDiagnosis"
                    class="flex-1 sm:flex-none sm:px-6 py-3.5 border border-slate-200 text-slate-600 font-semibold rounded-xl hover:bg-slate-50 transition-colors text-sm"
                  >
                    다시 진단하기
                  </button>
                </div>
              </div>
            </Transition>
          </div>
        </div>

      </div>
    </div>

    <!-- Modal -->
    <DiagnosisModal v-model="showModal" :risk-level="riskLevel" />
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useIntersectionObserver } from '@/composables/useIntersectionObserver'
import Badge from './ui/Badge.vue'
import DiagnosisModal from './DiagnosisModal.vue'

const { elementRef: headerRef, isVisible: isHeaderVisible } = useIntersectionObserver()
const { elementRef: cardRef, isVisible: isCardVisible } = useIntersectionObserver()

const step = ref(0)
const answers = ref([])
const direction = ref('forward')
const showModal = ref(false)

const questions = [
  {
    category: 'AI 활용 현황',
    question: '귀사는 현재 AI 기술을 서비스나 제품에 활용하고 있습니까?',
    desc: 'ChatGPT, 이미지 생성 AI, 추천 알고리즘 등 모든 AI 기술을 포함합니다.',
    options: [
      { text: '예, 고객 대상 서비스에 이미 적용 중', risk: 3 },
      { text: '사내 업무 자동화 수준으로 활용 중', risk: 1 },
      { text: '도입을 준비·검토 중', risk: 1 },
      { text: '현재 활용하지 않음', risk: 0 },
    ],
  },
  {
    category: 'AI 생성물 표시',
    question: 'AI가 생성한 콘텐츠(텍스트·이미지·영상 등)에 표시 의무를 준수하고 있습니까?',
    desc: 'AI 기본법에 따라 AI 생성물임을 고객에게 고지할 의무가 있습니다.',
    options: [
      { text: '예, 모든 AI 생성물에 명확히 표시 중', risk: 0 },
      { text: '일부 콘텐츠에만 표시 중', risk: 2 },
      { text: '표시하지 않고 있으나 검토 중', risk: 2 },
      { text: '이런 의무가 있는지 몰랐음', risk: 3 },
    ],
  },
  {
    category: '고영향 AI 해당 여부',
    question: '귀사 AI 서비스가 다음 중 해당하는 분야가 있습니까?',
    desc: '\'고영향 인공지능\'으로 지정되면 더 엄격한 규제가 적용됩니다.',
    options: [
      { text: '금융·신용평가, 채용·인사평가 분야', risk: 3 },
      { text: '의료·헬스케어, 교육 분야', risk: 3 },
      { text: '콘텐츠 추천, 광고 타겟팅 분야', risk: 2 },
      { text: '위 분야에 해당 없음', risk: 0 },
    ],
  },
  {
    category: '법무 대응 역량',
    question: '귀사에 AI 법률 이슈를 담당하는 인력 또는 법률 자문이 있습니까?',
    desc: null,
    options: [
      { text: '전담 법무팀 또는 법률 담당자가 있음', risk: 0 },
      { text: '외부 로펌을 정기적으로 활용 중', risk: 1 },
      { text: '필요할 때만 외부 자문을 받음', risk: 2 },
      { text: '별도 법률 지원이 전혀 없음', risk: 3 },
    ],
  },
  {
    category: 'AI 기본법 인지도',
    question: 'AI 기본법 및 관련 가이드라인을 얼마나 파악하고 있습니까?',
    desc: '2024년 시행된 AI 기본법은 AI 서비스를 운영하는 모든 기업에 적용됩니다.',
    options: [
      { text: '주요 조항과 의무사항을 충분히 숙지하고 있음', risk: 0 },
      { text: '법 존재는 알지만 세부 내용은 모름', risk: 1 },
      { text: '법 시행은 들었으나 대응 방법을 모름', risk: 2 },
      { text: 'AI 기본법을 처음 들어봄', risk: 3 },
    ],
  },
]

const currentQuestion = computed(() => questions[step.value - 1])

const totalScore = computed(() =>
  answers.value.reduce((sum, ansIdx, qIdx) => {
    if (ansIdx === undefined) return sum
    return sum + (questions[qIdx]?.options[ansIdx]?.risk ?? 0)
  }, 0)
)

const riskLevel = computed(() => {
  const s = totalScore.value
  if (s <= 3) return 'low'
  if (s <= 7) return 'medium'
  return 'high'
})

const riskConfig = computed(() => ({
  low: {
    emoji: '🟢', badge: 'LOW', iconBg: 'bg-emerald-50 border border-emerald-200',
    labelColor: 'text-emerald-600', barColor: 'bg-emerald-500',
    title: '낮은 리스크 수준', subtitle: '현재 비교적 안전한 상태입니다.',
    msgBg: 'bg-emerald-50', msgBorder: 'border-emerald-200', msgText: 'text-emerald-800',
    message: '현재 AI 규제 대응 수준이 양호합니다. 다만 법령은 지속적으로 강화되므로, 정기적인 모니터링을 권장합니다. AI 도우미의 무료 진단 리포트로 세부 개선 포인트를 확인해보세요.',
  },
  medium: {
    emoji: '🟡', badge: 'MEDIUM', iconBg: 'bg-amber-50 border border-amber-200',
    labelColor: 'text-amber-600', barColor: 'bg-amber-400',
    title: '중간 리스크 — 즉시 점검 필요', subtitle: '일부 영역에서 법적 노출이 확인되었습니다.',
    msgBg: 'bg-amber-50', msgBorder: 'border-amber-200', msgText: 'text-amber-800',
    message: '일부 영역에서 AI 기본법 위반 리스크가 감지되었습니다. 방치할 경우 과태료(최대 1천만원) 및 시정명령 대상이 될 수 있습니다. 지금 즉시 전문가의 점검을 받아보세요.',
  },
  high: {
    emoji: '🔴', badge: 'HIGH', iconBg: 'bg-red-50 border border-red-200',
    labelColor: 'text-red-600', barColor: 'bg-red-500',
    title: '높은 리스크 — 긴급 대응 필요', subtitle: '복수의 법적 위반 가능성이 발견되었습니다.',
    msgBg: 'bg-red-50', msgBorder: 'border-red-200', msgText: 'text-red-800',
    message: '복수의 AI 기본법 위반 리스크가 감지되었습니다. 고영향 AI 지정, 표시 의무 미준수 등은 즉각적인 시정명령 및 형사처벌로 이어질 수 있습니다. 지금 당장 무료 상세 리포트를 받으세요.',
  },
}[riskLevel.value]))

function startDiagnosis() {
  answers.value = []
  step.value = 1
  direction.value = 'forward'
}

function selectAnswer(idx) {
  answers.value[step.value - 1] = idx
}

function nextStep() {
  if (answers.value[step.value - 1] === undefined) return
  direction.value = 'forward'
  step.value++
}

function prevStep() {
  direction.value = 'backward'
  step.value--
}

function resetDiagnosis() {
  step.value = 0
  answers.value = []
}

function openModal() {
  showModal.value = true
}
</script>

<style scoped>
.slide-left-enter-active,
.slide-left-leave-active,
.slide-right-enter-active,
.slide-right-leave-active {
  transition: all 0.25s ease;
}
.slide-left-enter-from  { opacity: 0; transform: translateX(24px); }
.slide-left-leave-to    { opacity: 0; transform: translateX(-24px); }
.slide-right-enter-from { opacity: 0; transform: translateX(-24px); }
.slide-right-leave-to   { opacity: 0; transform: translateX(24px); }

.fade-up-result-enter-active { transition: all 0.4s ease-out; }
.fade-up-result-enter-from   { opacity: 0; transform: translateY(16px); }
</style>
