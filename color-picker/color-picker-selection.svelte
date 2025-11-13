<script lang="ts">
  import type { HTMLAttributes } from 'svelte/elements';
  import { cn } from '$lib/utils';
  import { getContext } from 'svelte';
  import { onDestroy } from 'svelte';
  import type { ColorPickerContext } from './color-picker.svelte';

  interface ColorPickerSelectionProps extends HTMLAttributes<HTMLDivElement> {}

  let { class: className, ...restProps }: ColorPickerSelectionProps = $props();

  const colorPicker = getContext<ColorPickerContext>('colorPicker');

  let containerRef: HTMLDivElement | null = null;
  let isDragging = $state(false);
  let dragPositionX = $state(0);
  let dragPositionY = $state(0);
  let listenersActive = $state(false);

  const backgroundGradient = $derived(
    `linear-gradient(0deg, rgba(0,0,0,1), rgba(0,0,0,0)), linear-gradient(90deg, rgba(255,255,255,1), rgba(255,255,255,0)), hsl(${colorPicker.hue}, 100%, 50%)`
  );

  // Calculate position from saturation/lightness when not dragging
  const calculatedX = $derived(colorPicker.saturation / 100);
  const calculatedY = $derived.by(() => {
    const lightnessPercent = colorPicker.lightness / 100;
    const topLightness = calculatedX < 0.01 ? 1 : 0.5 + 0.5 * (1 - calculatedX);
    const y = 1 - lightnessPercent / topLightness;
    return Math.max(0, Math.min(1, y));
  });

  // Use drag position when dragging, otherwise use calculated position
  const positionX = $derived(isDragging ? dragPositionX : calculatedX);
  const positionY = $derived(isDragging ? dragPositionY : calculatedY);

  function handlePointerMove(event: PointerEvent) {
    if (!isDragging || !containerRef) return;

    const rect = containerRef.getBoundingClientRect();
    const x = Math.max(0, Math.min(1, (event.clientX - rect.left) / rect.width));
    const y = Math.max(0, Math.min(1, (event.clientY - rect.top) / rect.height));

    dragPositionX = x;
    dragPositionY = y;
    colorPicker.setSaturation(x * 100);

    const topLightness = x < 0.01 ? 100 : 50 + 50 * (1 - x);
    const lightness = topLightness * (1 - y);
    colorPicker.setLightness(lightness);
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
  bind:this={containerRef}
  class={cn('relative size-full cursor-crosshair rounded', className)}
  onpointerdown={handlePointerDown}
  style="background: {backgroundGradient}"
  {...restProps}
>
  <div
    class="pointer-events-none absolute h-4 w-4 -translate-x-1/2 -translate-y-1/2 rounded-full border-2 border-white"
    style="left: {positionX * 100}%; top: {positionY * 100}%; box-shadow: 0 0 0 1px rgba(0,0,0,0.5);"
  ></div>
</div>

