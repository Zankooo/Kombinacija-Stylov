<script setup>
import { ref } from 'vue'
import HeroSection from './components/HeroSection.vue'
import ProcessSection from './components/ProcessSection.vue'
import QuizPanel from './components/QuizPanel.vue'
import SiteFooter from './components/SiteFooter.vue'
import SiteHeader from './components/SiteHeader.vue'
import StatementSection from './components/StatementSection.vue'
import { processSteps } from './data/processSteps'

const quizStarted = ref(false)

function startQuiz() {
  quizStarted.value = true
  window.setTimeout(() => {
    document.querySelector('#quiz')?.scrollIntoView({ behavior: 'smooth' })
  })
}
</script>

<template>
  <div class="mx-auto max-w-[1600px] overflow-hidden">
    <SiteHeader @start-quiz="startQuiz" />

    <main>
      <HeroSection @start-quiz="startQuiz" />
      <ProcessSection :steps="processSteps" />
      <StatementSection />
      <QuizPanel v-if="quizStarted" @close="quizStarted = false" />
    </main>

    <SiteFooter />
  </div>
</template>
