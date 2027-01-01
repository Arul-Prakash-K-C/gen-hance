<script>
  import { stages } from '../lib/site.js';
  import { t } from '../lib/lang.svelte.js';
  const alts = ['Corner of a wooden abacus with every bead at rest', 'Rows of beads seen from above', 'Beads close together on the rods', 'Only glowing beads, on a dark ground'];
</script>

<section id="programme" data-tone="light" class="flex flex-col bg-paper pt-24 short:pt-20!">
  <div class="wrap flex flex-wrap items-end justify-between gap-x-16 gap-y-6">
    <h2 class="title">{t('From the hands')}<br />{t('to the mind.')}</h2>
    <p class="lead max-w-[27rem] text-soft">{t('Four stages, taken one at a time. A child moves on when the last one feels easy.')}</p>
  </div>
  <ol class="mt-8 short:mt-4! flex grow snap-x snap-mandatory overflow-x-auto [scrollbar-width:none] lg:grid lg:grid-cols-4">
    {#each stages as { name, text, where }, i}
      <li class={['w-[80vw] shrink-0 snap-start sm:w-[46vw] lg:w-auto', i === 3 ? 'dark bg-deep text-white' : 'bg-white']}>
        <img src="./media/s{i + 1}.webp" alt={t(alts[i])} width="900" height="1200" loading="lazy" class="h-[36svh] short:h-[24svh]! w-full object-cover lg:h-[clamp(8.5rem,100svh-32.5rem,42svh)]" />
        <div class="px-[clamp(1.25rem,2vw,2.25rem)] pt-6 pb-10 short:pt-3! short:pb-4!">
          <p class={['font-semibold', i === 3 ? 'text-glow' : 'text-wood']}>{t(where)}</p>
          <h3 class="name mt-2">{t(name)}</h3>
          <p class={['mt-3 text-[1.05rem] leading-relaxed', i === 3 ? 'text-mist' : 'text-soft']}>{t(text)}</p>
        </div>
      </li>
    {/each}
  </ol>
</section>
