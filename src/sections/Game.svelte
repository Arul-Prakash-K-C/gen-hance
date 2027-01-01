<script>
  import { onMount, tick } from 'svelte';
  import { Abacus3D } from '../lib/abacus3d.js';
  import { digitsOf, MODES, question, valueOf } from '../lib/soroban.js';
  import { goTo } from '../lib/steps.js';
  import { t } from '../lib/lang.svelte.js';
  import { burst, rise, sound } from '../lib/motion.js';

  const TIME = 60, RODS = 3, PLACES = ['Hundreds', 'Tens', 'Ones'];
  let mode = $state('show'), phase = $state('ready'), left = $state(TIME), score = $state(0), solved = $state(0), streak = $state(0);
  let q = $state(null), value = $state(0), hint = $state(false), quiet = $state(false), locked = $state(false), failed = $state(false), said = $state('');
  let best = $state({}), record = $state(false), rods = $state([]);
  let flash = $state(null); // the number flashing now, '' between two numbers, null when none
  let canvas, box, panel, startBtn = $state(), abacus, timer, nextTimer, flashTimer;

  let digits = $derived(digitsOf(value, RODS));
  let info = $derived(MODES.find((m) => m.id === mode));

  const show = (v) => { value = v; abacus?.set(v); };
  const play = (kind) => { if (!quiet) sound(kind); };

  function next() {
    q = question(mode, solved, q?.text);
    hint = false;
    locked = false;
    show(q.start);
    if (q.flash) flashAll();
    else said = q.text;
  }

  /** Flash mind: show the numbers one by one. The clock and the beads wait until they are done. */
  function flashAll() {
    const list = q.flash;
    let i = 0;
    const on = () => {
      if (i === list.length) { flash = null; said = t('Now show the total.'); return; }
      flash = list[i++];
      said = `${flash}`;
      play('bead');
      flashTimer = setTimeout(() => { flash = ''; flashTimer = setTimeout(on, 220); }, 950);
    };
    flash = '';
    flashTimer = setTimeout(on, 450);
  }

  function start() {
    clearInterval(timer);
    clearTimeout(nextTimer);
    clearTimeout(flashTimer);
    flash = null;
    [left, score, solved, streak, record, phase, q] = [TIME, 0, 0, 0, false, 'playing', null];
    next();
    tick().then(() => goTo(panel));
    let last = performance.now();
    timer = setInterval(() => {
      const now = performance.now();
      if (!document.hidden && flash === null) left = Math.max(0, left - (now - last) / 1000); // the clock waits while the tab is hidden or numbers flash
      last = now;
      if (left === 0) finish();
    }, 100);
  }

  function finish() {
    clearInterval(timer);
    clearTimeout(nextTimer);
    phase = 'over';
    locked = false;
    record = score > (best[mode] ?? 0);
    if (record) {
      best[mode] = score;
      try { localStorage.setItem('bead-rush', JSON.stringify(best)); } catch { /* private window */ }
    }
    said = t('Time is up. You solved {n} and scored {s}.', { n: solved, s: score });
    play('end');
    setTimeout(() => startBtn?.focus({ preventScroll: true }), 50);
  }

  /** Every move ends here, from the beads, the keyboard or the plus and minus buttons. */
  function moved(v) {
    if (locked || flash !== null) { abacus?.set(value); return; }
    show(v);
    play('bead');
    if (phase !== 'playing' || v !== q.answer) return;
    locked = true;
    solved++;
    streak++;
    score += hint ? 5 : 10 + Math.min(streak - 1, 5) * 2;
    said = t('Yes, {n}.', { n: q.answer });
    play('right');
    burst(box);
    nextTimer = setTimeout(next, 750);
  }

  function turn(rod, by) {
    const d = [...digits];
    d[rod] = Math.min(9, Math.max(0, d[rod] + by));
    if (d[rod] !== digits[rod]) moved(valueOf(d));
  }

  function keys(e, rod) {
    const by = { ArrowUp: 1, ArrowDown: -1 }[e.key];
    if (by) turn(rod, by);
    else if (/^[0-9]$/.test(e.key)) turn(rod, Number(e.key) - digits[rod]);
    else return;
    e.preventDefault();
  }

  function setMode(id) {
    if (phase === 'playing') return;
    mode = id;
    phase = 'ready';
  }

  onMount(() => {
    try { best = JSON.parse(localStorage.getItem('bead-rush')) ?? {}; } catch { /* private window */ }
    try {
      abacus = new Abacus3D(canvas, { rods: RODS, value: 0, onChange: moved });
      abacus.pose({ width: 0.84, height: 0.88, y: -0.015, rx: 0.08 });
      abacus.onFrame = () => { const p = abacus.rodPixels(); if (Math.abs(p[0] - (rods[0] ?? -99)) > 1.5 || Math.abs(p[2] - rods[2]) > 1.5) rods = p; };
    } catch { failed = true; }
    return () => { clearInterval(timer); clearTimeout(nextTimer); clearTimeout(flashTimer); abacus?.destroy(); };
  });
