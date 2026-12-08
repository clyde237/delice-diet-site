<script lang="ts">
  import { ArrowLeft } from '@lucide/svelte';
  import Header from '$lib/components/sections/Header.svelte';
  import Footer from '$lib/components/sections/Footer.svelte';
</script>

<svelte:head>
  <title>Mentions légales | Délice Diet</title>
  <meta
    name="description"
    content="Mentions légales du cabinet nutritionnel et diététique Délice Diet à Bafoussam, Cameroun."
  />
</svelte:head>

<a class="skip-link" href="#contenu-legal">Aller au contenu</a>
<Header />

<main id="contenu-legal" class="legal-page" tabindex="-1">
  <div class="wrap legal-wrap">
    <a class="text-link legal-back" href="/">
      <ArrowLeft class="icon" aria-hidden="true" />
      Retour à l’accueil
    </a>

    <header class="legal-header">
      <p class="eyebrow">Informations réglementaires</p>
      <h1>Mentions légales</h1>
    </header>

    <div class="legal-content">
      <section class="legal-section">
        <h2>1. Éditeur du site</h2>
        <p>
          Le présent site est édité par le cabinet nutritionnel et diététique <strong>Délice Diet</strong>
          (Délice Diet Health).
        </p>
        <ul>
          <li><strong>Localisation :</strong> Bafoussam, Cameroun</li>
          <li><strong>WhatsApp :</strong> <a href="https://wa.me/237675409189" target="_blank" rel="noopener noreferrer">+237 675 40 91 89</a></li>
          <li><strong>Téléphone :</strong> <a href="tel:+237622059375">+237 622 05 93 75</a></li>
          <li><strong>E-mail :</strong> <a href="mailto:mboumemilien@gmail.com">mboumemilien@gmail.com</a></li>
        </ul>
      </section>

      <section class="legal-section">
        <h2>2. Hébergement</h2>
        <p>
          Le site est hébergé par <strong>Vercel Inc.</strong>, 440 N Barranca Ave #4133, Covina, CA 91723, États-Unis.
        </p>
      </section>

      <section class="legal-section">
        <h2>3. Nature des informations</h2>
        <p>
          Les contenus publiés sur ce site présentent les prestations d’accompagnement nutritionnel et diététique du
          cabinet Délice Diet à titre purement informatif. Ils ne remplacent en aucun cas une consultation médicale ni
          un avis médical d’urgence.
        </p>
      </section>

      <section class="legal-section">
        <h2>4. Propriété intellectuelle</h2>
        <p>
          L’ensemble des éléments présents sur ce site (textes, structure, identité visuelle, logo et visuels) est la
          propriété exclusive de Délice Diet ou fait l’objet d’une autorisation d’utilisation. Toute reproduction ou
          diffusion sans autorisation préalable est interdite.
        </p>
      </section>

      <section class="legal-section">
        <h2>5. Contact</h2>
        <p>
          Pour toute question relative au site ou aux services du cabinet, vous pouvez écrire à
          <a href="mailto:mboumemilien@gmail.com">mboumemilien@gmail.com</a>.
        </p>
      </section>
    </div>
  </div>
</main>

<Footer />
