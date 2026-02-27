<template>
  <div class="min-h-screen bg-white">
    <NavBar />
    <main>
      <HeroSection />
      <ProblemSection />
      <SolutionSection />
      <HowItWorksSection />
      <ComparisonSection />
      <TractionSection />
      <RevenueSection />
      <DiagnosisSection />
      <PricingSection />
      <RoadmapSection />
      <CTASection />
    </main>
    <FooterSection />
  </div>
</template>

<script setup>
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import ProblemSection from './components/ProblemSection.vue'
import SolutionSection from './components/SolutionSection.vue'
import HowItWorksSection from './components/HowItWorksSection.vue'
import ComparisonSection from './components/ComparisonSection.vue'
import TractionSection from './components/TractionSection.vue'
import RevenueSection from './components/RevenueSection.vue'
import DiagnosisSection from './components/DiagnosisSection.vue'
import PricingSection from './components/PricingSection.vue'
import RoadmapSection from './components/RoadmapSection.vue'
import CTASection from './components/CTASection.vue'
import FooterSection from './components/FooterSection.vue'
</script>
