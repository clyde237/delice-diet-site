<script lang="ts">
  import { ArrowRight, CalendarCheck, MapPin } from '@lucide/svelte';
  import nutritionPhoto from '$lib/assets/nutrition-hero.webp';
</script>

<section class="hero" aria-labelledby="hero-title">
  <img
    class="hero-background"
    src={nutritionPhoto}
    width="611"
    height="461"
    alt=""
    fetchpriority="high"
  />

  <div class="wrap hero-content">
    <p class="eyebrow">Cabinet de nutrition et de diététique</p>
    <h1 id="hero-title">S'alimenter sainement, c'est préserver sa santé</h1>
    <p class="hero-lead">
      Un suivi nutritionnel personnalisé et adapté à vos besoins physiologiques à base des produits locaux et de saison.
    </p>
    <div class="hero-actions">
      <a class="button button-orange" data-appointment href="#contact">
        Prendre rendez-vous
        <ArrowRight class="icon" aria-hidden="true" />
      </a>
      <a class="button hero-secondary" href="#prestations">Découvrir les prestations</a>
    </div>
  </div>

  <div class="wrap visit-bar">
    <div class="visit-item">
      <CalendarCheck class="icon icon-large" aria-hidden="true" />
      <div>
        <strong>Consultations sur rendez-vous</strong>
        <p>Le cabinet confirme votre créneau</p>
      </div>
    </div>
    <div class="visit-item">
      <MapPin class="icon icon-large" aria-hidden="true" />
      <strong>Cameroun</strong>
    </div>
    <a class="text-link" href="#contact">
      Informations pratiques
      <ArrowRight class="icon" aria-hidden="true" />
    </a>
  </div>
</section>

<style>
  .hero {
    position: relative;
    isolation: isolate;
    background-color: var(--deep-green);
  }

  .hero-background,
  .hero::before {
    position: absolute;
    inset: 0;
  }

  .hero-background {
    z-index: -2;
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center 41%;
  }

  .hero::before {
    z-index: -1;
    content: '';
    background: linear-gradient(90deg, rgb(11 34 21 / 78%), rgb(13 39 24 / 62%) 51%, rgb(13 39 24 / 15%) 100%);
  }

  .hero-content {
    padding-block: clamp(4.5rem, 8vw, 8rem) clamp(2.5rem, 4vw, 4rem);
    color: var(--paper);
  }

  .eyebrow {
    color: var(--on-dark);
  }

  h1 {
    max-width: 18ch;
    font-size: clamp(3.45rem, 5.45vw, 5rem);
    line-height: 1.03;
    letter-spacing: -.058em;
  }

  .hero-lead {
    max-width: 29rem;
    margin-top: 1.25rem;
    color: var(--on-dark);
    font-size: clamp(1rem, 1.25vw, 1.2rem);
    line-height: 1.62;
  }

  .hero-actions {
    display: flex;
    flex-wrap: wrap;
    gap: .7rem;
    margin-top: 1.75rem;
  }

  .hero-actions a:focus-visible {
    outline-color: var(--paper);
  }

  .hero-secondary {
    border-color: var(--on-dark);
    color: var(--paper);
  }

  .hero-secondary:hover {
    background: var(--paper);
    color: var(--deep-green);
  }

  @media (max-width: 56rem) {
    .hero-background {
      object-position: 57% center;
    }

    .hero::before {
      background: linear-gradient(180deg, rgb(11 34 21 / 58%), rgb(11 34 21 / 76%));
    }

    h1 {
      font-size: clamp(2.15rem, 7.6vw, 4.2rem);
    }
  }

  @media (max-width: 34rem) {
    .hero-content {
      padding-block: 2.75rem 1.25rem;
    }

    .hero-lead {
      margin-top: 1rem;
    }

    .hero-actions {
      display: grid;
    }

    .hero-actions .button {
      width: 100%;
    }
  }
</style>
