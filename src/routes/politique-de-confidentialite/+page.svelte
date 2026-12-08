<script lang="ts">
  import { ArrowLeft } from '@lucide/svelte';
  import Header from '$lib/components/sections/Header.svelte';
  import Footer from '$lib/components/sections/Footer.svelte';
</script>

<svelte:head>
  <title>Politique de confidentialité | Délice Diet</title>
  <meta
    name="description"
    content="Politique de confidentialité et gestion des données personnelles du cabinet Délice Diet à Bafoussam."
  />
</svelte:head>

<a class="skip-link" href="#contenu-confidentialite">Aller au contenu</a>
<Header />

<main id="contenu-confidentialite" class="legal-page" tabindex="-1">
  <div class="wrap legal-wrap">
    <a class="text-link legal-back" href="/">
      <ArrowLeft class="icon" aria-hidden="true" />
      Retour à l’accueil
    </a>

    <header class="legal-header">
      <p class="eyebrow">Protection des données</p>
      <h1>Politique de confidentialité</h1>
    </header>

    <div class="legal-content">
      <section class="legal-section">
        <h2>1. Responsable du traitement</h2>
        <p>
          Le cabinet <strong>Délice Diet</strong>, situé à Bafoussam (Cameroun), veille à la confidentialité et à la
          protection des informations que vous partagez lors de votre prise de rendez-vous ou de votre suivi.
        </p>
      </section>

      <section class="legal-section">
        <h2>2. Données collectées</h2>
        <p>
          Lorsque vous utilisez le formulaire de prise de rendez-vous, les informations suivantes sont préparées à votre
          initiative :
        </p>
        <ul>
          <li>Votre nom complet ;</li>
          <li>Votre numéro de téléphone ou WhatsApp ;</li>
          <li>Le type d’accompagnement souhaité ;</li>
          <li>Les précisions ou disponibilités que vous choisissez d’indiquer.</li>
        </ul>
      </section>

      <section class="legal-section">
        <h2>3. Fonctionnement technique et stockage</h2>
        <p>
          Ce site est un site vitrine statique : aucune donnée saisie dans le formulaire n’est enregistrée dans une base
          de données sur le serveur du site. L’envoi s’effectue directement via votre application
          <strong>WhatsApp</strong> ou votre logiciel de <strong>messagerie électronique</strong> vers les coordonnées
          officielles du cabinet.
        </p>
      </section>

      <section class="legal-section">
        <h2>4. Finalité et confidentialité des échanges</h2>
        <p>
          Les informations transmises sont utilisées uniquement pour répondre à votre demande, planifier votre
          consultation et assurer votre accompagnement diététique. Elles ne sont jamais vendues, louées ou cédées à des
          tiers.
        </p>
      </section>

      <section class="legal-section">
        <h2>5. Cookies</h2>
        <p>
          Ce site n’utilise aucun cookie publicitaire ni traceur d’analyse comportementale.
        </p>
      </section>

      <section class="legal-section">
        <h2>6. Vos droits</h2>
        <p>
          Vous pouvez à tout moment demander l’accès, la rectification ou la suppression des informations échangées avec
          le cabinet en écrivant à <a href="mailto:mboumemilien@gmail.com">mboumemilien@gmail.com</a> ou par WhatsApp au
          <a href="https://wa.me/237675409189" target="_blank" rel="noopener noreferrer">675 40 91 89</a>.
        </p>
      </section>
    </div>
  </div>
</main>

<Footer />
