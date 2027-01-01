<script>
  import Logo from '../lib/Logo.svelte';
  import { canEnquire } from '../lib/site.js';
  import { swap, t, ui } from '../lib/lang.svelte.js';
  const links = [['#story', 'Our story'], ['#benefits', 'Benefits'], ['#programme', 'Programme'], ['#classes', 'Classes'], ['#play', 'Game'], ['#film', 'Film'], ['#questions', 'Questions']];
  let open = $state(false), dark = $state(false), over = $state(true);

  // The bar takes the colour of whatever is behind it.
  function look() {
    const at = [...document.querySelectorAll('[data-tone]')].findLast((s) => s.getBoundingClientRect().top <= 36);
    dark = at?.dataset.tone === 'dark';
    over = at?.id === 'top' || !at;
  }
  $effect(() => { look(); const t = setInterval(look, 400); return () => clearInterval(t); });
</script>

<svelte:window onscroll={look} onresize={look} onkeydown={(e) => { if (e.key === 'Escape') open = false; }} />

<header class={['fixed inset-x-0 top-0 z-50 transition-colors duration-300', dark ? 'dark text-white' : 'text-ink', (!over || open) && (dark ? 'bg-deep' : 'bg-paper')]}>
  <nav class="wrap flex h-18 items-center gap-8 max-sm:gap-4 xl:gap-8 lg:max-xl:gap-5" aria-label={t('Main')}>
    <a href="#top" class="mr-auto rounded-lg" aria-label={t('GenHance Abacus Academy, back to the top')}><Logo /></a>
    <div class="links hidden gap-5 text-[0.95rem] font-medium lg:flex xl:gap-7">
      {#each links as [href, name]}
        <a {href} class="bg-[linear-gradient(currentColor,currentColor)] bg-[length:0_1.5px] bg-[0_85%] bg-no-repeat py-2 transition-[background-size] duration-300 hover:bg-[length:100%_1.5px]">{t(name)}</a>
      {/each}
    </div>
    <button class="btn btn-line min-h-11! shrink-0 px-4! text-[0.95rem]" lang={ui.lang === 'ta' ? 'en' : 'ta'} aria-label={ui.lang === 'ta' ? 'Read in English' : 'தமிழில் படிக்க'} onclick={swap}>{ui.lang === 'ta' ? 'English' : 'தமிழ்'}</button>
    <a href={canEnquire ? '#enquire' : '#play'} class={['btn min-h-11! px-5! text-[0.95rem] max-sm:hidden!', dark ? 'btn-paper' : 'btn-ink']}>{canEnquire ? t('Enquire') : t('Play')}</a>
    <button class="-mr-2 grid size-11 place-items-center lg:hidden burger" aria-expanded={open} aria-controls="menu" aria-label={t('Menu')} onclick={() => (open = !open)}>
      <svg viewBox="0 0 24 24" class="size-7" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" aria-hidden="true">
        <path d={open ? 'M6 6L18 18M18 6L6 18' : 'M4 8.5H20M4 15.5H20'} />
      </svg>
    </button>
  </nav>
  {#if open}
    <div id="menu" class="wrap grid max-h-[calc(100svh-4.5rem)] overflow-y-auto pb-6 short:grid-flow-col short:grid-rows-4 short:gap-x-10 text-[1.7rem] font-medium tracking-[-0.03em] lg:hidden">
      {#each links as [href, name]}<a {href} class="border-t border-current/15 py-3" onclick={() => (open = false)}>{t(name)}</a>{/each}
      <a href="#enquire" class="border-t border-current/15 py-3 sm:hidden" onclick={() => (open = false)}>{t('Enquire')}</a>
    </div>
  {/if}
</header>
