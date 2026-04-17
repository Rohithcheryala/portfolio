<script>
  import { onMount } from "svelte";
  import gsap from "gsap";
  import { ScrollTrigger } from "gsap/ScrollTrigger";

  gsap.registerPlugin(ScrollTrigger);

  let sectionEl;

  onMount(() => {
    const ctx = gsap.context(() => {
      // Section divider
      gsap.fromTo(
        ".about-rule",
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

      // Stagger paragraphs
      gsap.fromTo(
        ".about-reveal",
        {
          y: 30,
          opacity: 0,
        },
        {
          y: 0,
          opacity: 1,
          stagger: 0.12,
          duration: 0.7,
          ease: "power3.out",
          scrollTrigger: { trigger: sectionEl, start: "top 65%" },
        },
      );
    }, sectionEl);

    return () => ctx.revert();
  });
</script>

<section bind:this={sectionEl} id="about" class="py-24 px-6 md:px-12 lg:px-24">
  <div class="max-w-5xl">
    <!-- Double rule -->
    <div class="about-rule h-0.75 bg-ink origin-left mb-1"></div>
    <div class="about-rule h-px bg-ink origin-left mb-8"></div>

    <!-- Section label -->
    <div class="about-reveal flex items-baseline gap-4 mb-10">
      <span class="font-mono text-xs text-muted tracking-widest uppercase"
        >Section I</span
      >
      <span class="text-muted">&mdash;</span>
      <span class="font-mono text-xs text-muted tracking-widest uppercase"
        >About</span
      >
    </div>

    <div class="grid md:grid-cols-12 gap-x-12 gap-y-8">
      <!-- Left column - editorial intro -->
      <div class="md:col-span-7">
        <p
          class="about-reveal drop-cap text-lg leading-relaxed text-ink-light mb-6"
        >
          I'm a backend engineer who cares deeply about what happens after the
          user clicks the button. My work sits at the intersection of privacy,
          performance, and practical problem-solving — building systems that do
          exactly what they claim, nothing more.
        </p>
        <p class="about-reveal text-lg leading-relaxed text-ink-light mb-6">
          Most recently, I built <a
            href="https://github.com/rohithcheryala"
            class="editorial font-medium text-ink">LocalBrew</a
          > — a file processing toolkit that runs entirely in your browser via WebAssembly.
          No uploads, no servers, no trust required. 23 tools for images and PDFs,
          all offline.
        </p>
        <p class="about-reveal text-lg leading-relaxed text-ink-light">
          Before that, <a
            href="https://github.com/rohithcheryala"
            class="editorial font-medium text-ink">ResumeForge</a
          > — a resume builder with multi-format compilation (LaTeX, Typst, HTML),
          job tracking, AI tailoring, and a browser extension that clips job postings.
          It's the tool I wished existed when I was job hunting.
        </p>
      </div>

      <!-- Right column - facts -->
      <div class="md:col-span-4 md:col-start-9">
        <div class="about-reveal border-t border-border pt-4 mb-6">
          <span class="font-mono text-xs text-muted uppercase tracking-wider"
            >Based in</span
          >
          <p class="font-serif text-lg mt-1">Hyderabad, India</p>
        </div>
        <div class="about-reveal border-t border-border pt-4 mb-6">
          <span class="font-mono text-xs text-muted uppercase tracking-wider"
            >Focus</span
          >
          <p class="font-serif text-lg mt-1">Backend & Privacy-First Tools</p>
        </div>
        <div class="about-reveal border-t border-border pt-4 mb-6">
          <span class="font-mono text-xs text-muted uppercase tracking-wider"
            >Stack</span
          >
          <p class="font-serif text-lg mt-1">Svelte, Node, Python, WASM</p>
        </div>
        <div class="about-reveal border-t border-border pt-4">
          <span class="font-mono text-xs text-muted uppercase tracking-wider"
            >Status</span
          >
          <p class="font-serif text-lg mt-1">
            <span class="stamp">Available for work</span>
          </p>
        </div>
      </div>
    </div>
  </div>
</section>
