<script>
  import { questions } from '../lib/site.js';
  import { rise } from '../lib/motion.js';
</script>

<section id="questions" data-tone="light" class="bg-paper pt-24 pb-10">
  <div class="wrap grid gap-10 lg:grid-cols-[1fr_1.5fr] lg:gap-20">
    <div {@attach rise()}><h2 class="title">Parents<br />often ask.</h2></div>
    <div>
      {#each questions as [q, a], i}
        <details class="group border-t border-line" open={i === 0} name="questions">
          <summary class="flex cursor-pointer list-none items-center justify-between gap-6 name py-4.5 lg:py-[min(1.5rem,2.4svh)] [&::-webkit-details-marker]:hidden">
            {q}
            <svg viewBox="0 0 24 24" class="size-6 shrink-0 text-wood transition-transform duration-300 group-open:rotate-45" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="M12 5V19M5 12H19" /></svg>
          </summary>
          <p class="max-w-[40rem] pb-6 text-lg leading-relaxed text-soft">{a}</p>
        </details>
      {/each}
    </div>
  </div>
</section>