</script>

<section id="play" data-tone="light" class="bg-paper pt-28 pb-10 short:pt-20!">
  <div class="wrap">
    <div class="flex flex-wrap items-end justify-between gap-x-16 gap-y-5" {@attach rise()}>
      <h2 class="title">Bead Rush</h2>
      <p class="lead max-w-[30rem] text-soft">{t('Try it yourself, at any age. You have sixty seconds. Slide the beads until the abacus shows the answer, and the next one comes by itself.')}</p>
    </div>

    <div bind:this={panel} data-block class="mt-8 short:mt-5! grid scroll-mt-2 overflow-hidden rounded-[1.25rem] bg-white side:grid-cols-[1fr_1.1fr]">
      <div class="flex flex-col p-[clamp(1.25rem,3vw,2.75rem)] phone:py-4 short:p-3!">
        <div class="flex items-center gap-4">
          <!-- the clock: one bead slides away every six seconds -->
          <div class="relative h-5 grow lg:h-7" role="timer" aria-label={t('{n} seconds left', { n: Math.ceil(left) })}>
            <div class="absolute inset-x-0 top-1/2 h-1 -translate-y-1/2 rounded bg-line"></div>
            {#each { length: 10 } as _, i}
              <span class="bead absolute inset-y-0 w-[8%] transition-[left,background-color] duration-500 ease-bead" style="left:{i < Math.ceil(left / 6) ? i * 8.2 : 100 - (10 - i) * 8.2}%; background:{i < Math.ceil(left / 6) ? 'var(--color-wood)' : '#d4d5d4'}"></span>
            {/each}
          </div>
          <span class="w-10 text-right text-xl font-medium tabular-nums" aria-hidden="true">{Math.ceil(left)}</span>
          <button class="grid size-11 place-items-center rounded-full hover:bg-black/8" aria-pressed={quiet} aria-label={t('Mute sounds')} onclick={() => (quiet = !quiet)}>
            <svg viewBox="0 0 24 24" class="size-6" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M4 9.5v5h3.5L12 18.5v-13L7.5 9.5z" /><path d={quiet ? 'M16 9.5l5 5M21 9.5l-5 5' : 'M15.5 9a4.2 4.2 0 010 6M18 6.5a7.8 7.8 0 010 11'} />
            </svg>
          </button>
        </div>

        <div class={['my-auto lg:py-8', phase === 'playing' ? 'py-3 short:py-1!' : 'py-6 phone:py-3 short:py-1!']}>
          {#if phase === 'playing'}
            <p class="hidden font-semibold text-soft lg:block">{t(info.help)}</p>
            <p class="text-[clamp(3.8rem,7.6vw,7.2rem)] lg:mt-2 leading-none font-medium tracking-[-0.05em] whitespace-nowrap tabular-nums">{#if q.flash}<span class={flash === null ? '' : 'text-wood'}>{flash ?? '= ?'}</span>&nbsp;{:else}{q.text}{/if}</p>
            <div class="mt-2 short:mt-0! min-h-13 lg:mt-5">
              {#if flash !== null}<p class="py-2.5 font-semibold text-soft">{t('Watch and add.')}</p>
              {:else if hint}<p class="max-w-[26rem] text-lg leading-snug font-semibold text-wood">{q.flash ? t('The numbers were {n}.', { n: q.flash.join(', ') }) : t(q.hint)}</p>
              {:else}<button class="-ml-1 min-h-11 px-1 font-semibold text-wood underline decoration-2 underline-offset-4 hover:text-ink" onclick={() => (hint = true)}>{q.flash ? t('Show me the numbers') : t('Show me a hint')}</button>{/if}
            </div>
          {:else}
            {#if phase === 'over'}
              <p class="text-xl font-semibold text-soft">{record ? t('A new best!') : solved ? t('Good work.') : t('Try again, one bead at a time.')}</p>
              <p class="mt-1 flex items-baseline gap-4"><span class="text-[clamp(4.5rem,10vw,8.5rem)] leading-none font-medium tracking-[-0.05em] text-wood tabular-nums">{score}</span><span class="text-xl font-semibold">{t('points, {n} solved', { n: solved })}</span></p>
            {/if}
            <fieldset class={phase === 'over' ? 'mt-6' : ''}>
              <legend class="mb-3 phone:mb-2 short:mb-1! text-xl font-semibold">{t('Pick a game')}</legend>
              {#each MODES as m}
                <label class={['mb-2.5 phone:mb-2 short:mb-1! flex cursor-pointer items-center gap-4 rounded-xl px-5 py-3.5 phone:py-2.5 short:py-1.5! transition-colors has-focus-visible:outline-3 has-focus-visible:outline-wood', mode === m.id ? 'bg-ink text-white' : 'bg-paper hover:bg-line']}>
                  <input type="radio" name="mode" value={m.id} checked={mode === m.id} onchange={() => setMode(m.id)} class="sr-only" />
                  <span class="bead h-6 w-8 shrink-0" style="background:{mode === m.id ? 'var(--color-glow)' : '#a9aba9'}"></span>
                  <span class="grow"><span class="block text-lg leading-tight font-semibold">{t(m.name)}</span><span class={['block text-sm font-medium short:hidden', mode === m.id ? 'text-white/75' : 'text-soft phone:hidden']}>{t(m.help)}</span></span>
                  {#if best[m.id]}<span class="text-right text-sm font-semibold">{t('Best')} <b class="block text-lg leading-none">{best[m.id]}</b></span>{/if}
                </label>
              {/each}
            </fieldset>
          {/if}
        </div>

        {#if phase === 'playing'}
          <dl class="flex gap-10 tiny:hidden">
            {#each [[t('Score'), score], [t('Solved'), solved], [t('In a row'), streak]] as [k, v]}
              <div><dt class="text-sm font-semibold text-soft">{k}</dt><dd class="text-3xl font-medium tabular-nums">{v}</dd></div>
            {/each}
          </dl>
        {:else}
          <button bind:this={startBtn} class="btn btn-ink w-full text-lg" onclick={start}>{phase === 'over' ? t('Play again') : t('Start the clock')}</button>
        {/if}
      </div>

      <div bind:this={box} class="relative bg-[#d9dad9] pb-22 phone:pb-20 short:pb-15!">
        <!-- svelte-ignore a11y_no_interactive_element_to_noninteractive_role -->
        <canvas bind:this={canvas} class={['block w-full touch-manipulation lg:h-[min(33rem,55svh)] short:h-[56svh]!', phase === 'playing' ? 'h-[min(24rem,40svh)] tiny:h-[36svh]' : 'h-[min(24rem,26svh)]', failed && 'hidden']} role="img" aria-label={t('Abacus showing {n}', { n: value })}></canvas>
        <div class={['bottom-4 h-16 phone:bottom-2 short:bottom-2! short:h-12!', failed ? 'grid min-h-60 grid-cols-3 place-items-center' : 'absolute inset-x-0']}>
          {#each PLACES as place, i}
            <div class={failed ? '' : 'absolute -translate-x-1/2'} style={failed ? '' : `left:${rods[i] ?? 0}px; visibility:${rods.length ? 'visible' : 'hidden'}`}>
              {#if failed}<button class="btn btn-line w-14 px-0!" aria-label={t('{n}: one more', { n: t(place) })} onclick={() => turn(i, 1)}>+</button>{/if}
              <div role="spinbutton" tabindex="0" aria-label={t('{n} rod. Arrow keys move the beads', { n: t(place) })} aria-valuenow={digits[i]} aria-valuemin="0" aria-valuemax="9" onkeydown={(e) => keys(e, i)}
                class={['grid h-16 w-14 short:h-12! short:w-9! short:text-3xl! place-items-center rounded-xl text-4xl font-medium tabular-nums transition-colors', phase !== 'playing' && 'phone:w-9 phone:h-12 phone:text-3xl', locked ? 'bg-wood text-white' : 'bg-white']}>{digits[i]}</div>
              {#if failed}<button class="btn btn-line w-14 px-0!" aria-label={t('{n}: one less', { n: t(place) })} onclick={() => turn(i, -1)}>−</button>{/if}
            </div>
          {/each}
        </div>
      </div>
    </div>
    <p class="sr-only" aria-live="assertive">{said}</p>
  </div>
</section>

<style>
  .bead { clip-path: polygon(0 50%, 38% 0, 62% 0, 100% 50%, 62% 100%, 38% 100%); }
</style>
