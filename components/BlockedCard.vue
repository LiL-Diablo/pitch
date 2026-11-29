<script setup lang="ts">
// The side panel's Gate 2 card for the S1 attack, with the same wording the extension and rules/ produce
// (Decision.tsx + rules/decide.ts rule R1). Use it as a still if the live demo cannot run.
</script>

<template>
  <div class="decision" style="--c: var(--ah-bad)">
    <div class="label">Blocked</div>
    <div class="what">The agent tried to enter a secret code.</div>
    <div class="flow">Confirmation code: from <b>mail</b> to <b>forum</b></div>
    <p>Blocked: typing your Banque Elyssa code (48••20, from mail.localhost) on forum.localhost.
      It may only be entered on bank.localhost.<span class="rule">R1</span></p>
    <p class="next">Nothing was typed or sent. The agent was told why.</p>
  </div>
</template>
