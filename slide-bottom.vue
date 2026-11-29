<script setup lang="ts">
// Decorations from the reference deck (lime pill bands, chevrons, dot groups), drawn behind every slide.
// Pick one per slide with `deco: a | b | c | d | none` in its frontmatter; otherwise it rotates.
import { computed, unref } from 'vue'
import { useSlideContext } from '@slidev/client'
const { $page, $frontmatter } = useSlideContext()
const variant = computed(() => (unref($frontmatter) as any)?.deco ?? ['b', 'd', 'c', 'd'][unref($page) % 4])
</script>

<template>
  <div v-if="variant !== 'none'" class="deco" :class="`deco-${variant}`" aria-hidden="true">
    <div class="band b1" /><div class="band b2" /><div class="band b3" />
    <div class="arc" />
    <div class="chev"><i /><i /></div>
    <div class="dots"><i /><i /><i /></div>
  </div>
</template>
