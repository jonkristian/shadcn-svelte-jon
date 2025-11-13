<script lang="ts">
  import type { HTMLAttributes } from 'svelte/elements';
  import { cn } from '$lib/utils';
  import Color from 'color';
  import { setContext } from 'svelte';
  import { Popover as PopoverPrimitive } from 'bits-ui';
  import { Label } from '$lib/components/ui/label';
  import * as InputGroup from '$lib/components/ui/input-group';
  import {
    ColorPickerSelection,
    ColorPickerHue,
    ColorPickerAlpha,
    ColorPickerEyeDropper,
    ColorPickerOutput,
    ColorPickerFormat
  } from './index';

  export interface ColorPickerContext {
    hue: number;
    saturation: number;
    lightness: number;
    alpha: number;
    mode: string;
    setHue: (hue: number) => void;
    setSaturation: (saturation: number) => void;
    setLightness: (lightness: number) => void;
    setAlpha: (alpha: number) => void;
    setMode: (mode: string) => void;
    startDrag: () => void;
    endDrag: () => void;
  }

  interface ColorPickerProps extends HTMLAttributes<HTMLDivElement> {
    value?: string;
    defaultValue?: string;
    onValueChange?: (value: string) => void;
    swatches?: string[];
    disabled?: boolean;
  }

  let {
    value = '',
    defaultValue = '#000000',
    onValueChange,
    swatches = [],
    disabled = false,
    class: className,
    ...restProps
  }: ColorPickerProps = $props();

  function safeColor(colorValue: string | null | undefined): ReturnType<typeof Color> | null {
    if (!colorValue) return null;
    try {
      return Color(colorValue);
    } catch {
      return null;
    }
  }

  const initialColor = safeColor(value) || safeColor(defaultValue) || Color('#000000');
  const defaultColor = safeColor(defaultValue) || Color('#000000');

  let hue = $state(initialColor.hue() || defaultColor.hue() || 0);
  let saturation = $state(initialColor.saturationl() || defaultColor.saturationl() || 100);
  let lightness = $state(initialColor.lightness() || defaultColor.lightness() || 50);
  let alpha = $state((initialColor.alpha() || defaultColor.alpha() || 1) * 100);
  let mode = $state('hsl');

  let isDragging = $state(false);
  let hasUserInteracted = $state(false);
  let isOpen = $state(false);
  let lastNotifiedValue = $state<string | null>(null);

  const displaySwatches = $derived(swatches.length > 0 ? swatches : []);

  const colorPreview = $derived(() => {
    // Use internal state to show current color with alpha
    const color = Color.hsl(hue, saturation, lightness).alpha(alpha / 100);
    const rgb = color.rgb().array();
    return `rgba(${Math.round(rgb[0])}, ${Math.round(rgb[1])}, ${Math.round(rgb[2])}, ${alpha / 100})`;
  });

  // Get display value based on current mode
  const displayValue = $derived(() => {
    if (!value) return '';
    const color = safeColor(value);
    if (!color) return value;
    
    if (mode === 'hsl') {
      const hsl = color.hsl().array().map((v) => Math.round(v));
      return `hsl(${hsl[0]}, ${hsl[1]}%, ${hsl[2]}%)`;
    } else if (mode === 'rgb') {
      const rgb = color.rgb().array().map((v) => Math.round(v));
      return `rgb(${rgb.join(', ')})`;
    } else {
      return color.hex();
    }
  });

  function notifyChange() {
    if (!onValueChange || isDragging || !hasUserInteracted) return;
    
    const color = Color.hsl(hue, saturation, lightness).alpha(alpha / 100);
    let newValue: string;
    
    // Format based on selected mode
    if (mode === 'hsl') {
      const hsl = color.hsl().array().map((v) => Math.round(v));
      newValue = `hsl(${hsl[0]}, ${hsl[1]}%, ${hsl[2]}%)`;
    } else if (mode === 'rgb') {
      const rgb = color.rgb().array().map((v) => Math.round(v));
      newValue = `rgb(${rgb.join(', ')})`;
    } else {
      newValue = color.hex();
    }
    
    // Only call onValueChange if the value actually changed
    if (lastNotifiedValue === newValue) return;
    if (value && value === newValue) {
      lastNotifiedValue = newValue;
      return;
    }
    
    lastNotifiedValue = newValue;
    onValueChange(newValue);
  }

  function startDrag() {
    isDragging = true;
  }

  function endDrag() {
    isDragging = false;
    notifyChange();
  }

  function setHue(newHue: number) {
    if (hue === newHue) return;
    hasUserInteracted = true;
    hue = newHue;
    if (!isDragging) notifyChange();
  }

  function setSaturation(newSaturation: number) {
    if (saturation === newSaturation) return;
    hasUserInteracted = true;
    saturation = newSaturation;
    if (!isDragging) notifyChange();
  }

  function setLightness(newLightness: number) {
    if (lightness === newLightness) return;
    hasUserInteracted = true;
    lightness = newLightness;
    if (!isDragging) notifyChange();
  }

  function setAlpha(newAlpha: number) {
    if (alpha === newAlpha) return;
    hasUserInteracted = true;
    alpha = newAlpha;
    if (!isDragging) notifyChange();
  }

  function setMode(newMode: string) {
    mode = newMode;
    // When mode changes, update the value to the new format
    if (!hasUserInteracted || !value) return;
    
    const color = safeColor(value);
    if (!color) return;
    
    let formattedValue: string;
    if (mode === 'hsl') {
      const hslArray = color.hsl().array().map((v) => Math.round(v));
      formattedValue = `hsl(${hslArray[0]}, ${hslArray[1]}%, ${hslArray[2]}%)`;
    } else if (mode === 'rgb') {
      const rgb = color.rgb().array().map((v) => Math.round(v));
      formattedValue = `rgb(${rgb.join(', ')})`;
    } else {
      formattedValue = color.hex();
    }
    onValueChange?.(formattedValue);
  }

  function handleSwatchClick(swatchColor: string) {
    const color = safeColor(swatchColor);
    if (!color) return;
    
    const hsl = color.hsl().object();
    
    // Update internal state
    hue = hsl.h || 0;
    saturation = hsl.s || 100;
    lightness = hsl.l || 50;
    alpha = (hsl.alpha || 1) * 100;
    hasUserInteracted = true;
    
    // Format based on current mode
    let formattedValue: string;
    if (mode === 'hsl') {
      const hslArray = color.hsl().array().map((v) => Math.round(v));
      formattedValue = `hsl(${hslArray[0]}, ${hslArray[1]}%, ${hslArray[2]}%)`;
    } else if (mode === 'rgb') {
      const rgb = color.rgb().array().map((v) => Math.round(v));
      formattedValue = `rgb(${rgb.join(', ')})`;
    } else {
      formattedValue = color.hex();
    }
    
    onValueChange?.(formattedValue);
  }

  function handleInputChange(newValue: string) {
    if (!newValue.trim()) return;
    
    const color = safeColor(newValue);
    if (!color) return;
    
    const hsl = color.hsl().object();
    
    // Update internal state
    hue = hsl.h || 0;
    saturation = hsl.s || 100;
    lightness = hsl.l || 50;
    alpha = (hsl.alpha || 1) * 100;
    hasUserInteracted = true;
    
    // Format based on current mode
    let formattedValue: string;
    if (mode === 'hsl') {
      const hslArray = color.hsl().array().map((v) => Math.round(v));
      formattedValue = `hsl(${hslArray[0]}, ${hslArray[1]}%, ${hslArray[2]}%)`;
    } else if (mode === 'rgb') {
      const rgb = color.rgb().array().map((v) => Math.round(v));
      formattedValue = `rgb(${rgb.join(', ')})`;
    } else {
      formattedValue = color.hex();
    }
    
    onValueChange?.(formattedValue);
  }

  // Create a stable context object with reactive getters
  const context = $state<ColorPickerContext>({
    get hue() {
      return hue;
    },
    get saturation() {
      return saturation;
    },
    get lightness() {
      return lightness;
    },
    get alpha() {
      return alpha;
    },
    get mode() {
      return mode;
    },
    setHue,
    setSaturation,
    setLightness,
    setAlpha,
    setMode,
    startDrag,
    endDrag
  });

  setContext('colorPicker', context);
