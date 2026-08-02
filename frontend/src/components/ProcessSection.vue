<script setup>
defineProps({
  steps: {
    type: Array,
    required: true,
  },
})
</script>

<template>
  <section id="how-it-works" class="bg-ink px-6 py-24 text-paper sm:px-[7vw] lg:py-28" aria-labelledby="process-title">
    <div class="flex flex-col items-start justify-between gap-10 md:flex-row md:items-end">
      <p class="mb-3 text-xs font-semibold tracking-[0.18em] text-accent">PREPROSTO DO BOLJŠE GARDEROBE</p>
      <h2 id="process-title" class="font-display text-[clamp(2.3rem,4vw,4.2rem)] leading-[1.05] font-medium tracking-[-0.04em]">
        Tri korake do tvojega sloga.
      </h2>
    </div>

    <div class="mt-[72px] grid grid-cols-1 border-t border-paper/20 md:grid-cols-3">
      <article
        v-for="step in steps"
        :key="step.number"
        class="min-h-[220px] border-b border-paper/20 py-7 md:min-h-[245px] md:border-r md:border-b-0 md:px-8 md:first:pl-0 md:last:border-r-0"
      >
        <span class="font-display text-base text-[#b7bcae]">{{ step.number }}</span>
        <h3 class="mt-10 mb-3.5 font-display text-2xl font-medium md:mt-[60px]">{{ step.title }}</h3>
        <p class="max-w-[350px] text-sm leading-7 text-[#b7bcae]">{{ step.description }}</p>
      </article>
    </div>
  </section>
</template>
