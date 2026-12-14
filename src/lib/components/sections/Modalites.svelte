<script lang="ts">
  import { ArrowRight } from '@lucide/svelte';
  import consultationPhoto from '$lib/assets/consultation.webp';
  import visioPhoto from '$lib/assets/visio-consultation.webp';
  import alimentationPhoto from '$lib/assets/alimentation.webp';

  const modalities = [
    {
      title: 'Consultation au cabinet',
      image: consultationPhoto,
      width: 1280,
      height: 960,
      alt: 'Échange bienveillant lors d’une consultation diététique au cabinet.',
      description:
        'Un accueil chaleureux et un espace dédié pour prendre le temps de vous écouter, évaluer vos besoins physiologiques et élaborer votre programme alimentaire sur mesure.',
      cta: 'Prendre rendez-vous'
    },
    {
      title: 'Consultation à distance',
      image: visioPhoto,
      width: 1024,
      height: 768,
      alt: 'Médecin souriant devant son ordinateur portable lors d’une consultation à distance.',
      description:
        'Où que vous soyez au Cameroun ou à l’étranger, bénéficiez d’un accompagnement complet en visioconférence avec la même qualité d’écoute et de suivi.',
      cta: 'Réserver une séance'
    },
    {
      title: 'Suivi au quotidien',
      image: alimentationPhoto,
      width: 404,
      height: 336,
      alt: 'Assiette équilibrée composée de riz, courgettes sautées et morceaux de viande en sauce.',
      description:
        'Un accompagnement souple entre vos rendez-vous pour adapter vos repas aux produits locaux et de saison, poser vos questions et garder le cap.',
      cta: 'Contacter le cabinet'
    }
  ];
</script>

<section class="modalities" id="modalites" aria-labelledby="modalities-title" tabindex="-1">
  <div class="wrap">
    <div class="section-heading">
      <h2 id="modalities-title">Un accompagnement adapté à votre quotidien</h2>
    </div>
    <div class="modalities-grid">
      {#each modalities as item (item.title)}
        <article class="modality-card">
          <img
            class="modality-photo"
            src={item.image}
            width={item.width}
            height={item.height}
            alt={item.alt}
            loading="lazy"
            decoding="async"
          />
          <h3>{item.title}</h3>
          <p>{item.description}</p>
          <a class="button button-secondary modality-cta" href="#contact">
            {item.cta}
            <ArrowRight class="icon" aria-hidden="true" />
          </a>
        </article>
      {/each}
    </div>
  </div>
</section>
