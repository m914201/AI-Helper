<template>
  <section id="cta" class="section-padding gradient-cta relative overflow-hidden">
    <!-- Background elements -->
    <div class="absolute top-0 right-0 w-96 h-96 bg-white/5 rounded-full blur-3xl -translate-y-1/2 translate-x-1/2 pointer-events-none" />
    <div class="absolute bottom-0 left-0 w-64 h-64 bg-white/5 rounded-full blur-3xl translate-y-1/2 -translate-x-1/2 pointer-events-none" />

    <div class="relative max-w-4xl mx-auto text-center">
      <div ref="ctaRef" :class="[isCtaVisible ? 'animate-fade-up' : 'opacity-0']">
        <!-- Icon -->
        <div class="w-16 h-16 bg-white/10 rounded-2xl flex items-center justify-center mx-auto mb-8">
          <svg class="w-8 h-8 text-white" fill="currentColor" viewBox="0 0 24 24">
            <path d="M12 1L3 5v6c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V5l-9-4zm-1 14l-3-3 1.41-1.41L11 12.17l4.59-4.58L17 9l-6 6z"/>
          </svg>
        </div>

        <h2 class="text-3xl sm:text-5xl font-extrabold text-white mb-6 leading-tight">
          법률의 장벽을 기술로 허물고,<br>
          기업이 본질에 집중하게 합니다.
        </h2>
        <p class="text-xl text-blue-100 mb-10 max-w-2xl mx-auto leading-relaxed">
          지금 바로, 리스크 없는 AI 도입을 시작하십시오.<br>
          <span class="font-semibold text-white">무료 진단 리포트</span>로 우리 기업의 법적 위험도를 파악하세요.
        </p>

        <!-- CTA Buttons -->
        <div class="flex flex-col sm:flex-row gap-4 justify-center mb-12">
          <a
            href="mailto:ceo@ai-helper.com"
            class="inline-flex items-center justify-center gap-2 px-8 py-4 bg-white text-blue-600 font-bold rounded-xl hover:bg-blue-50 transition-all hover:shadow-lg text-base"
          >
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
            </svg>
            무료 진단 요청하기
          </a>
          <a
            href="https://www.ai-helper.com"
            target="_blank"
            class="inline-flex items-center justify-center gap-2 px-8 py-4 border-2 border-white/40 text-white font-bold rounded-xl hover:bg-white/10 transition-all text-base"
          >
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9"/>
            </svg>
            웹사이트 방문
          </a>
        </div>

        <!-- Contact info -->
        <div class="flex flex-col sm:flex-row items-center justify-center gap-6 text-blue-100">
          <a href="mailto:ceo@ai-helper.com" class="flex items-center gap-2 hover:text-white transition-colors text-sm">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
            </svg>
            ceo@ai-helper.com
          </a>
          <div class="w-px h-4 bg-white/20 hidden sm:block" />
          <a href="https://www.ai-helper.com" class="flex items-center gap-2 hover:text-white transition-colors text-sm">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9"/>
            </svg>
            www.ai-helper.com
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { useIntersectionObserver } from '@/composables/useIntersectionObserver'

const { elementRef: ctaRef, isVisible: isCtaVisible } = useIntersectionObserver()
</script>
