<script lang="ts">
  import type { HTMLAttributes } from 'svelte/elements';
  import { cn } from '$lib/utils';
  import { getContext } from 'svelte';
  import * as Select from '$lib/components/ui/select';
  import type { ColorPickerContext } from './color-picker.svelte';

  interface ColorPickerOutputProps extends HTMLAttributes<HTMLDivElement> {}

  let { class: className, ...restProps }: ColorPickerOutputProps = $props();

  const colorPicker = getContext<ColorPickerContext>('colorPicker');

  const formats = ['hsl', 'rgb', 'hex'];
  const selectedFormat = $derived(colorPicker.mode);

  function handleValueChange(newValue: string | undefined) {
    if (newValue !== undefined) {
      colorPicker.setMode(newValue);
    }
  }
</script>

<Select.Root type="single" value={selectedFormat} onValueChange={handleValueChange}>
  <Select.Trigger size="sm" class={cn('w-20 shrink-0 text-xs', className)}>
    <span class="text-xs">{selectedFormat.toUpperCase()}</span>
  </Select.Trigger>
  <Select.Content>
    {#each formats as format}
      <Select.Item value={format} label={format.toUpperCase()}>
        {format.toUpperCase()}
      </Select.Item>
    {/each}
  </Select.Content>
</Select.Root>

