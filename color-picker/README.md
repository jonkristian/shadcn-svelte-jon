# Svelte Color Picker

Color picker component for Svelte 5 built with `shadcn-svelte`.

![Color Picker Screenshot](./screenshot.png)

## Features

- 🎨 **Full color selection** - HSL color space with visual selection area
- 🔲 **Alpha/Opacity support** - Transparency control with visual feedback
- 🎯 **Multiple format support** - HSL, RGB, and HEX output formats
- 🎨 **Predefined color swatches** - Default swatches from config, customizable via props
- 👁️ **EyeDropper API** - Pick colors from your screen (Chrome, Edge, Opera)
- ⌨️ **Editable input** - Type or paste color values directly

## Installation

This component requires:

- `svelte` (v5+)
- `shadcn-svelte` components (button, input, label, popover, select, slider, input-group)
- `bits-ui` (for Popover primitives)
- `color` package (`npm install color`)
- `@lucide/svelte` (for icons)

## Usage

### Basic Example

```svelte
<script>
  import { ColorPicker } from './color-picker';
  // import { ColorPicker } from '$lib/components/ui/color-picker';
  
  let color = $state('#FF5733');
</script>

<ColorPicker
  value={color}
  onValueChange={(newColor) => {
    color = newColor;
  }}
/>
```

The color picker automatically uses default swatches from `$lib/config/colors.ts`. To use custom swatches:

```svelte
<script>
  import { ColorPicker } from './color-picker';
  // import { ColorPicker } from '$lib/components/ui/color-picker';
  
  const customColors = [
    'hsl(200, 100%, 50%)',
    'hsl(120, 50%, 50%)',
    '#FF5733'
  ];
  
  let color = $state('#FF5733');
</script>

<ColorPicker
  value={color}
  onValueChange={(newColor) => {
    color = newColor;
  }}
  swatches={customColors}
/>
```

## API

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `value` | `string` | `''` | Current color value (HSL, RGB, or HEX format) |
| `defaultValue` | `string` | `'#000000'` | Default color when value is empty |
| `onValueChange` | `(value: string) => void` | `undefined` | Callback when color changes |
| `swatches` | `string[]` | `[]` | Array of predefined color swatches. If empty, defaults from `colors.ts` are used |
| `disabled` | `boolean` | `false` | Disable the color picker |

### Color Formats

The color picker supports three output formats:

- **HSL**: `hsl(0, 100%, 50%)` - Default format
- **RGB**: `rgb(255, 0, 0)`
- **HEX**: `#FF0000`

The format can be changed using the format selector in the popover. The input field accepts any of these formats when typing.

## Browser Support

- **EyeDropper API**: Chrome 95+, Edge 95+, Opera 81+
- **All other features**: All modern browsers

The EyeDropper button automatically hides in browsers that don't support the API.
