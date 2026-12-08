<script lang="ts">
  import { ArrowRight } from '@lucide/svelte';
  import cabinet from '$lib/assets/cabinet.webp';
</script>

<section class="about" id="cabinet" aria-labelledby="about-title" tabindex="-1">
      <div class="wrap about-grid">
        <img class="about-photo" src={cabinet} width="1200" height="896" alt="Accueil lumineux du cabinet Délice Diet avec une conseillère souriante et un présentoir de fruits frais." loading="lazy" decoding="async">
        <div class="about-copy">
          <p class="eyebrow">Le cabinet Délice Diet</p>
          <h2 id="about-title">CABINET NUTRITIONNEL ET DIÉTÉTIQUE DELICE DIET HEALTH</h2>
          <p>Le cabinet s'allie à vos côtés pour une approche globale de votre santé en intégrant les dimensions physiologiques, comportementales et sensorielles de l'acte alimentaire.</p>
          <a class="text-link" href="#contact">
            Contacter le cabinet
            <ArrowRight class="icon" aria-hidden="true" />
          </a>
        </div>
      </div>
    </section>
