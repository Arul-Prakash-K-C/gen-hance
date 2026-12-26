<script>
  // The big rod counts along: it shows 1 beside the first gain and 5 beside the last.
  import { onMount } from 'svelte';
  import Rod from '../lib/Rod.svelte';
  import { gains } from '../lib/site.js';
  let list, at = $state(0);
  onMount(() => {
    const io = new IntersectionObserver((es) => es.forEach((e) => { if (e.isIntersecting) at = [...list.children].indexOf(e.target); }), { rootMargin: '-49% 0px -49% 0px' });
    [...list.children].forEach((li) => io.observe(li));
    return () => io.disconnect();
  });
</script>

<section id="benefits" data-tone="light" class="bg-paper">
  <div class="wrap grid grid-cols-[4.5rem_1fr] gap-x-7 lg:grid-cols-[1fr_1.6fr] lg:gap-x-16">
    <h2 class="title sticky top-18 z-10 col-span-2 self-start bg-paper pt-5 pb-4 lg:top-28 lg:col-span-1 lg:col-start-1 lg:row-start-1 lg:max-w-[9ch] lg:p-0">Five things the beads train.</h2>
    <div class="lg:col-start-1 lg:row-start-1">
      <div class="sticky top-0 grid h-svh place-items-center lg:content-end lg:justify-items-start lg:pb-[7svh] lg:pl-[3vw]"><Rod digit={at + 1} class="h-auto w-full lg:h-[min(48svh,100svh-28rem)] lg:w-auto" /></div>
    </div>
    <ol bind:this={list} data-stops="center" class="py-[28svh] lg:col-start-2 lg:row-start-1">
      {#each gains as { name, text }, i}
        <li class={['flex min-h-[44svh] flex-col justify-center transition-opacity duration-300', at === i ? '' : 'opacity-0']}>
          <h3 class="font-medium text-[clamp(2.5rem,8vw,8.4rem)] leading-[0.95] tracking-[-0.055em]">{name}</h3>
          <p class="lead mt-4 max-w-[31rem]">{text}</p>
        </li>
      {/each}
    </ol>
  </div>
</section>
