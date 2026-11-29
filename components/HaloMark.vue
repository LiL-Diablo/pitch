<script setup lang="ts">
// The AgentHalo mark, same drawing as extension/src/sidepanel/HaloMark.tsx.
// The halo's colour shows the state: green protected · amber needs approval · red blocked · blue frozen.
// pulse: the halo glows softly. ignite: the halo starts off (grey) and lights up after `ignite` ms.
const props = withDefaults(defineProps<{
  state?: 'protected' | 'confirm' | 'blocked' | 'frozen' | 'off'
  size?: number
  pulse?: boolean
  ignite?: number
}>(), { state: 'protected', size: 120, pulse: false, ignite: 0 })

const COLOR = {
  protected: '#3DDC5F',
  confirm: '#E0A94A',
  blocked: '#FF5C5C',
  frozen: '#5EA2FF',
  off: '#3A4147',
} as const
</script>

<template>
  <svg :width="props.size" :height="props.size" viewBox="0 0 1024 1024" role="img" :aria-label="`AgentHalo, ${props.state}`">
    <rect width="1024" height="1024" rx="236" fill="#121517" stroke="#262B2F" stroke-width="24" />
    <ellipse cx="512" cy="322" rx="248" ry="90" fill="none" :stroke="COLOR[props.state]" stroke-width="60"
      :stroke-dasharray="props.state === 'frozen' ? '150 80' : undefined"
      :class="{ 'halo-pulse': props.pulse && !props.ignite, 'halo-ignite': props.ignite > 0 }"
      :style="{ '--halo': COLOR[props.state], '--ignite-delay': `${props.ignite}ms` }" />
    <rect x="292" y="467" width="440" height="408" rx="137" fill="#F7F8FA" />
  </svg>
</template>
