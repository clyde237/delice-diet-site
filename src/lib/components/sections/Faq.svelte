<script lang="ts">
  import { ChevronDown } from '@lucide/svelte';

  const faqs = [
    {
      question: 'Comment se déroule la première consultation ?',
      answer:
        'Un échange convivial et approfondi pour faire le point sur vos habitudes alimentaires, votre rythme de vie, vos antécédents et vos objectifs. À l’issue du bilan, nous posons ensemble des repères concrets et adaptés à votre quotidien.'
    },
    {
      question: 'Dois-je suivre un régime strict ou supprimer mes plats habituels ?',
      answer:
        'Non. L’accompagnement part de vos repas, de vos préférences et des aliments locaux et de saison disponibles près de chez vous. L’objectif est un rééquilibrage durable, sans frustration, intégrant les dimensions physiologiques, comportementales et sensorielles de l’alimentation.'
    },
    {
      question: 'Faut-il apporter un bilan médical ou des analyses récentes ?',
      answer:
        'Si vous disposez d’un bilan sanguin récent, d’une ordonnance ou d’un suivi médical (diabète, hypertension, goutte, grossesse, etc.), apportez-les lors du premier rendez-vous afin d’adapter encore plus finement la prise en charge nutritionnelle.'
    },
    {
      question: 'Combien de séances de suivi faut-il prévoir ?',
      answer:
        'Le rythme dépend de vos objectifs et de votre situation : un suivi régulier permet d’ancrer les nouvelles habitudes, de lever les blocages et d’ajuster les conseils au fil des semaines. Nous définissons la fréquence ensemble dès le bilan initial.'
    },
    {
      question: 'Les consultations sont-elles possibles à distance ?',
      answer:
        'Oui. Vous pouvez consulter au cabinet ou à distance en visioconférence, avec le même niveau d’écoute et de suivi personnalisé, où que vous soyez au Cameroun ou à l’étranger.'
    }
  ];
</script>

<section class="faq" id="faq" aria-labelledby="faq-title" tabindex="-1">
  <div class="wrap faq-wrap">
    <div class="section-heading">
      <p class="eyebrow">Questions fréquentes</p>
      <h2 id="faq-title">Vos questions avant le premier rendez-vous</h2>
    </div>
    <div class="faq-list">
      {#each faqs as item (item.question)}
        <details class="faq-item">
          <summary class="faq-question">
            <span>{item.question}</span>
            <ChevronDown class="icon faq-chevron" aria-hidden="true" />
          </summary>
          <p class="faq-answer">{item.answer}</p>
        </details>
      {/each}
    </div>
  </div>
</section>
