<script lang="ts">
  import { ArrowUp, Mail, MapPin, Phone } from '@lucide/svelte';
  import logo from '$lib/assets/logo.webp';

  const currentYear = new Date().getFullYear();
</script>

<footer class="site-footer">
  <div class="wrap">
    <div class="footer-grid">
      <div class="footer-col footer-brand">
        <a class="brand" href="/#accueil" aria-label="Délice Diet, accueil">
          <img src={logo} width="38" height="38" alt="" />
          <span class="brand-name">Délice <span>Diet</span></span>
        </a>
        <p>
          Cabinet nutritionnel et diététique à Bafoussam. Une approche globale intégrant les dimensions physiologiques,
          comportementales et sensorielles de l’acte alimentaire.
        </p>
      </div>

      <nav class="footer-col" aria-label="Navigation du pied de page">
        <h3>Navigation</h3>
        <ul class="footer-links">
          <li><a href="/#accueil">Accueil</a></li>
          <li><a href="/#prestations">Prestations</a></li>
          <li><a href="/#cabinet">Le cabinet</a></li>
          <li><a href="/#modalites">Modalités</a></li>
          <li><a href="/#faq">Questions fréquentes</a></li>
          <li><a href="/#contact">Prendre rendez-vous</a></li>
        </ul>
      </nav>

      <div class="footer-col">
        <h3>Contact &amp; localisation</h3>
        <ul class="footer-contact-list">
          <li>
            <MapPin class="icon" aria-hidden="true" />
            <span>Bafoussam, Cameroun</span>
          </li>
          <li>
            <Phone class="icon" aria-hidden="true" />
            <span>
              <a href="https://wa.me/237675409189" target="_blank" rel="noopener noreferrer">675 40 91 89 (WhatsApp)</a>
              ·
              <a href="tel:+237622059375">622 05 93 75</a>
            </span>
          </li>
          <li>
            <Mail class="icon" aria-hidden="true" />
            <a href="mailto:mboumemilien@gmail.com">mboumemilien@gmail.com</a>
          </li>
        </ul>
      </div>
    </div>

    <div class="footer-bottom">
      <p>© {currentYear} Délice Diet · Bafoussam, Cameroun</p>
      <div class="footer-legal">
        <a href="/mentions-legales">Mentions légales</a>
        <a href="/politique-de-confidentialite">Politique de confidentialité</a>
      </div>
    </div>
  </div>
</footer>

<a class="back-to-top" href="#top" aria-label="Retour en haut de page" title="Retour en haut de page">
  <ArrowUp class="icon" aria-hidden="true" />
</a>

<style>
  .back-to-top {
    position: fixed;
    right: max(1rem, env(safe-area-inset-right));
    bottom: max(1rem, env(safe-area-inset-bottom));
    z-index: 4;
    display: grid;
    width: 3rem;
    height: 3rem;
    place-items: center;
    border: 1px solid rgba(255, 255, 255, 0.4);
    border-radius: 50%;
    background: var(--forest);
    color: white;
    box-shadow: 0 0.4rem 1rem rgba(16, 51, 30, 0.2);
    transition: background-color 160ms ease;
  }

  .back-to-top:hover {
    background: var(--deep-green);
  }

  @media (max-width: 34rem) {
    .back-to-top {
      width: 2.65rem;
      height: 2.65rem;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .back-to-top {
      transition: none;
    }
  }
</style>
