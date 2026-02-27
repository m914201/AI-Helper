<template>
  <nav
    :class="[
      'fixed top-0 left-0 right-0 z-50 transition-all duration-300',
      isScrolled
        ? 'bg-white/95 backdrop-blur-md shadow-sm border-b border-slate-100'
        : 'bg-transparent'
    ]"
  >
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
        <!-- Logo -->
        <a href="#" class="flex items-center gap-2.5">
          <div class="w-8 h-8 bg-blue-600 rounded-lg flex items-center justify-center flex-shrink-0">
            <svg class="w-4.5 h-4.5 text-white" width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
              <path d="M12 1L3 5v6c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V5l-9-4zm-1 14l-3-3 1.41-1.41L11 12.17l4.59-4.58L17 9l-6 6z"/>
            </svg>
          </div>
          <span :class="['font-bold text-lg tracking-tight', isScrolled ? 'text-slate-900' : 'text-white']">
            AI 도우미
          </span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-7">
          <a
            v-for="link in navLinks"
            :key="link.href"
            :href="link.href"
            :class="[
              'text-sm font-medium transition-colors',
              isScrolled ? 'text-slate-500 hover:text-blue-600' : 'text-slate-300 hover:text-white'
            ]"
          >
            {{ link.label }}
          </a>
        </div>

        <!-- CTA Buttons -->
        <div class="hidden md:flex items-center gap-3">
          <button
            :class="['text-sm font-medium px-3 py-1.5 rounded-lg transition-colors', isScrolled ? 'text-slate-500 hover:text-blue-600 hover:bg-blue-50' : 'text-slate-300 hover:text-white']"
          >
            로그인
          </button>
          <a
            href="#cta"
            class="px-4 py-2 bg-blue-600 text-white text-sm font-semibold rounded-lg hover:bg-blue-700 transition-all hover:shadow-md hover:shadow-blue-500/20"
          >
            무료 진단 시작
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          @click="mobileOpen = !mobileOpen"
          :class="['md:hidden p-2 rounded-lg transition-colors', isScrolled ? 'text-slate-600 hover:bg-slate-100' : 'text-white hover:bg-white/10']"
        >
          <svg v-if="!mobileOpen" class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
          </svg>
          <svg v-else class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
          </svg>
        </button>
      </div>
    </div>

    <!-- Mobile Menu -->
    <Transition name="slide-down">
      <div v-if="mobileOpen" class="md:hidden bg-white border-t border-slate-100 shadow-lg">
        <div class="px-4 py-4 space-y-1">
          <a
            v-for="link in navLinks"
            :key="link.href"
            :href="link.href"
            @click="mobileOpen = false"
            class="block px-3 py-2.5 text-slate-700 font-medium hover:text-blue-600 hover:bg-blue-50 rounded-lg transition-colors"
          >
            {{ link.label }}
          </a>
          <div class="pt-2 border-t border-slate-100 mt-2">
            <a
              href="#cta"
              @click="mobileOpen = false"
              class="block w-full px-4 py-3 bg-blue-600 text-white text-center text-sm font-semibold rounded-lg hover:bg-blue-700 transition-colors"
            >
              무료 진단 시작하기
            </a>
          </div>
        </div>
      </div>
    </Transition>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const mobileOpen = ref(false)

const navLinks = [
  { href: '#problem', label: '문제점' },
  { href: '#solution', label: '솔루션' },
  { href: '#comparison', label: '경쟁 우위' },
  { href: '#pricing', label: '요금제' },
  { href: '#roadmap', label: '로드맵' },
]

function handleScroll() {
  isScrolled.value = window.scrollY > 30
}

onMounted(() => window.addEventListener('scroll', handleScroll))
onUnmounted(() => window.removeEventListener('scroll', handleScroll))
</script>

<style scoped>
.slide-down-enter-active,
.slide-down-leave-active {
  transition: all 0.2s ease;
}
.slide-down-enter-from,
.slide-down-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}
</style>
