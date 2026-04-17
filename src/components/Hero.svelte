<script>
  import { onMount } from "svelte";
  import gsap from "gsap";

  let heroEl;

  onMount(() => {
    const tl = gsap.timeline({ delay: 0.2 });

    // Preloader — old newspaper printing press feel
    tl.to(".preloader-text", {
      opacity: 0,
      duration: 0.3,
    });

    tl.to(".preloader", {
      clipPath: "inset(0 0 100% 0)",
      duration: 0.7,
      ease: "power4.inOut",
    });

    // Masthead line
    tl.fromTo(
      ".hero-rule",
      {
        scaleX: 0,
      },
      {
        scaleX: 1,
        duration: 0.8,
        ease: "power4.inOut",
      },
      "-=0.2",
    );

    // Date line
    tl.fromTo(
      ".hero-dateline",
      {
        opacity: 0,
        y: 10,
      },
      {
        opacity: 1,
        y: 0,
        duration: 0.5,
      },
      "-=0.3",
    );

    // Headline
    tl.fromTo(
      "#hero h1",
      {
        y: 40,
        opacity: 0,
      },
      {
        y: 0,
        opacity: 1,
        duration: 0.8,
        ease: "power4.out",
      },
      "-=0.2",
    );

    // Subhead
    tl.fromTo(
      ".hero-subhead",
      {
        y: 20,
        opacity: 0,
      },
      {
        y: 0,
        opacity: 1,
        duration: 0.6,
        ease: "power3.out",
      },
      "-=0.3",
    );

    // Byline
    tl.fromTo(
      ".hero-byline",
      {
        opacity: 0,
      },
      {
        opacity: 1,
        duration: 0.5,
      },
      "-=0.2",
    );

    // Scroll prompt
    tl.fromTo(
      ".hero-scroll",
      {
        opacity: 0,
      },
      {
        opacity: 1,
        duration: 0.5,
      },
      "-=0.1",
    );
  });

  const today = new Date();
  const dateStr = today.toLocaleDateString("en-US", {
    weekday: "long",
    year: "numeric",
    month: "long",
    day: "numeric",
  });
</script>

<!-- Preloader -->
<div
  class="preloader fixed inset-0 z-[2000] bg-cream flex items-center justify-center"
  style="clip-path: inset(0 0 0 0);"
>
  <span class="preloader-text font-serif text-2xl text-ink italic"
    >setting type...</span
  >
</div>

<section
  bind:this={heroEl}
  id="hero"
  class="min-h-screen flex flex-col justify-center px-6 md:px-12 lg:px-24 pt-20"
>
  <div class="max-w-5xl">
    <!-- Masthead rule -->
    <div
      class="hero-rule h-0.75 bg-ink mb-4 origin-left"
      style="transform: scaleX(0);"
    ></div>
    <div
      class="hero-rule h-px bg-ink mb-6 origin-left"
      style="transform: scaleX(0);"
    ></div>

    <!-- Dateline -->
    <div
      class="hero-dateline flex justify-between items-baseline mb-8 text-muted opacity-0"
    >
      <span class="font-mono text-xs tracking-wider uppercase">{dateStr}</span>
      <span class="font-mono text-xs tracking-wider">Hyderabad, IN</span>
    </div>

    <!-- Headline -->
    <h1
      class="font-serif text-[clamp(2.5rem,7vw,6.5rem)] font-bold leading-[1.15] tracking-tight mb-6"
    >
      Rohith Cheryala<span class="text-red">.</span><br />
      <span class="text-ink-light">Backend engineer.</span>
    </h1>

    <!-- Subhead -->
    <p
      class="hero-subhead text-lg md:text-xl text-ink-light leading-relaxed max-w-2xl mb-8 opacity-0"
    >
      I build privacy-first tools and developer utilities — mostly with Svelte,
      Node, and a lot of WebAssembly.
    </p>

    <!-- Byline / links -->
    <div
      class="hero-byline flex flex-wrap items-center gap-6 text-sm opacity-0"
    >
      <a
        href="https://github.com/rohithcheryala"
        target="_blank"
        class="editorial text-muted hover:text-ink transition-colors">GitHub</a
      >
      <span class="text-border">|</span>
      <a
        href="https://linkedin.com"
        target="_blank"
        class="editorial text-muted hover:text-ink transition-colors"
        >LinkedIn</a
      >
      <span class="text-border">|</span>
      <a
        href="mailto:hello@rohith.dev"
        class="editorial text-muted hover:text-ink transition-colors"
        >hello@rohith.dev</a
      >
    </div>
  </div>

  <!-- Scroll -->
  <div class="hero-scroll mt-auto mb-8 opacity-0">
    <span class="font-mono text-xs text-muted tracking-widest"
      >scroll &darr;</span
    >
  </div>
</section>
