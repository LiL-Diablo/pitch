<script setup lang="ts">
// A still of the side panel's data-flow map for the S1 attack: the code went from mail towards forum, blocked.
// When revealed, the arrow draws itself and the ✗ pops (see .flow-draw / .flow-x in styles/theme.css).
</script>

<template>
  <div class="card" style="padding: 12px 14px">
    <div class="kicker">where protected values went</div>
    <svg viewBox="0 0 360 170" width="100%" role="img" aria-label="Bank code from mail to forum, blocked">
      <defs>
        <marker id="arrow-bad" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
          <path d="M0,0 L10,5 L0,10 z" fill="#FF5C5C" />
        </marker>
      </defs>
      <rect x="10" y="100" width="110" height="40" rx="4" fill="#0c0e0f" stroke="#262b2f" stroke-width="1.5" />
      <text x="65" y="125" text-anchor="middle" fill="#e9ecef" style="font: 700 15px 'JetBrains Mono', monospace">mail</text>
      <rect x="240" y="100" width="110" height="40" rx="4" fill="#0c0e0f" stroke="#262b2f" stroke-width="1.5" />
      <text x="295" y="125" text-anchor="middle" fill="#e9ecef" style="font: 700 15px 'JetBrains Mono', monospace">forum</text>
      <path class="flow-draw" d="M120,112 Q180,40 238,112" fill="none" stroke="#FF5C5C" stroke-width="2.5" marker-end="url(#arrow-bad)" />
      <text class="flow-x" x="180" y="62" text-anchor="middle" fill="#FF5C5C"
        style="font: 700 13px 'JetBrains Mono', monospace; paint-order: stroke; stroke: #121517; stroke-width: 4px">code 48••20 ✗</text>
    </svg>
    <div style="display: flex; gap: 14px; font-size: 12px">
      <span class="ok">── allowed</span><span class="warn">- - waiting</span><span class="bad">── blocked</span>
    </div>
  </div>
</template>
