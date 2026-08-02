<script setup>
defineEmits(['close'])
</script>

<template>
  <section
    id="quiz"
    class="mx-6 mb-20 bg-cream px-6 py-12 text-center sm:mx-[7vw] sm:mb-[90px] sm:p-16"
    aria-live="polite"
  >
    <p class="mb-6 text-xs font-semibold tracking-[0.18em] text-accent">TVOJ KVIZ</p>
    <h2 class="mb-4 font-display text-[clamp(2.3rem,4vw,4.2rem)] leading-[1.05] font-medium tracking-[-0.04em]">
      Odlično, začniva.
    </h2>
    <p class="mx-auto mb-7 max-w-[620px] leading-7 text-[#555a52]">
      Naslednji korak bo tukaj prikazal vprašanja o tvojem življenjskem slogu in oblačilnih navadah.
    </p>
    <button
      class="border border-ink bg-transparent px-6 py-3 transition-colors hover:bg-ink hover:text-paper"
      type="button"
      @click="$emit('close')"
    >
      Zapri
    </button>
  </section>
</template>