</script>

<PopoverPrimitive.Root bind:open={isOpen}>
  <PopoverPrimitive.Trigger>
    <InputGroup.Root
      class="cursor-pointer"
      data-disabled={disabled}
    >
      <InputGroup.Addon align="inline-start">
        <div
          class="h-4 w-4 rounded border cursor-pointer"
          style="background: url('data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAAMUlEQVQ4T2NkYGAQYcAP3uCTZhw1gGGYhAGBZIA/nYDCgBDAm9BGDWAAJyRCgLaBCAAgXwixzAS0pgAAAABJRU5ErkJggg==') left center, {colorPreview()}"
        ></div>
      </InputGroup.Addon>
      <InputGroup.Input
        value={displayValue()}
        type="text"
        placeholder={mode === 'hsl' ? 'hsl(0, 0%, 100%)' : mode === 'rgb' ? 'rgb(255, 255, 255)' : '#FFFFFF'}
        {disabled}
        class="font-mono text-sm"
        onblur={(e) => {
          const target = e.target as HTMLInputElement;
          handleInputChange(target.value);
        }}
        onclick={(e) => e.stopPropagation()}
        onfocus={(e) => e.stopPropagation()}
      />
    </InputGroup.Root>
  </PopoverPrimitive.Trigger>
  <PopoverPrimitive.Portal>
    <PopoverPrimitive.Content
      class={cn(
        'bg-popover text-popover-foreground data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--bits-popover-content-transform-origin) outline-hidden z-50 w-auto rounded-md border p-4 shadow-md'
      )}
      align="start"
      sideOffset={4}
    >
      {#if isOpen}
        <div class="space-y-4">
          <ColorPickerSelection class="h-48 w-full" />
          <div class="flex items-center gap-4">
            <ColorPickerEyeDropper />
            <div class="grid w-full gap-1">
              <ColorPickerHue />
              <ColorPickerAlpha />
            </div>
          </div>
          <div class="flex items-center gap-2">
            <ColorPickerFormat class="flex-1" />
            <ColorPickerOutput />
          </div>
        </div>

        {#if displaySwatches.length > 0}
          <div class="mt-4 space-y-2">
            <div class="grid grid-cols-8 gap-2">
              {#each displaySwatches as swatchColor}
                <button
                  type="button"
                  class="h-8 w-8 rounded border-2 transition-all hover:scale-110 {value === swatchColor
                    ? 'border-primary ring-2 ring-primary/20'
                    : 'border-border'}"
                  style="background-color: {swatchColor}"
                  onclick={() => handleSwatchClick(swatchColor)}
                  title={swatchColor}
                ></button>
              {/each}
            </div>
          </div>
        {/if}
      {/if}
    </PopoverPrimitive.Content>
  </PopoverPrimitive.Portal>
</PopoverPrimitive.Root>
