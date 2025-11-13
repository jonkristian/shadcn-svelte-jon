<script lang="ts">
  import type { HTMLAttributes } from 'svelte/elements';
  import { cn } from '$lib/utils';
  import { getContext } from 'svelte';
  import { onDestroy } from 'svelte';
  import type { ColorPickerContext } from './color-picker.svelte';

  interface ColorPickerHueProps extends HTMLAttributes<HTMLDivElement> {}

  let { class: className, ...restProps }: ColorPickerHueProps = $props();

  const colorPicker = getContext<ColorPickerContext>('colorPicker');

  let sliderRef: HTMLDivElement | null = null;
  let isDragging = $state(false);
  let listenersActive = $state(false);

  const hueGradient = $derived(
    'linear-gradient(to right, hsl(0, 100%, 50%), hsl(60, 100%, 50%), hsl(120, 100%, 50%), hsl(180, 100%, 50%), hsl(240, 100%, 50%), hsl(300, 100%, 50%), hsl(360, 100%, 50%))'
  );

  const percentage = $derived((colorPicker.hue / 360) * 100);

  function handlePointerMove(event: PointerEvent) {
    if (!isDragging || !sliderRef) return;

    const rect = sliderRef.getBoundingClientRect();
    const percentage = Math.max(0, Math.min(1, (event.clientX - rect.left) / rect.width));
    const newHue = Math.round(percentage * 360);
    colorPicker.setHue(newHue);
  }

  function handlePointerDown(event: PointerEvent) {
    event.preventDefault();
    isDragging = true;
    colorPicker.startDrag();
    handlePointerMove(event);
    
    // Add window listeners for dragging
    if (!listenersActive) {
      window.addEventListener('pointermove', handlePointerMove);
      window.addEventListener('pointerup', handlePointerUp);
      listenersActive = true;
    }
  }

  function handlePointerUp() {
    isDragging = false;
    colorPicker.endDrag();
    
    // Remove window listeners
    if (listenersActive) {
      window.removeEventListener('pointermove', handlePointerMove);
      window.removeEventListener('pointerup', handlePointerUp);
      listenersActive = false;
    }
  }

  // Cleanup on unmount
  onDestroy(() => {
    if (listenersActive) {
      window.removeEventListener('pointermove', handlePointerMove);
      window.removeEventListener('pointerup', handlePointerUp);
    }
  });
</script>

<div
  bind:this={sliderRef}
  class={cn('relative h-4 w-full cursor-pointer rounded-full', className)}
  onpointerdown={handlePointerDown}
  style="background: {hueGradient}"
  {...restProps}
>
  <div
    class="pointer-events-none absolute h-full w-1 -translate-x-1/2 rounded-full border-2 border-white shadow-sm"
    style="left: {percentage}%; box-shadow: 0 0 0 1px rgba(0,0,0,0.5);"
  ></div>
</div>

