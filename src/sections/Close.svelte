<script>
  import Logo from '../lib/Logo.svelte';
  import { contact, showForm } from '../lib/site.js';
  import { mailLink, phoneOk, sendEnquiry } from '../lib/enquiry.js';
  import { t } from '../lib/lang.svelte.js';
  import { rise } from '../lib/motion.js';

  let name = $state(''), phone = $state(''), age = $state(''), note = $state(''), trap = $state(''), step = $state(''); // step: '', 'number', 'sending', 'sent' or 'failed'
  const calls = [contact.phone && [`tel:${contact.phone.replace(/[^+\d]/g, '')}`, 'Call {n}', contact.phone], contact.email && [`mailto:${contact.email}`, '{n}', contact.email]].filter(Boolean);

  async function send(e) {
    e.preventDefault();
    if (step === 'sending') return;
    if (!phoneOk(phone)) { step = 'number'; return; }
    step = 'sending';
    step = (await sendEnquiry({ name, phone, age, note }, trap)) ? 'sent' : 'failed';
    if (step === 'sent') name = phone = age = note = '';
  }
  const field = 'mt-2 block w-full rounded-xl border border-soft bg-white px-4 py-3 text-lg font-medium text-ink';
</script>

<footer data-tone="dark" class="dark bg-deep text-white">
  <div class="wrap pt-[clamp(6rem,10vw,9rem)] short:pt-20! pb-10 short:pb-5!">
    <div id="enquire" class={['grid gap-12', showForm && 'lg:grid-cols-[1.1fr_1fr] lg:gap-20']}>
      <div {@attach rise()}>
        <h2 class="huge max-w-[11ch] short:text-[2.9rem]!">{t('Give your child a head start.')}</h2>
        {#if showForm}<p class="lead mt-6 max-w-[30rem] text-mist">{t('Tell us a little about your child. We will suggest where to begin and share class timings and fees.')}</p>{/if}
        {#if contact.address || contact.hours}<p class="lead mt-6 max-w-[30rem]">{contact.address}{#if contact.address && contact.hours}<br />{/if}{contact.hours}</p>{/if}
        <div class="mt-9 short:mt-4! flex flex-wrap gap-3">
          {#each calls as [href, text, n]}<a {href} class="btn btn-line">{t(text, { n })}</a>{/each}
          <a href="#play" class={['btn', showForm || calls.length ? 'btn-line' : 'btn-paper']}>{t('Play Bead Rush')}</a>
        </div>
      </div>

      {#if showForm}
        <form class="relative overflow-hidden rounded-[1.25rem] bg-white p-[clamp(1.5rem,3vw,2.5rem)] text-ink" onsubmit={send}>
          <div class="grid gap-5 sm:grid-cols-[1fr_11rem]">
            <label class="font-semibold">{t('Your name')}<input class={field} name="name" autocomplete="name" required bind:value={name} /></label>
            <label class="font-semibold">{t('Child’s age')}<input class={field} name="age" type="number" inputmode="numeric" min="2" max="99" required bind:value={age} /></label>
          </div>
          <label class="mt-5 block font-semibold">{t('Your phone number')}<input class={field} name="phone" type="tel" autocomplete="tel" required bind:value={phone} /></label>
          <label class="mt-5 block font-semibold">{t('Your question')} <span class="font-medium text-soft">{t('(optional)')}</span><textarea class={field} name="note" rows="3" maxlength="1000" bind:value={note}></textarea></label>
          <input class="absolute -left-[999rem]" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" bind:value={trap} />
          <button class="btn btn-ink mt-6 w-full text-lg" disabled={step === 'sending'}>{step === 'sending' ? t('Sending…') : t('Send')}</button>
          <p class="mt-3 min-h-6 font-semibold text-wood" role="status">{#if step === 'number'}{t('Please write a phone number with at least 10 digits.')}{:else if step === 'sent'}{t('Thank you! Your message has reached us. We will call you soon.')}{:else if step === 'failed'}{t('Sorry, the message was not sent. Please call us, or')} <a class="underline underline-offset-2" href={mailLink({ name, phone, age, note })}>{t('send it from your own email')}</a>.{/if}</p>
          <p class="mt-2 text-sm leading-snug text-soft">{t('We use your details only to answer you. The form is delivered to our email by FormSubmit.')}</p>
        </form>
      {/if}
    </div>

    <div class="mt-24 max-sm:mt-16 short:mt-7! flex flex-wrap items-end justify-between gap-8">
      <Logo />
      <p class="max-w-[38rem] text-sm leading-relaxed text-mist">
        Tamil film voice: <a class="underline underline-offset-2 hover:text-white" href="https://huggingface.co/tinisoft/piper-ta_IN-rasa_male-medium">Piper ta_IN “Rasa Male” by tinisoft</a> (pitch changed), trained on the AI4Bharat Rasa dataset, CC BY 4.0. Film footage and music: Mixkit.
      </p>
    </div>
  </div>
</footer>
