<script>
  // The big rod counts along: it shows 1 beside the first gain and 5 beside the last.
  import { onMount } from 'svelte';
  import Rod from '../lib/Rod.svelte';
  import { gains } from '../lib/site.js';
  import { t } from '../lib/lang.svelte.js';
  let list, at = $state(0);
  onMount(() => {
    const io = new IntersectionObserver((es) => es.forEach((e) => { if (e.isIntersecting) at = [...list.children].indexOf(e.target); }), { rootMargin: '-49% 0px -49% 0px' });
    [...list.children].forEach((li) => io.observe(li));
    return () => io.disconnect();
  });
</script>

<section id="benefits" data-tone="light" class="bg-paper">
  <div class="wrap grid grid-cols-[4.5rem_minmax(0,1fr)] gap-x-7 side:grid-cols-[1fr_1.6fr] side:gap-x-16">
    <h2 class="title sticky top-18 z-10 col-span-2 self-start bg-paper pt-5 pb-4 side:top-28 short:top-20! side:col-span-1 side:col-start-1 side:row-start-1 side:max-w-[9ch] side:p-0">{t('Five things the beads train.')}</h2>
    <div class="side:col-start-1 side:row-start-1">
      <div class="sticky top-0 grid h-svh place-items-center side:content-end side:justify-items-start side:pb-[7svh] side:pl-[3vw]"><Rod digit={at + 1} class="h-auto w-full side:h-[min(48svh,100svh-28rem)] short:h-[36svh]! side:w-auto" /></div>
    </div>
    <ol bind:this={list} data-stops="center" class="py-[28svh] side:col-start-2 side:row-start-1">
      {#each gains as { name, text }, i}
        <li class={['flex min-h-[44svh] flex-col justify-center transition-opacity duration-300', at === i ? '' : 'opacity-0']}>
          <h3 class="word font-medium text-[min(2.5rem,10vw)] sm:text-[clamp(2.5rem,8vw,8.4rem)] leading-[0.95] tracking-[-0.055em]">{t(name)}</h3>
          <p class="lead mt-4 max-w-[31rem]">{t(text)}</p>
        </li>
      {/each}
    </ol>
  </div>
</section>
