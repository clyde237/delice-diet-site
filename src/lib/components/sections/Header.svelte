<script lang="ts">
  import { CalendarCheck, Menu, X } from '@lucide/svelte';
  import logo from '$lib/assets/logo.webp';

  let menuOpen = $state(false);

  function closeMenu() {
    menuOpen = false;
  }

  function handleKeydown(event: KeyboardEvent) {
    if (event.key === 'Escape' && menuOpen) {
      menuOpen = false;
    }
  }

  function handleResize() {
    if (menuOpen && window.matchMedia('(min-width: 56.0625rem)').matches) {
      menuOpen = false;
    }
  }

  $effect(() => {
    if (typeof document === 'undefined') return;
    document.body.style.overflow = menuOpen ? 'hidden' : '';
    return () => {
      document.body.style.overflow = '';
    };
  });
</script>

<svelte:window onkeydown={handleKeydown} onresize={handleResize} />

<header class="site-header" class:is-menu-open={menuOpen} id="top" data-menu-ready>
  <div class="wrap masthead">
    <a class="brand" href="/#accueil" aria-label="Délice Diet, accueil" onclick={closeMenu}>
      <img src={logo} width="42" height="42" alt="" />
      <span class="brand-name">Délice <span>Diet</span></span>
    </a>

    <button
      class="menu-toggle"
      type="button"
      aria-expanded={menuOpen}
      aria-controls="navigation"
      aria-label={menuOpen ? 'Fermer le menu' : 'Ouvrir le menu'}
      onclick={() => (menuOpen = !menuOpen)}
    >
      <Menu class="icon menu-icon-open" aria-hidden="true" />
      <X class="icon menu-icon-close" aria-hidden="true" />
      <span>{menuOpen ? 'Fermer' : 'Menu'}</span>
    </button>

    <nav class="navigation" class:is-open={menuOpen} id="navigation" aria-label="Navigation principale">
      <ul>
        <li><a href="/#accueil" onclick={closeMenu}>Accueil</a></li>
        <li><a href="/#prestations" onclick={closeMenu}>Prestations</a></li>
        <li><a href="/#cabinet" onclick={closeMenu}>Le cabinet</a></li>
        <li><a href="/#modalites" onclick={closeMenu}>Modalités</a></li>
        <li><a href="/#faq" onclick={closeMenu}>FAQ</a></li>
        <li><a href="/#contact" onclick={closeMenu}>Contact</a></li>
      </ul>
      <a class="button button-primary header-appointment" data-appointment href="/#contact" onclick={closeMenu}>
        <CalendarCheck class="icon" aria-hidden="true" />
        Prendre rendez-vous
      </a>
    </nav>
  </div>
</header>
