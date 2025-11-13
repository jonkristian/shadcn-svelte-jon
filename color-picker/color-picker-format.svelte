<script lang="ts">
  import type { HTMLAttributes } from 'svelte/elements';
  import { cn } from '$lib/utils';
  import { getContext } from 'svelte';
  import Color from 'color';
  import { Input } from '$lib/components/ui/input';
  import type { ColorPickerContext } from './color-picker.svelte';

  interface ColorPickerFormatProps extends HTMLAttributes<HTMLDivElement> {}

  let { class: className, ...restProps }: ColorPickerFormatProps = $props();

  const colorPicker = getContext<ColorPickerContext>('colorPicker');

  const color = $derived(
    Color.hsl(colorPicker.hue, colorPicker.saturation, colorPicker.lightness).alpha(
      colorPicker.alpha / 100
    )
  );
</script>

<div class={cn('-space-x-px flex items-center rounded-md shadow-sm w-[196px]', className)} {...restProps}>
  {#if colorPicker.mode === 'hsl'}
    {#each color.hsl().array().map((v) => Math.round(v)) as value, index}
      <Input
        class="h-8 w-12 rounded-r-none bg-secondary px-2 text-xs shadow-none {index ? 'rounded-l-none' : ''}"
        readonly
        type="text"
        value={value}
      />
    {/each}
    <div class="relative">
      <Input
        class="h-8 w-[3.25rem] rounded-l-none bg-secondary px-2 text-xs shadow-none"
        readonly
        type="text"
        value={Math.round(colorPicker.alpha)}
      />
      <span class="absolute right-2 top-1/2 -translate-y-1/2 text-xs text-muted-foreground">%</span>
    </div>
  {:else if colorPicker.mode === 'rgb'}
    {#each color.rgb().array().map((v) => Math.round(v)) as value, index}
      <Input
        class="h-8 w-12 rounded-r-none bg-secondary px-2 text-xs shadow-none {index ? 'rounded-l-none' : ''}"
        readonly
        type="text"
        value={value}
      />
    {/each}
    <div class="relative">
      <Input
        class="h-8 w-[3.25rem] rounded-l-none bg-secondary px-2 text-xs shadow-none"
        readonly
        type="text"
        value={Math.round(colorPicker.alpha)}
      />
      <span class="absolute right-2 top-1/2 -translate-y-1/2 text-xs text-muted-foreground">%</span>
    </div>
  {:else if colorPicker.mode === 'hex'}
    <Input
      class="h-8 w-32 rounded-r-none bg-secondary px-2 text-xs shadow-none"
      readonly
      type="text"
      value={color.hex()}
    />
    <div class="relative">
      <Input
        class="h-8 w-[3.25rem] rounded-l-none bg-secondary px-2 text-xs shadow-none"
        readonly
        type="text"
        value={Math.round(colorPicker.alpha)}
      />
      <span class="absolute right-2 top-1/2 -translate-y-1/2 text-xs text-muted-foreground">%</span>
    </div>
  {/if}
</div>

