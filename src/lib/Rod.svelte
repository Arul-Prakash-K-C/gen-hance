<script>
  // One rod of a soroban, set to a digit from 0 to 9. The beads slide when the digit changes.
  import { beadsOf } from './soroban.js';
  let { digit = 0, class: cls = '' } = $props();
  const id = $props.id();
  let b = $derived(beadsOf(digit));
  const shape = 'M-13 -21H13L45 -4Q48 0 45 4L13 21H-13L-45 4Q-48 0 -45 -4Z';
</script>

<svg viewBox="0 0 100 324" class={cls} role="img" aria-label="Abacus rod showing {digit}">
  <defs><linearGradient id={id} x1="0" y1="0" x2="0" y2="1"><stop stop-color="#d87a26" /><stop offset=".48" stop-color="#eda054" /><stop offset=".52" stop-color="#c9640f" /><stop offset="1" stop-color="#9c4306" /></linearGradient></defs>
  <rect x="46.5" width="7" height="324" fill="#d3a468" />
  <g fill="url(#{id})">
    <path d={shape} style="transform:translate(50px,{b.upper ? 65 : 23}px)" />
    {#each [0, 1, 2, 3] as i}<path d={shape} style="transform:translate(50px,{124 + i * 43 + (i < b.lower ? 0 : 42)}px); transition-delay:{i * 35}ms" />{/each}
  </g>
  <rect y="89" width="100" height="11" rx="2" fill="currentColor" />
</svg>

<style>path { transition: transform 0.55s var(--ease-bead); }</style>
