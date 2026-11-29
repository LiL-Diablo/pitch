<script setup lang="ts">
// Counts from 0 to `to` each time the slide is entered. Shows the final value otherwise (export, overview).
import { ref } from 'vue'
import { onSlideEnter, onSlideLeave } from '@slidev/client'

const props = withDefaults(defineProps<{ to: number; duration?: number; delay?: number }>(), { duration: 1400, delay: 400 })
const value = ref(props.to)
let raf = 0
let timer: ReturnType<typeof setTimeout> | undefined

function run() {
  cancelAnimationFrame(raf)
  clearTimeout(timer)
  value.value = 0
  timer = setTimeout(() => {
    const start = performance.now()
    const step = (now: number) => {
      const p = Math.min(1, (now - start) / props.duration)
      value.value = Math.round(props.to * (1 - (1 - p) ** 3))
      if (p < 1) raf = requestAnimationFrame(step)
    }
    raf = requestAnimationFrame(step)
  }, props.delay)
}

onSlideEnter(run)
onSlideLeave(() => {
  cancelAnimationFrame(raf)
  clearTimeout(timer)
  value.value = props.to
})
</script>

<template>
  <span>{{ value }}</span>
</template>
