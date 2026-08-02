<script setup>
defineEmits(['start-quiz'])
</script>

<template>
  <section
    class="grid min-h-0 grid-cols-1 items-center gap-16 px-6 py-16 sm:px-[7vw] lg:min-h-[690px] lg:grid-cols-[minmax(360px,0.9fr)_minmax(500px,1.1fr)] lg:gap-[7vw] lg:py-20"
    aria-labelledby="hero-title"
  >
    <div class="max-w-[680px]">
      <p class="mb-6 text-xs font-semibold tracking-[0.18em] text-accent">OSEBNI SLOG, BREZ UGIBANJA</p>
      <h1
        id="hero-title"
        class="mb-7 max-w-[700px] font-display text-[clamp(3.1rem,15vw,4.8rem)] leading-[0.94] font-medium tracking-[-0.055em] lg:text-[clamp(3.6rem,6.2vw,6.7rem)]"
      >
        Garderoba, ki je<br /><em class="font-medium text-accent">resnično tvoja.</em>
      </h1>
      <p class="mb-9 max-w-[570px] text-base leading-7 text-[#555a52]">
        Odkrij slog, ki ustreza tvojemu življenju. Mi pa ti pomagamo izbrati manj kosov, ustvariti več kombinacij in se vsak dan obleči z lahkoto.
      </p>
      <div class="flex flex-col items-start gap-7 sm:flex-row sm:items-center">
        <button
          class="inline-flex items-center gap-9 border-0 bg-accent px-6 py-4 text-white transition hover:-translate-y-0.5 hover:bg-[#ac4522]"
          type="button"
          @click="$emit('start-quiz')"
        >
          Odkrij svoj slog
          <span aria-hidden="true">→</span>
        </button>
        <a class="text-sm text-ink no-underline transition-colors hover:text-accent" href="#how-it-works">
          Poglej, kako deluje
        </a>
      </div>
    </div>

    <div
      class="mx-auto grid min-h-[390px] w-full max-w-[650px] rotate-1 grid-cols-[0.35fr_1.5fr_0.45fr] items-stretch sm:min-h-[460px] sm:grid-cols-[0.55fr_1.5fr_0.6fr] lg:min-h-[500px]"
      aria-label="Usklajena poletna garderoba"
    >
      <div class="my-10 mr-0 flex flex-col justify-between overflow-hidden bg-sage p-3 text-paper sm:mb-7 sm:p-5">
        <span class="font-display text-2xl sm:text-3xl">01</span>
        <p class="m-0 text-[0.55rem] leading-5 font-semibold tracking-[0.12em] uppercase sm:text-[0.68rem]">
          Poletna<br />eleganca
        </p>
      </div>

      <div class="relative min-w-[210px] overflow-hidden bg-[#dfd7c8] p-8 shadow-[0_24px_70px_rgba(43,47,39,0.16)] sm:min-w-[290px]">
        <div class="absolute -top-14 -right-14 size-[185px] rounded-full bg-[#c8865f]/60"></div>

        <div class="absolute inset-x-7 top-10 bottom-8" aria-hidden="true">
          <div class="absolute top-1 left-1/2 h-9 w-6 rounded-t-full border-[3px] border-b-0 border-[#716b61]"></div>

          <div
            class="absolute top-[50px] left-1/2 h-[210px] w-[180px] -translate-x-1/2 bg-[#f5f1e7] drop-shadow-[0_13px_12px_rgba(50,45,37,0.14)] sm:w-[220px]"
            style="clip-path: polygon(20% 0, 37% 8%, 63% 8%, 80% 0, 100% 22%, 84% 42%, 75% 33%, 75% 100%, 25% 100%, 25% 33%, 16% 42%, 0 22%)"
          >
            <div
              class="absolute top-2 left-[calc(50%-37px)] h-[52px] w-[37px] bg-[#e2ddd3]"
              style="clip-path: polygon(0 0, 100% 0, 85% 100%)"
            ></div>
            <div
              class="absolute top-2 right-[calc(50%-37px)] h-[52px] w-[37px] bg-[#e2ddd3]"
              style="clip-path: polygon(0 0, 100% 0, 15% 100%)"
            ></div>
            <div class="absolute top-14 left-1/2 h-[143px] w-px bg-[#d2cdc2]"></div>
          </div>

          <div
            class="absolute bottom-0 left-1/2 h-[200px] w-[150px] -translate-x-1/2 bg-[#97856d] shadow-[0_12px_20px_rgba(50,45,37,0.18)]"
            style="clip-path: polygon(0 0, 100% 0, 95% 100%, 55% 100%, 50% 24%, 45% 100%, 5% 100%)"
          ></div>
        </div>

        <p class="absolute right-6 bottom-3 m-0 text-[0.65rem] tracking-[0.18em] [writing-mode:vertical-rl]">
          ITALIAN RIVIERA
        </p>
      </div>

      <div class="mt-[90px] flex flex-col justify-between overflow-hidden bg-[#d9c4a2] p-3 sm:p-5">
        <span class="font-display text-2xl sm:text-3xl">30°</span>
        <p class="m-0 text-[0.55rem] leading-5 font-semibold tracking-[0.12em] uppercase sm:text-[0.68rem]">
          Lahkotno.<br />Premišljeno.
        </p>
      </div>
    </div>
  </section>
</template>
