<script setup lang="ts">
import { computed } from 'vue'
import LogoTile from './LogoTile.vue'

/**
 * The HF Finance lockup: the Hello Friday mark in its tile, then the wordmark,
 * set in the UI font and coloured by the surrounding text colour. `lightColor` still sets it directly for callers
 * that pass one; `darkColor` is kept for compatibility and unused.
 */
interface Props {
  darkColor?: string
  lightColor?: string
}

const props = withDefaults(defineProps<Props>(), {
  darkColor: undefined,
  lightColor: undefined,
})

const style = computed(() => (props.lightColor ? { color: props.lightColor } : undefined))
</script>

<template>
  <svg
    viewBox="0 0 200 48"
    xmlns="http://www.w3.org/2000/svg"
    fill="none"
    :style="style"
    role="img"
    aria-label="HF Finance"
  >
    <LogoTile />
    <text x="60" y="33" fill="currentColor" font-family="Geist Variable, ui-sans-serif, system-ui, sans-serif" font-size="24" font-weight="600" letter-spacing="-0.5">HF Finance</text>
  </svg>
</template>
