<script>
  import { onMount } from "svelte";
  import gsap from "gsap";
  import { ScrollTrigger } from "gsap/ScrollTrigger";

  gsap.registerPlugin(ScrollTrigger);

  let sectionEl;

  const categories = [
    {
      label: "Languages",
      items: ["TypeScript", "JavaScript", "Python", "SQL", "HTML/CSS"],
    },
    {
      label: "Frameworks",
      items: ["Svelte/SvelteKit", "Astro", "Node.js", "FastAPI", "Express"],
    },
    {
      label: "Data & Infra",
      items: ["PostgreSQL", "SQLite", "Prisma", "Redis", "Docker"],
    },
    {
      label: "Specialties",
      items: [
        "WebAssembly",
        "ONNX Runtime",
        "Web Workers",
        "PDF Processing",
        "Browser Extensions",
      ],
    },
  ];

  onMount(() => {
    const ctx = gsap.context(() => {
      gsap.fromTo(
        ".skills-rule",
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
        ".skills-reveal",
        {
          y: 30,
          opacity: 0,
        },
        {
          y: 0,
          opacity: 1,
          stagger: 0.08,
          duration: 0.7,
          ease: "power3.out",
          scrollTrigger: { trigger: sectionEl, start: "top 65%" },
        },
      );

      gsap.utils.toArray(".skill-col").forEach((col) => {
        gsap.fromTo(
          col,
          {
            y: 30,
            opacity: 0,
          },
          {
            y: 0,
            opacity: 1,
            duration: 0.6,
            ease: "power3.out",
            scrollTrigger: { trigger: col, start: "top 85%" },
          },
        );
      });
    }, sectionEl);

    return () => ctx.revert();
  });
</script>

<section bind:this={sectionEl} id="skills" class="py-24 px-6 md:px-12 lg:px-24">
  <div class="max-w-5xl">
    <!-- Double rule -->
    <div class="skills-rule h-0.75 bg-ink origin-left mb-1"></div>
    <div class="skills-rule h-px bg-ink origin-left mb-8"></div>

    <!-- Section label -->
    <div class="skills-reveal flex items-baseline gap-4 mb-16">
      <span class="font-mono text-xs text-muted tracking-widest uppercase"
        >Section III</span
      >
      <span class="text-muted">&mdash;</span>
      <span class="font-mono text-xs text-muted tracking-widest uppercase"
        >Toolkit</span
      >
    </div>

    <!-- 4-column newspaper grid -->
    <div class="grid grid-cols-2 md:grid-cols-4 gap-0">
      {#each categories as cat, i}
        <div
          class="skill-col {i < 3
            ? 'col-rule'
            : ''} px-4 md:px-6 first:pl-0 last:pr-0"
        >
          <h3
            class="font-serif text-lg font-bold mb-4 pb-3 border-b border-border"
          >
            {cat.label}
          </h3>
          <ul class="space-y-2.5">
            {#each cat.items as item}
              <li
                class="text-sm text-ink-light hover:text-red transition-colors cursor-default"
              >
                {item}
              </li>
            {/each}
          </ul>
        </div>
      {/each}
    </div>

    <!-- Footnote -->
    <div class="skills-reveal mt-12 pt-6 border-t border-border">
      <p class="text-xs text-muted italic">
        This is not an exhaustive list. I pick up whatever the problem requires.
      </p>
    </div>
  </div>
</section>
