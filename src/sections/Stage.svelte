<script>
  // Scrolling moves the camera over a wooden abacus. At the end the table goes away and only the beads stay.
  import { onMount } from 'svelte';
  import { calm } from '../lib/motion.js';
  import { canEnquire } from '../lib/site.js';
  import { t } from '../lib/lang.svelte.js';

  const FRAMES = { wide: 140, tall: 104 }, END = 1.35;
  // The place in the film for each of the five scenes. The page stops only at these, see steps.js.
  const STOPS = [0, 0.3, 0.555, 0.87, END], LAST = STOPS.length - 1;
  let track, canvas, p = $state(0);
  const on = (a, b) => p >= a && p <= b;
  let dark = $derived(p > 0.82);

  const place = (x) => {
    const i = Math.min(LAST - 1, Math.floor(x * LAST)), t = x * LAST - i;
    return (STOPS[i] + t * (STOPS[i + 1] - STOPS[i])) / END;
  };

  onMount(() => {
    const ctx = canvas.getContext('2d');
    let set, images = [], now = null, raf, shown = -1, dead = false;

    function draw() {
      const want = Math.round(now * (FRAMES[set] - 1));
      let best = -1; // the nearest frame that has arrived
      for (let d = 0; d < FRAMES[set] && best < 0; d++) best = images[want - d]?.ok ? want - d : images[want + d]?.ok ? want + d : -1;
      if (best < 0 || best === shown) return;
      shown = best;
      const im = images[best], { width: w, height: h } = canvas, s = Math.max(w / im.width, h / im.height);
      ctx.drawImage(im, (w - im.width * s) / 2, (h - im.height * s) / 2, im.width * s, im.height * s);
    }
    function tick() {
      raf = 0;
      const to = place(p);
      now = now === null || calm ? to : now + (to - now) * 0.35;
      draw();
      if (Math.abs(to - now) > 0.0005) raf = requestAnimationFrame(tick);
    }
    const wake = () => { raf ||= requestAnimationFrame(tick); };
    const scroll = () => {
      const b = track.getBoundingClientRect();
      p = Math.min(1, Math.max(0, -b.top / (b.height - innerHeight)));
      wake();
    };
    async function load(kind) {
      set = kind;
      const list = images = [], order = [];
      for (const step of [16, 8, 4, 2, 1]) for (let i = 0; i < FRAMES[kind]; i += step) if (!order.includes(i)) order.push(i);
      const get = async () => {
        while (order.length && !dead && set === kind) {
          const i = order.shift(), im = new Image();
          im.src = `./media/tour/${kind}/${String(i).padStart(3, '0')}.webp`;
          list[i] = im;
          try { await im.decode(); im.ok = true; shown = -1; wake(); } catch { /* the nearest frame is shown instead */ }
        }
      };
      await Promise.all(Array.from({ length: 6 }, get));
    }
    const size = () => {
      const w = canvas.clientWidth, h = canvas.clientHeight, dpr = Math.min(devicePixelRatio, 2);
      canvas.width = w * dpr; canvas.height = h * dpr;
      shown = -1;
      const kind = w / h < 1.15 ? 'tall' : 'wide';
      if (kind !== set) load(kind);
      scroll();
    };
    const ro = new ResizeObserver(size);
    ro.observe(canvas);
    addEventListener('scroll', scroll, { passive: true });
    return () => { dead = true; cancelAnimationFrame(raf); ro.disconnect(); removeEventListener('scroll', scroll); };
  });
</script>

<section id="top" data-scenes={STOPS.length} data-tone={dark ? 'dark' : 'light'} bind:this={track} class="relative h-[500svh]" aria-label={t('From the abacus to the mind')}>
  <div class="sticky top-0 h-svh overflow-hidden bg-[#e4e4e4]">
    <canvas bind:this={canvas} class="absolute inset-0 size-full" role="img" aria-label={t('A wooden abacus. Its beads slide into place, then the frame fades and the beads are left glowing in the dark')}></canvas>

    <div class={['beat pt-24 lg:pt-[13svh] short:pt-18!', on(0, 0.06) && 'on']}>
      <h1 class="huge short:text-[12svh]! lg:text-[min(8.6vw,14.5svh)]!">{t('Small beads.')}<br />{t('Big confidence.')}</h1>
      <div class="mt-5 short:mt-3! flex flex-wrap items-center gap-x-8 gap-y-5 lg:mt-7">
        <p class="lead max-w-[23rem]">{t('Abacus and mental maths classes for children.')}</p>
        <div class="flex gap-2.5">
          <a href={canEnquire ? '#enquire' : '#play'} class="btn btn-ink max-[374px]:px-4">{canEnquire ? t('Enquire') : t('Play a bead game')}</a>
          <a href="#film" class="btn btn-line max-[374px]:px-4">{t('Watch the film')}</a>
        </div>
      </div>
    </div>

    <div class={['beat pt-24 lg:pt-[30svh]', on(0.19, 0.31) && 'on']}>
      <h2 class="title max-w-[9ch]">{t('A number you can hold.')}</h2>
      <p class="lead mt-5 max-w-[21rem]">{t('Each bead has a value. The child slides it, sees it and says it.')}</p>
    </div>

    <div class={['beat pt-24 lg:pt-[15svh] short:pt-20!', on(0.44, 0.56) && 'on']}>
      <div class="side:ml-auto side:w-[27vw]">
        <h2 class="title">{t('Move by move.')}</h2>
        <p class="lead mt-5 max-w-[21rem]">{t('Eyes, hands and mind work on the same sum, at the same time.')}</p>
      </div>
    </div>

    <div class={['beat pt-[66svh] text-center side:pt-[71svh]', on(0.69, 0.79) && 'on']}>
      <h2 class="title tabular-nums max-sm:text-[min(2.6rem,10vw)]!">1,234,567,898,765</h2>
      <p class="lead mx-auto mt-3 max-w-[30rem]">{t('That is the number on this abacus. Reading it takes practice, and practice is what we do.')}</p>
    </div>

    <div class={['beat dark pt-[66svh] text-center text-white side:pt-[71svh]', on(0.9, 1) && 'on']}>
      <h2 class="title">{t('Then the abacus goes away.')}</h2>
      <p class="lead mx-auto mt-3 max-w-[30rem] text-mist">{t('The beads stay in the child’s mind, and keep moving. That is mental maths.')}</p>
    </div>
  </div>
</section>

<style>
  .beat {
    position: absolute; inset: 0; width: 100%; max-width: 96rem; margin-inline: auto; padding-inline: clamp(1.25rem, 4vw, 4rem);
    opacity: 0; visibility: hidden; transform: translateY(1.5rem); transition: opacity 0.35s, transform 0.6s var(--ease-bead), visibility 0s 0.35s;
  }
  .on { opacity: 1; visibility: visible; transform: none; transition-delay: 0s; }
</style>
