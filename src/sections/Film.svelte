<script>
  import { tick } from 'svelte';
  import { t } from '../lib/lang.svelte.js';
  import { rise } from '../lib/motion.js';
  let lang = $state('en'), playing = $state(false), video = $state();
  async function play(l) {
    lang = l;
    playing = true;
    await tick();
    video?.focus({ preventScroll: true });
    video?.play().catch(() => {});
  }
</script>

<section id="film" data-tone="dark" class="dark bg-deep pt-28 short:pt-20! text-white">
  <div class="wrap flex flex-wrap items-end justify-between gap-x-16 gap-y-6 pb-10 short:pb-4!" {@attach rise()}>
    <h2 class="title">{t('From “I can’t”')}<br />{t('to “I can”.')}</h2>
    <p class="lead max-w-[26rem] text-mist">{t('Our one-minute film, in English or Tamil.')}</p>
  </div>
  <div class="relative mx-auto aspect-video max-h-[calc(100svh-4.5rem)] lg:max-h-[calc(100svh-20.5rem)] w-full overflow-hidden bg-black">
    {#if playing}
      {#key lang}
        <!-- svelte-ignore a11y_media_has_caption (captions are in the track below) -->
        <video bind:this={video} class="size-full" src="./media/film-{lang}.mp4" poster="./media/film.webp" controls playsinline>
          <track kind="captions" src="./media/film-{lang}.vtt" srclang="en" label="English" />
        </video>
      {/key}
    {:else}
      <img src="./media/film.webp" alt={t('Wooden beads of an abacus, close up')} width="1280" height="720" loading="lazy" class="size-full object-cover" />
      <div class="absolute inset-0 grid place-items-center bg-deep/25">
        <div class="flex flex-wrap justify-center gap-3">
          {#each [['en', 'Play in English'], ['ta', 'தமிழில் பார்க்க']] as [l, name], i}
            <button class={['btn', i ? 'bg-ink text-white hover:bg-wood' : 'btn-paper']} lang={l} onclick={() => play(l)}>
              <svg viewBox="0 0 12 14" class="h-3.5 w-3" fill="currentColor" aria-hidden="true"><path d="M0 0L12 7L0 14Z" /></svg>{name}
            </button>
          {/each}
        </div>
      </div>
    {/if}
  </div>
</section>
