<script setup>
import BrandLogo from './BrandLogo.vue'

const currentYear = new Date().getFullYear()
</script>

<template>
  <footer class="grid grid-cols-[1fr_auto] items-center gap-3.5 border-t border-ink/15 px-6 py-10 sm:px-[5vw] md:grid-cols-[1fr_auto_1fr]">
    <BrandLogo />
    <p class="hidden text-xs text-[#696e67] md:block">Premišljena garderoba za resnično življenje.</p>
    <p class="justify-self-end text-xs text-[#696e67]">© {{ currentYear }}</p>
  </footer>
</template>
