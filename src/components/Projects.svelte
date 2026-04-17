<script>
  import { onMount } from "svelte";
  import gsap from "gsap";
  import { ScrollTrigger } from "gsap/ScrollTrigger";

  gsap.registerPlugin(ScrollTrigger);

  let sectionEl;

  const projects = [
    {
      title: "LocalBrew",
      type: "Privacy-First File Toolkit",
      year: "2024",
      description:
        "A browser-based file processing suite that never uploads your files. 23 tools for images and PDFs — conversion, compression, background removal, OCR, watermarking — all running client-side via WebAssembly.",
      details: [
        "Zero network requests for file data — verified by a built-in network monitor that patches fetch/XHR",
        "WASM codecs loaded on-demand: jSquash for images, QPDF for PDFs, ONNX Runtime for AI features",
        "Web Workers keep the UI responsive during heavy processing",
      ],
      tech: "Svelte 5, WebAssembly, ONNX Runtime, pdf-lib, Tesseract.js",
      url: "https://github.com/rohithcheryala",
    },
    {
      title: "ResumeForge",
      type: "Resume Builder & Job Tracker",
      year: "2024",
      description:
        "A full-stack platform for building resumes in LaTeX, Typst, or HTML — with job application tracking, AI-powered tailoring, and a browser extension that clips job postings from any board.",
      details: [
        "Multi-format PDF compilation via Docker (LaTeX/Typst) and SwiftLaTeX WASM",
        "Resume data stored as JSON with Mustache templating for maximum portability",
        "Passkey auth, plan-based quotas, structured logging, rate limiting",
      ],
      tech: "SvelteKit, Prisma, SQLite, CodeMirror, better-auth",
      url: "https://github.com/rohithcheryala",
    },
  ];

  onMount(() => {
    const ctx = gsap.context(() => {
      gsap.fromTo(
        ".projects-rule",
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
        ".projects-reveal",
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

      gsap.utils.toArray(".project-entry").forEach((entry) => {
        gsap.fromTo(
          entry,
          {
            y: 40,
            opacity: 0,
          },
          {
            y: 0,
            opacity: 1,
            duration: 0.8,
            ease: "power3.out",
            scrollTrigger: { trigger: entry, start: "top 80%" },
          },
        );
      });
    }, sectionEl);

    return () => ctx.revert();
  });
</script>

<section
  bind:this={sectionEl}
  id="projects"
  class="py-24 px-6 md:px-12 lg:px-24"
>
  <div class="max-w-5xl">
    <!-- Double rule -->
    <div class="projects-rule h-0.75 bg-ink origin-left mb-1"></div>
    <div class="projects-rule h-px bg-ink origin-left mb-8"></div>

    <!-- Section label -->
    <div class="projects-reveal flex items-baseline gap-4 mb-16">
      <span class="font-mono text-xs text-muted tracking-widest uppercase"
        >Section II</span
      >
      <span class="text-muted">&mdash;</span>
      <span class="font-mono text-xs text-muted tracking-widest uppercase"
        >Selected Work</span
      >
    </div>

    <!-- Project entries -->
    <div class="space-y-20">
      {#each projects as project, i}
        <article class="project-entry">
          <!-- Project header -->
          <div class="flex flex-wrap items-baseline justify-between gap-4 mb-6">
            <div class="flex items-baseline gap-4">
              <span class="font-mono text-xs text-muted"
                >{String(i + 1).padStart(2, "0")}</span
              >
              <h3
                class="font-serif text-3xl md:text-4xl font-bold tracking-tight"
              >
                {project.title}
              </h3>
            </div>
            <div class="flex items-center gap-4">
              <span class="font-mono text-xs text-muted">{project.year}</span>
              <span class="stamp">{project.type}</span>
            </div>
          </div>

          <hr class="rule mb-6" />

          <!-- Two column layout -->
          <div class="grid md:grid-cols-12 gap-8">
            <div class="md:col-span-7">
              <p class="text-ink-light leading-relaxed mb-6">
                {project.description}
              </p>

              <!-- Key details as a list -->
              <ul class="space-y-3">
                {#each project.details as detail}
                  <li class="flex gap-3 text-sm text-ink-light leading-relaxed">
                    <span class="text-red mt-1 shrink-0">&bull;</span>
                    <span>{detail}</span>
                  </li>
                {/each}
              </ul>
            </div>

            <div class="md:col-span-4 md:col-start-9">
              <div class="border-t border-border pt-4 mb-6">
                <span
                  class="font-mono text-xs text-muted uppercase tracking-wider"
                  >Built with</span
                >
                <p class="text-sm text-ink-light mt-2 leading-relaxed">
                  {project.tech}
                </p>
              </div>

              <a
                href={project.url}
                target="_blank"
                class="inline-flex items-center gap-2 text-sm font-medium text-ink hover:text-red transition-colors group"
                data-hover
              >
                View project
                <svg
                  class="w-3.5 h-3.5 group-hover:translate-x-1 transition-transform"
                  fill="none"
                  viewBox="0 0 24 24"
                  stroke="currentColor"
                  stroke-width="2"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    d="M7 17L17 7M17 7H7M17 7v10"
                  />
                </svg>
              </a>
            </div>
          </div>
        </article>
      {/each}
    </div>
  </div>
</section>
