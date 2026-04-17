<script>
  import { onMount } from "svelte";
  import gsap from "gsap";
  import { ScrollTrigger } from "gsap/ScrollTrigger";

  gsap.registerPlugin(ScrollTrigger);

  let sectionEl;

  onMount(() => {
    const ctx = gsap.context(() => {
      gsap.fromTo(
        ".contact-rule",
        {
          scaleX: 0,
        },
        {
          scaleX: 1,
          duration: 1,
          ease: "power4.inOut",
          scrollTrigger: { trigger: sectionEl, start: "top 75%" },
        },
      );

      gsap.fromTo(
        ".contact-reveal",
        {
          y: 30,
          opacity: 0,
        },
        {
          y: 0,
          opacity: 1,
          stagger: 0.1,
          duration: 0.7,
          ease: "power3.out",
          scrollTrigger: { trigger: sectionEl, start: "top 65%" },
        },
      );

      // Headline word reveal
      gsap.fromTo(
        ".contact-word",
        {
          y: 50,
          opacity: 0,
        },
        {
          y: 0,
          opacity: 1,
          stagger: 0.06,
          duration: 0.6,
          ease: "power4.out",
          scrollTrigger: { trigger: ".contact-headline", start: "top 75%" },
        },
      );
    }, sectionEl);

    return () => ctx.revert();
  });
</script>

<section
  bind:this={sectionEl}
  id="contact"
  class="py-24 px-6 md:px-12 lg:px-24"
>
  <div class="max-w-5xl">
    <!-- Double rule -->
    <div class="contact-rule h-0.75 bg-ink origin-left mb-1"></div>
    <div class="contact-rule h-px bg-ink origin-left mb-8"></div>

    <!-- Section label -->
    <div class="contact-reveal flex items-baseline gap-4 mb-16">
      <span class="font-mono text-xs text-muted tracking-widest uppercase"
        >Section IV</span
      >
      <span class="text-muted">&mdash;</span>
      <span class="font-mono text-xs text-muted tracking-widest uppercase"
        >Contact</span
      >
    </div>

    <!-- Big headline -->
    <div class="contact-headline mb-12">
      <a href="mailto:hello@rohith.dev" class="group" data-hover>
        <h2
          class="font-serif text-[clamp(2rem,5vw,4.5rem)] font-bold leading-[1.1] tracking-tight"
        >
          <span class="contact-word inline-block">Have</span>{" "}
          <span class="contact-word inline-block">a</span>{" "}
          <span class="contact-word inline-block">project</span>{" "}
          <span class="contact-word inline-block">in</span>{" "}
          <span class="contact-word inline-block">mind?</span><br />
          <span
            class="contact-word inline-block text-red group-hover:text-red-dark transition-colors"
            >Let's</span
          >{" "}
          <span
            class="contact-word inline-block italic text-red group-hover:text-red-dark transition-colors"
            >talk.</span
          >
        </h2>
      </a>
    </div>

    <hr class="rule mb-12" />

    <div class="grid md:grid-cols-12 gap-8">
      <div class="md:col-span-5">
        <p class="contact-reveal text-ink-light leading-relaxed">
          I'm open to freelance work, full-time roles, and interesting
          collaborations. If you're building something that matters, I'd like to
          hear about it.
        </p>
      </div>

      <div class="md:col-span-4 md:col-start-9">
        <div class="contact-reveal space-y-4">
          <a
            href="mailto:hello@rohith.dev"
            class="block text-sm text-ink hover:text-red transition-colors"
          >
            <span class="font-mono text-xs text-muted block mb-1">Email</span>
            hello@rohith.dev
          </a>
          <a
            href="https://github.com/rohithcheryala"
            target="_blank"
            class="block text-sm text-ink hover:text-red transition-colors"
          >
            <span class="font-mono text-xs text-muted block mb-1">GitHub</span>
            github.com/rohithcheryala
          </a>
          <a
            href="https://linkedin.com"
            target="_blank"
            class="block text-sm text-ink hover:text-red transition-colors"
          >
            <span class="font-mono text-xs text-muted block mb-1">LinkedIn</span
            >
            linkedin.com/in/rohithcheryala
          </a>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- Footer -->
<footer class="py-8 px-6 md:px-12 lg:px-24 border-t border-border">
  <div
    class="max-w-5xl flex flex-col md:flex-row justify-between items-center gap-2"
  >
    <span class="font-mono text-xs text-muted">&copy; 2024 Rohith Cheryala</span
    >
    <span class="font-mono text-xs text-muted italic"
      >set in Playfair Display &amp; Inter</span
    >
  </div>
</footer>
