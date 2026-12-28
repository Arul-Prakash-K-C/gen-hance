<script>
  import Logo from '../lib/Logo.svelte';
  import { canWrite, contact, showForm } from '../lib/site.js';
  import { rise } from '../lib/motion.js';

  let parent = $state(''), age = $state(''), note = $state(''), said = $state('');
  const calls = [
    contact.phone && [`tel:${contact.phone.replace(/[^+\d]/g, '')}`, `Call ${contact.phone}`],
    contact.whatsapp && contact.email && [`mailto:${contact.email}`, 'Email us']
  ].filter(Boolean);

  // Nothing is stored: the form writes the message, and the parent sends it from their own WhatsApp or email.
  function send(e) {
    e.preventDefault();
    if (!canWrite) { said = 'Not connected yet. Add your WhatsApp number or email in src/lib/site.js.'; return; }
    const text = [`Hello GenHance Abacus Academy, I am ${parent.trim()}.`, `My child is ${age} years old and I would like to know about classes.`, note.trim()].filter(Boolean).join('\n');
    if (contact.whatsapp) {
      window.open(`https://wa.me/${contact.whatsapp}?text=${encodeURIComponent(text)}`, '_blank', 'noopener');
      said = 'WhatsApp is opening with your message. Press send there.';
    } else {
      location.href = `mailto:${contact.email}?subject=${encodeURIComponent('Abacus classes')}&body=${encodeURIComponent(text)}`;
      said = 'Your email app is opening with the message. Press send there.';
    }
  }
  const field = 'mt-2 block w-full rounded-xl border border-soft bg-white px-4 py-3 text-lg font-medium text-ink';
</script>

<footer data-tone="dark" class="dark bg-deep text-white">
  <div class="wrap pt-[clamp(6rem,10vw,9rem)] short:pt-20! pb-10 short:pb-5!">
    <div id="enquire" class={['grid gap-12', showForm && 'lg:grid-cols-[1.1fr_1fr] lg:gap-20']}>
      <div {@attach rise()}>
        <h2 class="huge max-w-[11ch] short:text-[2.9rem]!">Give your child a head start.</h2>
        {#if showForm}<p class="lead mt-6 max-w-[30rem] text-mist">Tell us a little about your child. We will suggest where to begin and share class timings and fees.</p>{/if}
        {#if contact.address || contact.hours}<p class="lead mt-6 max-w-[30rem]">{contact.address}{#if contact.address && contact.hours}<br />{/if}{contact.hours}</p>{/if}
        <div class="mt-9 short:mt-4! flex flex-wrap gap-3">
          {#each calls as [href, name]}<a {href} class="btn btn-line">{name}</a>{/each}
          <a href="#play" class={['btn', showForm || calls.length ? 'btn-line' : 'btn-paper']}>Play Bead Rush</a>
        </div>
      </div>

      {#if showForm}
        <form class="rounded-[1.25rem] bg-white p-[clamp(1.5rem,3vw,2.5rem)] text-ink" onsubmit={send}>
          <div class="grid gap-5 sm:grid-cols-[1fr_8rem]">
            <label class="font-semibold">Your name<input class={field} name="name" autocomplete="name" required bind:value={parent} /></label>
            <label class="font-semibold">Child’s age<input class={field} name="age" type="number" inputmode="numeric" min="2" max="99" required bind:value={age} /></label>
          </div>
          <label class="mt-5 block font-semibold">Anything we should know? <span class="font-medium text-soft">(optional)</span><textarea class={field} name="note" rows="3" bind:value={note}></textarea></label>
          <button class="btn btn-ink mt-6 w-full text-lg">{contact.email && !contact.whatsapp ? 'Write the email' : 'Send on WhatsApp'}</button>
          <p class="mt-3 min-h-6 font-semibold text-wood" role="status">{said}</p>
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
