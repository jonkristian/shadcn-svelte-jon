<script lang="ts">
  import type { HTMLAttributes } from 'svelte/elements';
  import { cn } from '$lib/utils';
  import { getContext } from 'svelte';
  import { onDestroy } from 'svelte';
  import Color from 'color';
  import type { ColorPickerContext } from './color-picker.svelte';

  interface ColorPickerAlphaProps extends HTMLAttributes<HTMLDivElement> {}

  let { class: className, ...restProps }: ColorPickerAlphaProps = $props();

  const colorPicker = getContext<ColorPickerContext>('colorPicker');

  let sliderRef: HTMLDivElement | null = null;
  let isDragging = $state(false);
  let listenersActive = $state(false);

  const baseColor = $derived(
    Color.hsl(colorPicker.hue, colorPicker.saturation, colorPicker.lightness).hex()
  );

  const percentage = $derived(colorPicker.alpha);

  function handlePointerMove(event: PointerEvent) {
    if (!isDragging || !sliderRef) return;

    const rect = sliderRef.getBoundingClientRect();
    const percentage = Math.max(0, Math.min(100, ((event.clientX - rect.left) / rect.width) * 100));
    // Round to whole numbers to avoid decimals
    colorPicker.setAlpha(Math.round(percentage));
  }

  function handlePointerDown(event: PointerEvent) {
    event.preventDefault();
    isDragging = true;
    colorPicker.startDrag();
    
    // Update immediately on click
    if (sliderRef) {
      const rect = sliderRef.getBoundingClientRect();
      const percentage = Math.max(0, Math.min(100, ((event.clientX - rect.left) / rect.width) * 100));
      // Round to whole numbers to avoid decimals
      colorPicker.setAlpha(Math.round(percentage));
    }
    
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
  style="background: url('data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAAMUlEQVQ4T2NkYGAQYcAP3uCTZhw1gGGYhAGBZIA/nYDCgBDAm9BGDWAAJyRCgLaBCAAgXwixzAS0pgAAAABJRU5ErkJggg==') left center, linear-gradient(to right, transparent, {baseColor})"
  {...restProps}
>
  <div
    class="pointer-events-none absolute h-full w-1 -translate-x-1/2 rounded-full border-2 border-white shadow-sm"
    style="left: {percentage}%; box-shadow: 0 0 0 1px rgba(0,0,0,0.5);"
  ></div>
</div>

