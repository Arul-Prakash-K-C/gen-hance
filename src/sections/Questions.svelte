<script>
  import { questions } from '../lib/site.js';
  import { t } from '../lib/lang.svelte.js';
  import { rise } from '../lib/motion.js';
</script>

<section id="questions" data-tone="light" class="bg-paper pt-24 pb-10 short:pt-20! short:pb-5!">
  <div class="wrap grid gap-10 side:grid-cols-[1fr_1.5fr] side:gap-20 short:grid-cols-[1fr_2.2fr]! short:gap-8!">
    <div {@attach rise()}><h2 class="title">{t('Parents')}<br />{t('often ask.')}</h2></div>
    <div>
      {#each questions as [q, a], i}
        <details class="group border-t border-line" open={i === 0} name="questions">
          <summary class="flex cursor-pointer list-none items-center justify-between gap-6 name py-4.5 short:py-2! side:py-[min(1.5rem,2.4svh)] [&::-webkit-details-marker]:hidden">
            {t(q)}
            <svg viewBox="0 0 24 24" class="size-6 shrink-0 text-wood transition-transform duration-300 group-open:rotate-45" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="M12 5V19M5 12H19" /></svg>
          </summary>
          <p class="max-w-[40rem] pb-6 short:pb-3! short:text-base! text-lg leading-relaxed text-soft">{t(a)}</p>
        </details>
      {/each}
    </div>
  </div>
</section>
