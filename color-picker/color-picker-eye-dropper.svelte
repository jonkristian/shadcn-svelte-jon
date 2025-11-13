<script lang="ts">
  import type { HTMLButtonAttributes } from 'svelte/elements';
  import { cn } from '$lib/utils';
  import { getContext } from 'svelte';
  import { browser } from '$app/environment';
  import Color from 'color';
  import { Button } from '$lib/components/ui/button';
  import { Pipette } from '@lucide/svelte';
  import type { ColorPickerContext } from './color-picker.svelte';

  interface ColorPickerEyeDropperProps extends HTMLButtonAttributes {}

  let { class: className, ...restProps }: ColorPickerEyeDropperProps = $props();

  const colorPicker = getContext<ColorPickerContext>('colorPicker');

  // Check if EyeDropper API is available
  const isEyeDropperAvailable = $derived(
    browser && typeof window !== 'undefined' && 'EyeDropper' in window
  );

  async function handleEyeDropper() {
    if (!isEyeDropperAvailable) return;
    
    try {
      // @ts-expect-error - EyeDropper API is experimental
      const eyeDropper = new window.EyeDropper();
      const result = await eyeDropper.open();
      const color = Color(result.sRGBHex);
      const hsl = color.hsl().object();
      
      // Convert to color picker format (hue: 0-360, saturation/lightness: 0-100) and set all values
      colorPicker.setHue(hsl.h || 0);
      colorPicker.setSaturation((hsl.s || 0) * 100);
      colorPicker.setLightness((hsl.l || 0) * 100);
      colorPicker.setAlpha((hsl.alpha || 1) * 100);
    } catch (error) {
      // User cancelled or API not available - silently ignore
      if (error instanceof Error && error.name !== 'AbortError' && error.name !== 'NotSupportedError') {
        console.warn('EyeDropper failed:', error);
      }
    }
  }
</script>

{#if isEyeDropperAvailable}
  <Button
    type="button"
    variant="outline"
    size="icon"
    class={cn('shrink-0 text-muted-foreground', className)}
    onclick={handleEyeDropper}
    title="Pick color from screen"
  >
    <Pipette class="size-4" />
  </Button>
{/if}

