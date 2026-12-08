<script lang="ts">
  import { Mail, MessageCircle } from '@lucide/svelte';

  const WHATSAPP_NUMBER = '237675409189';
  const CONTACT_EMAIL = 'mboumemilien@gmail.com';

  let fullName = $state('');
  let phone = $state('');
  let modality = $state('Consultation au cabinet (Bafoussam)');
  let message = $state('');
  let feedback = $state('');
  let whatsappLinkEl: HTMLAnchorElement | undefined = $state();

  let messageBody = $derived.by(() => {
    const lines = [
      'Bonjour Délice Diet,',
      'Je souhaite prendre rendez-vous.',
      `Nom : ${fullName.trim() || 'Non précisé'}`,
      `Téléphone : ${phone.trim() || 'Non précisé'}`,
      `Modalité : ${modality}`
    ];

    if (message.trim()) {
      lines.push(`Motif / précisions : ${message.trim()}`);
    }

    return lines.join('\n');
  });

  let whatsappHref = $derived(
    `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(messageBody)}`
  );

  let emailHref = $derived(
    `mailto:${CONTACT_EMAIL}?subject=${encodeURIComponent(
      `Demande de rendez-vous — ${fullName.trim() || 'Patient'}`
    )}&body=${encodeURIComponent(messageBody)}`
  );

  function validateFields(): boolean {
    if (!fullName.trim()) {
      feedback = 'Veuillez renseigner votre nom complet.';
      document.getElementById('contact-name')?.focus();
      return false;
    }
    if (!phone.trim()) {
      feedback = 'Veuillez renseigner votre numéro de téléphone ou WhatsApp.';
      document.getElementById('contact-tel')?.focus();
      return false;
    }
    feedback = '';
    return true;
  }

  function handleFormSubmit(event: SubmitEvent) {
    event.preventDefault();
    if (!validateFields()) return;
    whatsappLinkEl?.click();
  }

  function handleWhatsAppClick(event: MouseEvent) {
    if (!validateFields()) {
      event.preventDefault();
      return;
    }
    feedback = 'Ouverture de WhatsApp avec votre demande préremplie.';
  }

  function handleEmailClick(event: MouseEvent) {
    if (!validateFields()) {
      event.preventDefault();
      return;
    }
    feedback = 'Ouverture de votre messagerie avec votre demande préremplie.';
  }
</script>

<section class="contact" id="contact" aria-labelledby="contact-title" tabindex="-1">
  <div class="wrap contact-grid">
    <div class="contact-info">
      <h2 id="contact-title">Prendre rendez-vous</h2>
      <p class="contact-intro" id="contact-intro">
        Remplissez le formulaire pour demander un créneau au cabinet à Bafoussam ou à distance.
      </p>

      <div class="contact-card">
        <h3>Informations pratiques</h3>
        <dl>
          <dt>Localisation</dt>
          <dd id="contact-address">Bafoussam, Cameroun</dd>
          <dt>WhatsApp</dt>
          <dd>
            <a class="contact-link" href="https://wa.me/237675409189" target="_blank" rel="noopener noreferrer">
              675 40 91 89
            </a>
          </dd>
          <dt>Téléphone</dt>
          <dd id="contact-phone">
            <a class="contact-link" href="tel:+237622059375">622 05 93 75</a>
          </dd>
          <dt>E-mail</dt>
          <dd>
            <a class="contact-link" href="mailto:mboumemilien@gmail.com">mboumemilien@gmail.com</a>
          </dd>
        </dl>
      </div>
    </div>

    <form class="contact-form" onsubmit={handleFormSubmit} novalidate>
      <div class="form-row">
        <div class="form-field">
          <label for="contact-name">Nom complet</label>
          <input
            id="contact-name"
            name="fullName"
            type="text"
            autocomplete="name"
            placeholder="Ex. Marie Ndongo"
            bind:value={fullName}
            required
          />
        </div>
        <div class="form-field">
          <label for="contact-tel">Téléphone / WhatsApp</label>
          <input
            id="contact-tel"
            name="phone"
            type="tel"
            autocomplete="tel"
            placeholder="Ex. 675 00 00 00"
            bind:value={phone}
            required
          />
        </div>
      </div>

      <div class="form-field">
        <label for="contact-modality">Type d’accompagnement</label>
        <select id="contact-modality" name="modality" bind:value={modality}>
          <option value="Consultation au cabinet (Bafoussam)">Consultation au cabinet (Bafoussam)</option>
          <option value="Consultation à distance (Visio)">Consultation à distance (Visio)</option>
          <option value="Suivi au quotidien">Suivi au quotidien</option>
          <option value="Atelier / Intervention en entreprise">Atelier / Intervention en entreprise</option>
        </select>
      </div>

      <div class="form-field">
        <label for="contact-message">Motif ou disponibilités (optionnel)</label>
        <textarea
          id="contact-message"
          name="message"
          rows="3"
          placeholder="Précisez votre objectif, vos disponibilités ou toute question..."
          bind:value={message}
        ></textarea>
      </div>

      <div class="form-actions">
        <a
          bind:this={whatsappLinkEl}
          class="button button-orange"
          href={whatsappHref}
          target="_blank"
          rel="noopener noreferrer"
          onclick={handleWhatsAppClick}
        >
          <MessageCircle class="icon" aria-hidden="true" />
          Envoyer via WhatsApp
        </a>
        <a
          class="button contact-secondary-btn"
          href={emailHref}
          onclick={handleEmailClick}
        >
          <Mail class="icon" aria-hidden="true" />
          Envoyer par e-mail
        </a>
      </div>

      {#if feedback}
        <p class="form-feedback" role="status" aria-live="polite">{feedback}</p>
      {/if}
    </form>
  </div>
</section>
