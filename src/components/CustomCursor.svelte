<script>
  import { onMount } from 'svelte';

  let cursorX = $state(0);
  let cursorY = $state(0);
  let isLink = $state(false);
  let isVisible = $state(false);

  onMount(() => {
    const isTouchDevice = 'ontouchstart' in window;
    if (isTouchDevice) return;

    document.body.style.cursor = 'none';

    const onMove = (e) => {
      cursorX = e.clientX;
      cursorY = e.clientY;
      if (!isVisible) isVisible = true;
    };

    const onOver = (e) => {
      if (e.target.closest('a, button, [role="button"], [data-hover]')) {
        isLink = true;
      }
    };

    const onOut = (e) => {
      if (e.target.closest('a, button, [role="button"], [data-hover]')) {
        isLink = false;
      }
    };

    document.addEventListener('mousemove', onMove);
    document.addEventListener('mouseover', onOver);
    document.addEventListener('mouseout', onOut);

    return () => {
      document.body.style.cursor = '';
      document.removeEventListener('mousemove', onMove);
      document.removeEventListener('mouseover', onOver);
      document.removeEventListener('mouseout', onOut);
    };
  });
</script>

<!-- Small crosshair cursor — like a typesetter's mark -->
<div
  class="fixed top-0 left-0 pointer-events-none z-[10000]"
  style="
    transform: translate({cursorX}px, {cursorY}px);
    opacity: {isVisible ? 1 : 0};
    transition: opacity 0.3s;
  "
>
  <!-- Vertical line -->
  <div
    class="absolute bg-red transition-all duration-200"
    style="
      width: 1.5px;
      height: {isLink ? '28px' : '18px'};
      left: -0.75px;
      top: {isLink ? '-14px' : '-9px'};
    "
  ></div>
  <!-- Horizontal line -->
  <div
    class="absolute bg-red transition-all duration-200"
    style="
      height: 1.5px;
      width: {isLink ? '28px' : '18px'};
      top: -0.75px;
      left: {isLink ? '-14px' : '-9px'};
    "
  ></div>
</div>
