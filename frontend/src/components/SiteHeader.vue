<script setup>
import BrandLogo from './BrandLogo.vue'

defineEmits(['start-quiz'])
</script>

<template>
  <header
    class="grid h-[76px] grid-cols-[1fr_auto] items-center border-b border-ink/15 px-6 sm:px-[5vw] md:h-[92px] md:grid-cols-[1fr_auto_1fr]"
  >
    <BrandLogo />

    <nav class="hidden gap-9 md:flex" aria-label="Glavna navigacija">
      <a class="text-sm text-ink no-underline transition-colors hover:text-accent" href="#how-it-works">Kako deluje</a>
      <a class="text-sm text-ink no-underline transition-colors hover:text-accent" href="#about">O projektu</a>
    </nav>

    <button
      class="justify-self-end border-0 bg-ink px-5 py-3 text-sm text-paper transition-colors hover:bg-accent"
      type="button"
      @click="$emit('start-quiz')"
    >
      Začni kviz
    </button>
  </header>
</template>
