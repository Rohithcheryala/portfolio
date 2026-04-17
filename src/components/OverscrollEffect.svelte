<script>
  import { onMount } from 'svelte';

  let pullAmount = $state(0);
  let isReleasing = $state(false);
  let message = $state('');

  const messages = [
    "You've reached the top.",
    "Nothing above here.",
    "That's the ceiling.",
    "End of scroll. Beginning of page.",
    "You're at the masthead.",
    "First edition starts here.",
  ];

  onMount(() => {
    let startY = 0;
    let pulling = false;
    let msgIndex = 0;

    function pickMessage() {
      // Only pick a new message if we're starting a fresh pull
      if (!message) {
        message = messages[msgIndex % messages.length];
        msgIndex++;
      }
    }

    const onTouchStart = (e) => {
      if (window.scrollY <= 0) {
        startY = e.touches ? e.touches[0].clientY : 0;
      }
    };

    const onWheel = (e) => {
      if (window.scrollY <= 0 && e.deltaY < 0) {
        e.preventDefault();
        pullAmount = Math.min(pullAmount + Math.abs(e.deltaY) * 0.3, 120);
        pickMessage();

        clearTimeout(window.__overscrollTimer);
        window.__overscrollTimer = setTimeout(() => {
          isReleasing = true;
          pullAmount = 0;
          setTimeout(() => {
            isReleasing = false;
            message = '';
          }, 400);
        }, 300);
      }
    };

    // Touch support
    const onTouchMove = (e) => {
      if (window.scrollY <= 0) {
        const currentY = e.touches[0].clientY;
        const diff = currentY - startY;
        if (diff > 0) {
          pulling = true;
          pullAmount = Math.min(diff * 0.4, 120);
          pickMessage();
        }
      }
    };

    const onTouchEnd = () => {
      if (pulling) {
        pulling = false;
        isReleasing = true;
        pullAmount = 0;
        setTimeout(() => {
          isReleasing = false;
          message = '';
        }, 400);
      }
    };

    document.addEventListener('wheel', onWheel, { passive: false });
    document.addEventListener('touchstart', onTouchStart, { passive: true });
    document.addEventListener('touchmove', onTouchMove, { passive: true });
    document.addEventListener('touchend', onTouchEnd);

    return () => {
      document.removeEventListener('wheel', onWheel);
      document.removeEventListener('touchstart', onTouchStart);
      document.removeEventListener('touchmove', onTouchMove);
      document.removeEventListener('touchend', onTouchEnd);
    };
  });

  let progress = $derived(Math.min(pullAmount / 120, 1));
</script>

<!-- Pull-down strip -->
<div
  class="fixed top-0 left-0 w-full z-[900] flex items-end justify-center overflow-hidden pointer-events-none"
  style="
    height: {pullAmount}px;
    transition: {isReleasing ? 'height 0.4s cubic-bezier(0.4, 0, 0.2, 1)' : 'none'};
  "
>
  <!-- Background -->
  <div class="absolute inset-0 bg-ink" style="opacity: {progress * 0.95};"></div>

  <!-- Content -->
  <div
    class="relative pb-4 text-center"
    style="opacity: {progress}; transform: translateY({(1 - progress) * 10}px);"
  >
    {#if message && progress > 0.3}
      <p class="font-mono text-xs text-cream tracking-widest uppercase">{message}</p>
    {/if}

    <!-- Thin red progress line -->
    <div class="mt-2 mx-auto h-px bg-red" style="width: {progress * 80}px; transition: width 0.1s;"></div>
  </div>
</div>
