<script>
  import { story } from '../lib/site.js';
  import { t } from '../lib/lang.svelte.js';
  import { rise } from '../lib/motion.js';
</script>

<section id="story" data-tone="dark" class="dark bg-deep pt-24 pb-10 short:pt-19! short:pb-4! text-white">
  <div class="wrap">
    <p class="lead text-mist">{t('Our story')}</p>
    <h2 class="huge mt-4 short:mt-1! short:text-[11svh]! side:text-[min(8.6vw,15svh)]!" aria-label={t('Generation and enhance: GenHance')}>
      <span aria-hidden="true">Gen<span class="text-white/28">eration</span><br /><span class="text-white/28">en</span><span class="text-glow">Hance</span></span>
    </h2>
    <ol class="mt-14 short:mt-5! short:gap-8! side:mt-[min(8vw,9svh)] grid gap-10 side:grid-cols-3 side:gap-14" {@attach rise()}>
      {#each story as { name, text }}
        <li class="border-t border-white/25 pt-6 short:pt-3!">
          <h3 class="name">{t(name)}</h3>
          <p class="mt-4 short:mt-1.5! short:text-base! max-w-[26rem] text-lg leading-relaxed text-mist">{t(text)}</p>
        </li>
      {/each}
    </ol>
  </div>
</section>
