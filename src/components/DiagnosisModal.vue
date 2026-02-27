<template>
  <Teleport to="body">
    <Transition name="modal">
      <div
        v-if="modelValue"
        class="fixed inset-0 z-[100] flex items-center justify-center p-4"
        @click.self="$emit('update:modelValue', false)"
      >
        <!-- Backdrop -->
        <div class="absolute inset-0 bg-slate-900/70 backdrop-blur-sm" @click="$emit('update:modelValue', false)" />

        <!-- Modal -->
        <div class="relative w-full max-w-lg bg-white rounded-2xl shadow-2xl overflow-hidden">
          <!-- Top accent bar -->
          <div class="h-1.5 w-full bg-gradient-to-r from-blue-500 to-indigo-500" />

          <!-- Close button -->
          <button
            @click="$emit('update:modelValue', false)"
            class="absolute top-4 right-4 w-8 h-8 flex items-center justify-center rounded-full text-slate-400 hover:text-slate-600 hover:bg-slate-100 transition-colors z-10"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
            </svg>
          </button>

          <div class="p-8">
            <!-- Header -->
            <div v-if="!submitted" class="mb-6">
              <!-- Risk badge -->
              <div class="flex items-center gap-3 mb-5">
                <div :class="['w-10 h-10 rounded-xl flex items-center justify-center text-lg', riskConfig.iconBg]">
                  {{ riskConfig.icon }}
                </div>
                <div>
                  <div :class="['text-xs font-bold uppercase tracking-wider', riskConfig.labelColor]">진단 완료</div>
                  <div class="font-extrabold text-slate-900 text-sm">{{ riskConfig.title }}</div>
                </div>
              </div>

              <h3 class="text-xl font-extrabold text-slate-900 mb-2">
                맞춤형 무료 진단 리포트를<br>받아보세요
              </h3>
              <p class="text-slate-500 text-sm leading-relaxed">
                AI 도우미 전문가가 귀사의 진단 결과를 바탕으로
                <strong class="text-slate-700">구체적인 법적 리스크 항목과 개선 가이드</strong>를
                무료로 제공합니다.
              </p>
            </div>

            <!-- Form -->
            <form v-if="!submitted" @submit.prevent="handleSubmit" class="space-y-4">
              <div>
                <label class="block text-sm font-semibold text-slate-700 mb-1.5">담당자 이름 <span class="text-red-500">*</span></label>
                <input
                  v-model="form.name"
                  type="text"
                  required
                  placeholder="홍길동"
                  class="w-full px-4 py-3 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all placeholder:text-slate-300"
                />
              </div>
              <div>
                <label class="block text-sm font-semibold text-slate-700 mb-1.5">회사명 <span class="text-red-500">*</span></label>
                <input
                  v-model="form.company"
                  type="text"
                  required
                  placeholder="(주)인텔리콘"
                  class="w-full px-4 py-3 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all placeholder:text-slate-300"
                />
              </div>
              <div>
                <label class="block text-sm font-semibold text-slate-700 mb-1.5">이메일 <span class="text-red-500">*</span></label>
                <input
                  v-model="form.email"
                  type="email"
                  required
                  placeholder="example@company.com"
                  class="w-full px-4 py-3 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all placeholder:text-slate-300"
                />
              </div>
              <div>
                <label class="block text-sm font-semibold text-slate-700 mb-1.5">연락처 <span class="text-slate-400 font-normal">(선택)</span></label>
                <input
                  v-model="form.phone"
                  type="tel"
                  placeholder="010-0000-0000"
                  class="w-full px-4 py-3 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all placeholder:text-slate-300"
                />
              </div>

              <div class="flex items-start gap-2 pt-1">
                <input
                  v-model="form.agree"
                  id="agree"
                  type="checkbox"
                  required
                  class="mt-0.5 w-4 h-4 rounded border-slate-300 text-blue-600 focus:ring-blue-500"
                />
                <label for="agree" class="text-xs text-slate-500 leading-relaxed cursor-pointer">
                  <span class="text-blue-600 font-semibold">개인정보처리방침</span>에 동의하며,
                  진단 리포트 발송을 위한 개인정보 수집·이용에 동의합니다.
                </label>
              </div>

              <button
                type="submit"
                :disabled="loading"
                class="w-full py-3.5 bg-blue-600 text-white font-bold rounded-xl hover:bg-blue-700 transition-all hover:shadow-lg hover:shadow-blue-500/20 disabled:opacity-60 disabled:cursor-not-allowed flex items-center justify-center gap-2 mt-2"
              >
                <svg v-if="loading" class="w-4 h-4 animate-spin" fill="none" viewBox="0 0 24 24">
                  <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"/>
                  <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z"/>
                </svg>
                {{ loading ? '제출 중...' : '무료 진단 리포트 받기' }}
              </button>

              <p class="text-center text-xs text-slate-400">
                영업일 기준 1일 이내 이메일로 발송됩니다
              </p>
            </form>

            <!-- Success state -->
            <div v-else class="py-6 text-center">
              <div class="w-16 h-16 bg-emerald-100 rounded-full flex items-center justify-center mx-auto mb-5">
                <svg class="w-8 h-8 text-emerald-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 13l4 4L19 7"/>
                </svg>
              </div>
              <h3 class="text-xl font-extrabold text-slate-900 mb-2">신청이 완료되었습니다!</h3>
              <p class="text-slate-500 text-sm leading-relaxed mb-6">
                <strong class="text-slate-700">{{ form.email }}</strong>으로<br>
                영업일 기준 1일 이내 맞춤형 진단 리포트를 보내드립니다.
              </p>
              <button
                @click="$emit('update:modelValue', false)"
                class="px-6 py-2.5 bg-blue-600 text-white text-sm font-semibold rounded-xl hover:bg-blue-700 transition-colors"
              >
                닫기
              </button>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  modelValue: { type: Boolean, default: false },
  riskLevel: { type: String, default: 'medium' }, // 'low' | 'medium' | 'high'
})
defineEmits(['update:modelValue'])

const form = ref({ name: '', company: '', email: '', phone: '', agree: false })
const loading = ref(false)
const submitted = ref(false)

const riskConfig = computed(() => ({
  low:    { icon: '🟢', iconBg: 'bg-emerald-100', labelColor: 'text-emerald-600', title: '낮은 리스크 — 관리 가능 수준' },
  medium: { icon: '🟡', iconBg: 'bg-amber-100',   labelColor: 'text-amber-600',   title: '중간 리스크 — 즉시 점검 필요' },
  high:   { icon: '🔴', iconBg: 'bg-red-100',     labelColor: 'text-red-600',     title: '높은 리스크 — 긴급 대응 필요' },
}[props.riskLevel]))

async function handleSubmit() {
  loading.value = true
  await new Promise(r => setTimeout(r, 1200))
  loading.value = false
  submitted.value = true
}
</script>

<style scoped>
.modal-enter-active { transition: all 0.25s ease-out; }
.modal-leave-active { transition: all 0.2s ease-in; }
.modal-enter-from  { opacity: 0; transform: scale(0.95) translateY(8px); }
.modal-leave-to   { opacity: 0; transform: scale(0.95) translateY(8px); }
</style>
