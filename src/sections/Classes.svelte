<script>
  import { classParts } from '../lib/site.js';
  import { t } from '../lib/lang.svelte.js';
  import { rise } from '../lib/motion.js';
</script>

<section id="classes" data-tone="light" class="grid bg-white side:grid-cols-2">
  <div class="order-2 flex flex-col justify-center pt-8 pb-8 side:pt-24 short:pt-20! short:pb-4! short:pl-[4vw]! side:pb-8 pr-[clamp(1.25rem,4vw,5rem)] pl-[max(clamp(1.25rem,4vw,4rem),calc((100vw-96rem)/2+4rem))] side:order-1">
    <h2 class="title">{t('What happens')}<br />{t('in a class.')}</h2>
    <dl class="mt-6 side:mt-[min(2.5rem,4svh)]" {@attach rise()}>
      {#each classParts as { name, text }}
        <div class="grid gap-x-8 gap-y-1 border-t border-line py-4 side:py-[min(1.5rem,2svh)] sm:grid-cols-[13rem_1fr] short:grid-cols-[8rem_1fr]! short:gap-x-4! short:py-2!">
          <dt class="name">{t(name)}</dt>
          <dd class="text-[1.08rem] short:leading-snug! leading-relaxed text-soft">{t(text)}</dd>
        </div>
      {/each}
    </dl>
  </div>
  <img data-skip src="./media/class-beads.webp" alt={t('A wooden abacus with a number set on it')} width="1300" height="1500" loading="lazy" class="order-1 h-[22svh] md:h-[34svh] w-full object-cover side:order-2 side:h-full" />
</section>
