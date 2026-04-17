<script>
  import { onMount } from 'svelte';
  import gsap from 'gsap';

  let isOpen = $state(false);
  let navEl;
  let scrolled = $state(false);
  let visible = $state(false);

  const links = [
    { label: 'About', href: '#about', num: 'I' },
    { label: 'Work', href: '#projects', num: 'II' },
    { label: 'Skills', href: '#skills', num: 'III' },
    { label: 'Contact', href: '#contact', num: 'IV' },
    { label: 'Blog', href: '/blog', num: 'V' },
  ];

  function toggleMenu() {
    isOpen = !isOpen;
    if (isOpen) {
      gsap.fromTo('.menu-link',
        { y: 40, opacity: 0 },
        { y: 0, opacity: 1, stagger: 0.06, duration: 0.5, ease: 'power3.out', delay: 0.15 }
      );
    }
  }

  function handleClick(href) {
    isOpen = false;
    if (href.startsWith('#')) {
      const el = document.querySelector(href);
      if (el) el.scrollIntoView({ behavior: 'smooth' });
    }
  }

  onMount(() => {
    setTimeout(() => { visible = true; }, 1800);

    const onScroll = () => { scrolled = window.scrollY > 50; };
    window.addEventListener('scroll', onScroll);
    return () => window.removeEventListener('scroll', onScroll);
  });
</script>

<nav
  bind:this={navEl}
  class="fixed top-0 left-0 w-full z-[1000] px-6 md:px-12 py-4 flex justify-between items-center transition-all duration-500"
  style="background: {scrolled ? 'rgba(245, 240, 232, 0.95)' : 'transparent'}; backdrop-filter: {scrolled ? 'blur(8px)' : 'none'}; opacity: {visible ? 1 : 0}; transform: translateY({visible ? '0' : '-20px'});"
>
  <a href="/" class="font-serif text-2xl font-bold tracking-tight text-ink">
    RC<span class="text-red">.</span>
  </a>

  <!-- Desktop links -->
  <div class="hidden md:flex items-center gap-8">
    {#each links as link}
      {#if link.href.startsWith('#')}
        <button
          onclick={() => handleClick(link.href)}
          class="text-sm text-muted hover:text-ink transition-colors font-sans tracking-wide"
        >
          {link.label}
        </button>
      {:else}
        <a href={link.href} class="text-sm text-muted hover:text-ink transition-colors font-sans tracking-wide">
          {link.label}
        </a>
      {/if}
    {/each}
  </div>

  <!-- Mobile hamburger -->
  <button
    onclick={toggleMenu}
    class="md:hidden relative z-[1001] p-2"
    aria-label="Menu"
  >
    <span class="block w-6 h-px bg-ink transition-all duration-300 {isOpen ? 'rotate-45 translate-y-[3px]' : ''}"></span>
    <span class="block w-6 h-px bg-ink mt-1.5 transition-all duration-300 {isOpen ? '-rotate-45 -translate-y-[3px]' : ''}"></span>
  </button>
</nav>

<!-- Mobile menu -->
{#if isOpen}
  <div class="fixed inset-0 z-[999] bg-cream flex items-center justify-center md:hidden">
    <nav class="text-center">
      {#each links as link, i}
        <div class="menu-link opacity-0 mb-4">
          <span class="block text-xs font-mono text-muted mb-1">{link.num}</span>
          <button
            onclick={() => handleClick(link.href)}
            class="text-4xl font-serif font-bold text-ink hover:text-red transition-colors"
          >
            {link.label}
          </button>
        </div>
      {/each}
    </nav>
  </div>
{/if}
