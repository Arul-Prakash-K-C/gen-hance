<script>
  import { classParts } from '../lib/site.js';
  import { rise } from '../lib/motion.js';
</script>

<section id="classes" data-tone="light" class="grid bg-white lg:grid-cols-2">
  <div class="order-2 flex flex-col justify-center pt-8 pb-8 lg:pt-24 lg:pb-8 pr-[clamp(1.25rem,4vw,5rem)] pl-[max(clamp(1.25rem,4vw,4rem),calc((100vw-96rem)/2+4rem))] lg:order-1">
    <h2 class="title">What happens<br />in a class.</h2>
    <dl class="mt-6 lg:mt-[min(2.5rem,4svh)]" {@attach rise()}>
      {#each classParts as { name, text }}
        <div class="grid gap-x-8 gap-y-1 border-t border-line py-4 lg:py-[min(1.5rem,2svh)] sm:grid-cols-[13rem_1fr]">
          <dt class="name">{name}</dt>
          <dd class="text-[1.08rem] leading-relaxed text-soft">{text}</dd>
        </div>
      {/each}
    </dl>
  </div>
  <img data-skip src="./media/class-beads.webp" alt="A wooden abacus with a number set on it" width="1300" height="1500" loading="lazy" class="order-1 h-[22svh] w-full object-cover lg:order-2 lg:h-full" />
</section>
