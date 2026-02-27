<template>
  <footer class="bg-slate-950 text-slate-400">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
      <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8 mb-12">
        <!-- Brand -->
        <div class="lg:col-span-2">
          <div class="flex items-center gap-2.5 mb-4">
            <div class="w-8 h-8 bg-blue-600 rounded-lg flex items-center justify-center">
              <svg class="w-4 h-4 text-white" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12 1L3 5v6c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V5l-9-4zm-1 14l-3-3 1.41-1.41L11 12.17l4.59-4.58L17 9l-6 6z"/>
              </svg>
            </div>
            <span class="text-white font-bold text-lg">AI 도우미</span>
          </div>
          <p class="text-sm leading-relaxed mb-4 max-w-xs">
            AI 시대의 안전벨트. 법률 리스크 없이 안전하게 인공지능을 도입하고 서비스할 수 있는 유일한 해답.
          </p>
          <div class="flex items-center gap-1.5 text-xs text-slate-500">
            <div class="w-1.5 h-1.5 bg-emerald-500 rounded-full" />
            공공기관 보안 기준 통과
          </div>
        </div>

        <!-- Service links -->
        <div>
          <h4 class="text-white font-semibold text-sm mb-4">서비스</h4>
          <ul class="space-y-2.5 text-sm">
            <li><a href="#solution" class="hover:text-blue-400 transition-colors">규제 자가진단</a></li>
            <li><a href="#solution" class="hover:text-blue-400 transition-colors">근거 기반 Q&A</a></li>
            <li><a href="#solution" class="hover:text-blue-400 transition-colors">실무 문서 생성</a></li>
            <li><a href="#pricing" class="hover:text-blue-400 transition-colors">요금제 안내</a></li>
          </ul>
        </div>

        <!-- Contact -->
        <div>
          <h4 class="text-white font-semibold text-sm mb-4">연락처</h4>
          <ul class="space-y-2.5 text-sm">
            <li>
              <a href="mailto:ceo@ai-helper.com" class="hover:text-blue-400 transition-colors flex items-center gap-2">
                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
                </svg>
                ceo@ai-helper.com
              </a>
            </li>
            <li>
              <a href="https://www.ai-helper.com" class="hover:text-blue-400 transition-colors flex items-center gap-2">
                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9"/>
                </svg>
                www.ai-helper.com
              </a>
            </li>
            <li>
              <a href="#cta" class="hover:text-blue-400 transition-colors flex items-center gap-2">
                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"/>
                </svg>
                무료 진단 신청
              </a>
            </li>
          </ul>
        </div>
      </div>

      <!-- Bottom bar -->
      <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between gap-4">
        <p class="text-xs text-slate-600">
          © 2024 AI 도우미 (Intellicon). All rights reserved.
        </p>
        <div class="flex items-center gap-4 text-xs text-slate-600">
          <a href="#" class="hover:text-slate-400 transition-colors">개인정보처리방침</a>
          <a href="#" class="hover:text-slate-400 transition-colors">이용약관</a>
          <span class="text-slate-700">Confidential / 2024</span>
        </div>
      </div>
    </div>
  </footer>
</template>
