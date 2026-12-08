<script lang="ts">
  import { ClipboardList, HeartPulse, Sprout, UsersRound } from '@lucide/svelte';

  const services = [
    {
      title: 'Consultation initiale',
      icon: ClipboardList,
      warm: false,
      description: "Un temps d’échange amical, convivial et approfondi pour faire le point sur vos habitudes alimentaires, votre hygiène de vie, votre rythme de vie et vos objectifs de santé."
    },
    {
      title: 'Suivi et rééquilibrage alimentaire',
      icon: Sprout,
      warm: true,
      description: 'Des rendez-vous réguliers pour :',
      details: [
        'Ancrer vos nouvelles habitudes alimentaires et d’hygiène de vie.',
        'Lever les blocages et adapter les conseils à votre quotidien.',
        'Célébrer vos avancées.'
      ]
    },
    {
      title: 'Nutrition spécialisée',
      icon: HeartPulse,
      warm: false,
      description: 'Une prise en charge experte et adaptée aux pathologies ou aux périodes physiologiques qui nécessitent une attention nutritionnelle particulière.',
      details: [
        'Accompagnement nutritionnel en cas de maladies non transmissibles (diabète de type 2, obésité, hypertension artérielle, cancer, goutte…).',
        'Nutrition de la femme enceinte et allaitante.',
        'Nutrition infantile.',
        'Nutrition gériatrique.',
        'Dénutrition.'
      ]
    },
    {
      title: 'Atelier et entreprise',
      icon: UsersRound,
      warm: true,
      description: 'Sensibilisez vos équipes ou vos proches à une alimentation saine et équilibrée à travers des formats interactifs, ludiques et conviviaux.',
      details: [
        'Conférences sur le bien-être et la nutrition au travail.',
        'Ateliers de cuisine autour de pratiques culinaires favorables à la santé.'
      ]
    }
  ];
</script>

<section class="services" id="prestations" aria-labelledby="services-title" tabindex="-1">
  <div class="wrap">
    <div class="section-heading">
      <h2 id="services-title">Nos prestations et services</h2>
    </div>
    <div class="services-grid">
      {#each services as service (service.title)}
        <article class="service-card">
          <div class="service-heading">
            <div class="service-icon" class:service-icon-warm={service.warm}>
              <service.icon class="icon icon-large" aria-hidden="true" />
            </div>
            <h3>{service.title}</h3>
          </div>
          <p>{service.description}</p>
          {#if service.details}
            <ul>
              {#each service.details as detail (detail)}
                <li>{detail}</li>
              {/each}
            </ul>
          {/if}
        </article>
      {/each}
    </div>
  </div>
</section>
