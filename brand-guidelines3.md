# Brand Guidelines 3 - Figma Style Guidelines

## Overview
This document outlines the brand guidelines based on **Figma Style Guidelines** design system principles. This follows modern design token methodology with primitive, semantic, and component-level tokens for consistent design implementation across all platforms.

## Design Philosophy

### Core Principles
- **Token-Based Design**: All design values are defined as reusable tokens
- **Semantic Naming**: Tokens are named by purpose, not appearance
- **Scalable System**: Design tokens scale across different platforms and devices
- **Accessibility First**: All color combinations meet WCAG AA standards
- **Theme Support**: Support for light/dark modes and multiple themes
- **Developer-Friendly**: Tokens map directly to CSS variables and code

### Design Token Hierarchy

1. **Primitive Tokens** (Foundation): Raw values like `blue-500`, `spacing-8px`
2. **Semantic Tokens** (Intent): Purpose-based names like `background/primary`, `text/on-warning`
3. **Component Tokens** (Usage): Component-specific tokens like `button/primary/background-default`

## Color System

### Color Structure

Colors are organized in a hierarchical system:
- **Base Colors**: Primary color scales (100-900)
- **Semantic Colors**: Colors mapped to usage (background, text, border, state)
- **Theme Modes**: Light and dark mode variations

### Primitive Color Tokens

#### Primary Color Scale
- **Primary 50**: `#f0f9ff` (Lightest)
- **Primary 100**: `#e0f2fe`
- **Primary 200**: `#bae6fd`
- **Primary 300**: `#7dd3fc`
- **Primary 400**: `#38bdf8`
- **Primary 500**: `#0ea5e9` (Base)
- **Primary 600**: `#0284c7`
- **Primary 700**: `#0369a1`
- **Primary 800**: `#075985`
- **Primary 900**: `#0c4a6e` (Darkest)

#### Neutral/Gray Scale
- **Neutral 50**: `#fafafa` (Lightest)
- **Neutral 100**: `#f5f5f5`
- **Neutral 200**: `#e5e5e5`
- **Neutral 300**: `#d4d4d4`
- **Neutral 400**: `#a3a3a3`
- **Neutral 500**: `#737373` (Base)
- **Neutral 600**: `#525252`
- **Neutral 700**: `#404040`
- **Neutral 800**: `#262626`
- **Neutral 900**: `#171717` (Darkest)

#### Accent Colors
- **Success**: `#10b981` (Green 500)
- **Warning**: `#f59e0b` (Amber 500)
- **Error**: `#ef4444` (Red 500)
- **Info**: `#3b82f6` (Blue 500)

### Semantic Color Tokens

#### Background Colors
- **Background Primary**: `var(--color-neutral-50)` (Light mode) / `var(--color-neutral-900)` (Dark mode)
- **Background Secondary**: `var(--color-neutral-100)` / `var(--color-neutral-800)`
- **Background Tertiary**: `var(--color-neutral-200)` / `var(--color-neutral-700)`
- **Background Inverse**: `var(--color-neutral-900)` / `var(--color-neutral-50)`
- **Background Overlay**: `rgba(0, 0, 0, 0.5)`

#### Text Colors
- **Text Primary**: `var(--color-neutral-900)` / `var(--color-neutral-50)`
- **Text Secondary**: `var(--color-neutral-700)` / `var(--color-neutral-300)`
- **Text Tertiary**: `var(--color-neutral-500)` / `var(--color-neutral-500)`
- **Text Disabled**: `var(--color-neutral-400)` / `var(--color-neutral-600)`
- **Text Inverse**: `var(--color-neutral-50)` / `var(--color-neutral-900)`
- **Text On Primary**: `var(--color-neutral-50)`
- **Text On Success**: `var(--color-neutral-50)`
- **Text On Warning**: `var(--color-neutral-900)`
- **Text On Error**: `var(--color-neutral-50)`

#### Border Colors
- **Border Default**: `var(--color-neutral-200)` / `var(--color-neutral-700)`
- **Border Focus**: `var(--color-primary-500)`
- **Border Error**: `var(--color-error-500)`
- **Border Success**: `var(--color-success-500)`

#### State Colors
- **State Hover**: `var(--color-primary-100)` / `var(--color-primary-800)`
- **State Active**: `var(--color-primary-500)`
- **State Focus**: `var(--color-primary-500)` with ring
- **State Disabled**: `var(--color-neutral-300)` / `var(--color-neutral-700)`
- **State Error**: `var(--color-error-500)`
- **State Success**: `var(--color-success-500)`
- **State Warning**: `var(--color-warning-500)`

### Color Usage Guidelines

#### Accessibility
- **Standard Text**: Minimum contrast ratio of 4.5:1
- **Large Text** (18px+ or 14px+ bold): Minimum contrast ratio of 3:1
- **Interactive Elements**: Minimum contrast ratio of 3:1
- **Focus Indicators**: 2px outline with sufficient contrast

#### Theme Modes
- All semantic tokens support both light and dark modes
- Use Figma variable modes to switch between themes
- Test all color combinations in both modes

## Typography System

### Typography Token Structure

Typography tokens combine multiple attributes:
- Font family
- Font size
- Font weight
- Line height
- Letter spacing

### Font Families

#### Primary Font Stack
```css
--font-family-primary: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
```

#### Monospace Font Stack
```css
--font-family-mono: "SF Mono", Monaco, "Cascadia Code", "Roboto Mono", Consolas, "Courier New", monospace;
```

### Type Scale (Primitive Tokens)

#### Font Sizes
- **Font Size XS**: `0.75rem` (12px)
- **Font Size SM**: `0.875rem` (14px)
- **Font Size Base**: `1rem` (16px)
- **Font Size LG**: `1.125rem` (18px)
- **Font Size XL**: `1.25rem` (20px)
- **Font Size 2XL**: `1.5rem` (24px)
- **Font Size 3XL**: `1.875rem` (30px)
- **Font Size 4XL**: `2.25rem` (36px)
- **Font Size 5XL**: `3rem` (48px)
- **Font Size 6XL**: `3.75rem` (60px)

#### Font Weights
- **Font Weight Light**: `300`
- **Font Weight Regular**: `400`
- **Font Weight Medium**: `500`
- **Font Weight Semibold**: `600`
- **Font Weight Bold**: `700`

#### Line Heights
- **Line Height Tight**: `1.25`
- **Line Height Snug**: `1.375`
- **Line Height Normal**: `1.5`
- **Line Height Relaxed**: `1.625`
- **Line Height Loose**: `2`

#### Letter Spacing
- **Letter Spacing Tighter**: `-0.05em`
- **Letter Spacing Tight**: `-0.025em`
- **Letter Spacing Normal**: `0em`
- **Letter Spacing Wide**: `0.025em`
- **Letter Spacing Wider**: `0.05em`
- **Letter Spacing Widest**: `0.1em`

### Semantic Typography Tokens

#### Headings
- **Heading 1 (H1)**:
  - Font Size: `var(--font-size-5xl)` (48px)
  - Font Weight: `var(--font-weight-bold)` (700)
  - Line Height: `var(--line-height-tight)` (1.25)
  - Letter Spacing: `var(--letter-spacing-tight)` (-0.025em)

- **Heading 2 (H2)**:
  - Font Size: `var(--font-size-4xl)` (36px)
  - Font Weight: `var(--font-weight-bold)` (700)
  - Line Height: `var(--line-height-tight)` (1.25)
  - Letter Spacing: `var(--letter-spacing-tight)` (-0.025em)

- **Heading 3 (H3)**:
  - Font Size: `var(--font-size-3xl)` (30px)
  - Font Weight: `var(--font-weight-semibold)` (600)
  - Line Height: `var(--line-height-snug)` (1.375)

- **Heading 4 (H4)**:
  - Font Size: `var(--font-size-2xl)` (24px)
  - Font Weight: `var(--font-weight-semibold)` (600)
  - Line Height: `var(--line-height-snug)` (1.375)

- **Heading 5 (H5)**:
  - Font Size: `var(--font-size-xl)` (20px)
  - Font Weight: `var(--font-weight-semibold)` (600)
  - Line Height: `var(--line-height-normal)` (1.5)

- **Heading 6 (H6)**:
  - Font Size: `var(--font-size-lg)` (18px)
  - Font Weight: `var(--font-weight-semibold)` (600)
  - Line Height: `var(--line-height-normal)` (1.5)

#### Body Text
- **Body Large**:
  - Font Size: `var(--font-size-lg)` (18px)
  - Font Weight: `var(--font-weight-regular)` (400)
  - Line Height: `var(--line-height-relaxed)` (1.625)

- **Body Medium** (Default):
  - Font Size: `var(--font-size-base)` (16px)
  - Font Weight: `var(--font-weight-regular)` (400)
  - Line Height: `var(--line-height-normal)` (1.5)

- **Body Small**:
  - Font Size: `var(--font-size-sm)` (14px)
  - Font Weight: `var(--font-weight-regular)` (400)
  - Line Height: `var(--line-height-normal)` (1.5)

#### Labels & Captions
- **Label Large**:
  - Font Size: `var(--font-size-base)` (16px)
  - Font Weight: `var(--font-weight-medium)` (500)
  - Line Height: `var(--line-height-normal)` (1.5)

- **Label Medium**:
  - Font Size: `var(--font-size-sm)` (14px)
  - Font Weight: `var(--font-weight-medium)` (500)
  - Line Height: `var(--line-height-normal)` (1.5)

- **Label Small**:
  - Font Size: `var(--font-size-xs)` (12px)
  - Font Weight: `var(--font-weight-medium)` (500)
  - Line Height: `var(--line-height-normal)` (1.5)

- **Caption**:
  - Font Size: `var(--font-size-xs)` (12px)
  - Font Weight: `var(--font-weight-regular)` (400)
  - Line Height: `var(--line-height-normal)` (1.5)

### Typography Usage Guidelines

- **Limit Font Weights**: Use maximum 3-4 font weights to reduce complexity
- **Limit Font Families**: Use 1-2 font families maximum
- **Responsive Scaling**: Consider different sizes for mobile vs desktop
- **Text Styles**: Use Figma text styles for headings, body, labels, etc.

## Spacing System

### Spacing Base Unit

**Base Unit**: `4px` (0.25rem)

All spacing values are multiples of the base unit for consistency.

### Primitive Spacing Tokens

- **Spacing 0**: `0px` (0rem)
- **Spacing 1**: `4px` (0.25rem)
- **Spacing 2**: `8px` (0.5rem)
- **Spacing 3**: `12px` (0.75rem)
- **Spacing 4**: `16px` (1rem)
- **Spacing 5**: `20px` (1.25rem)
- **Spacing 6**: `24px` (1.5rem)
- **Spacing 8**: `32px` (2rem)
- **Spacing 10**: `40px` (2.5rem)
- **Spacing 12**: `48px` (3rem)
- **Spacing 16**: `64px` (4rem)
- **Spacing 20**: `80px` (5rem)
- **Spacing 24**: `96px` (6rem)

### Semantic Spacing Tokens

#### Padding
- **Padding XS**: `var(--spacing-1)` (4px)
- **Padding SM**: `var(--spacing-2)` (8px)
- **Padding MD**: `var(--spacing-4)` (16px)
- **Padding LG**: `var(--spacing-6)` (24px)
- **Padding XL**: `var(--spacing-8)` (32px)

#### Margin
- **Margin XS**: `var(--spacing-1)` (4px)
- **Margin SM**: `var(--spacing-2)` (8px)
- **Margin MD**: `var(--spacing-4)` (16px)
- **Margin LG**: `var(--spacing-6)` (24px)
- **Margin XL**: `var(--spacing-8)` (32px)
- **Margin 2XL**: `var(--spacing-12)` (48px)

#### Gap (for flex/grid layouts)
- **Gap XS**: `var(--spacing-1)` (4px)
- **Gap SM**: `var(--spacing-2)` (8px)
- **Gap MD**: `var(--spacing-4)` (16px)
- **Gap LG**: `var(--spacing-6)` (24px)
- **Gap XL**: `var(--spacing-8)` (32px)

### Spacing Usage Guidelines

- **Consistency**: Use spacing tokens for all padding, margins, and gaps
- **Vertical Rhythm**: Maintain consistent spacing between sections
- **Auto Layout**: Use spacing tokens in Figma auto-layout gaps
- **Responsive**: Adjust spacing for different breakpoints when needed

## Border Radius

### Primitive Border Radius Tokens

- **Radius None**: `0px`
- **Radius SM**: `4px` (0.25rem)
- **Radius MD**: `8px` (0.5rem)
- **Radius LG**: `12px` (0.75rem)
- **Radius XL**: `16px` (1rem)
- **Radius 2XL**: `24px` (1.5rem)
- **Radius Full**: `9999px` (for circular elements)

### Semantic Border Radius Tokens

- **Radius Button**: `var(--radius-md)` (8px)
- **Radius Input**: `var(--radius-md)` (8px)
- **Radius Card**: `var(--radius-lg)` (12px)
- **Radius Modal**: `var(--radius-xl)` (16px)
- **Radius Badge**: `var(--radius-full)` (circular)

## Shadows & Elevation

### Primitive Shadow Tokens

- **Shadow SM**: `0 1px 2px 0 rgba(0, 0, 0, 0.05)`
- **Shadow MD**: `0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06)`
- **Shadow LG**: `0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05)`
- **Shadow XL**: `0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04)`
- **Shadow 2XL**: `0 25px 50px -12px rgba(0, 0, 0, 0.25)`
- **Shadow Inner**: `inset 0 2px 4px 0 rgba(0, 0, 0, 0.06)`

### Semantic Elevation Tokens

- **Elevation 0**: `none` (flat)
- **Elevation 1**: `var(--shadow-sm)` (cards, inputs)
- **Elevation 2**: `var(--shadow-md)` (dropdowns, popovers)
- **Elevation 3**: `var(--shadow-lg)` (modals, dialogs)
- **Elevation 4**: `var(--shadow-xl)` (tooltips, floating elements)
- **Elevation 5**: `var(--shadow-2xl)` (overlays, backdrops)

## Layout & Grid

### Container Widths

- **Container XS**: `320px` (Mobile)
- **Container SM**: `640px` (Tablet)
- **Container MD**: `768px` (Tablet Landscape)
- **Container LG**: `1024px` (Desktop)
- **Container XL**: `1280px` (Large Desktop)
- **Container 2XL**: `1536px` (Extra Large Desktop)

### Breakpoints

- **XS**: `< 640px` (Mobile)
- **SM**: `≥ 640px` (Tablet)
- **MD**: `≥ 768px` (Tablet Landscape)
- **LG**: `≥ 1024px` (Desktop)
- **XL**: `≥ 1280px` (Large Desktop)
- **2XL**: `≥ 1536px` (Extra Large Desktop)

### Grid System

- **Columns**: 12-column grid system
- **Gutter Width**: `var(--spacing-4)` (16px)
- **Max Container Width**: `var(--container-xl)` (1280px)

## Transitions & Animations

### Duration Tokens

- **Duration Fast**: `150ms`
- **Duration Base**: `250ms`
- **Duration Slow**: `350ms`
- **Duration Slower**: `500ms`

### Easing Functions

- **Ease In**: `cubic-bezier(0.4, 0, 1, 1)`
- **Ease Out**: `cubic-bezier(0, 0, 0.2, 1)`
- **Ease In Out**: `cubic-bezier(0.4, 0, 0.2, 1)`
- **Ease Linear**: `linear`

### Semantic Transition Tokens

- **Transition Fast**: `var(--duration-fast) var(--ease-out)`
- **Transition Base**: `var(--duration-base) var(--ease-in-out)`
- **Transition Slow**: `var(--duration-slow) var(--ease-in-out)`

## Component Tokens

### Button Tokens

#### Primary Button
- **Background Default**: `var(--color-primary-500)`
- **Background Hover**: `var(--color-primary-600)`
- **Background Active**: `var(--color-primary-700)`
- **Background Disabled**: `var(--color-neutral-300)`
- **Text Color**: `var(--color-text-on-primary)`
- **Border Radius**: `var(--radius-button)`
- **Padding**: `var(--spacing-2) var(--spacing-4)`

#### Secondary Button
- **Background Default**: `var(--color-neutral-100)`
- **Background Hover**: `var(--color-neutral-200)`
- **Text Color**: `var(--color-text-primary)`
- **Border**: `1px solid var(--color-border-default)`

### Input Tokens

- **Background**: `var(--color-background-primary)`
- **Border**: `1px solid var(--color-border-default)`
- **Border Focus**: `2px solid var(--color-border-focus)`
- **Border Error**: `1px solid var(--color-border-error)`
- **Border Radius**: `var(--radius-input)`
- **Padding**: `var(--spacing-2) var(--spacing-3)`
- **Height**: `40px`

### Card Tokens

- **Background**: `var(--color-background-primary)`
- **Border**: `1px solid var(--color-border-default)`
- **Border Radius**: `var(--radius-card)`
- **Padding**: `var(--spacing-6)`
- **Shadow**: `var(--elevation-1)`

## CSS Implementation

### Complete CSS Variables Structure

```css
:root {
  /* Color Primitives - Primary */
  --color-primary-50: #f0f9ff;
  --color-primary-100: #e0f2fe;
  --color-primary-500: #0ea5e9;
  --color-primary-900: #0c4a6e;
  
  /* Color Primitives - Neutral */
  --color-neutral-50: #fafafa;
  --color-neutral-500: #737373;
  --color-neutral-900: #171717;
  
  /* Semantic Colors - Background */
  --color-background-primary: var(--color-neutral-50);
  --color-background-secondary: var(--color-neutral-100);
  
  /* Semantic Colors - Text */
  --color-text-primary: var(--color-neutral-900);
  --color-text-secondary: var(--color-neutral-700);
  
  /* Typography Primitives */
  --font-family-primary: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --font-size-base: 1rem;
  --font-size-lg: 1.125rem;
  --font-weight-regular: 400;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;
  --line-height-normal: 1.5;
  
  /* Spacing Primitives */
  --spacing-1: 4px;
  --spacing-2: 8px;
  --spacing-4: 16px;
  --spacing-6: 24px;
  
  /* Border Radius */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  
  /* Shadows */
  --shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
  
  /* Transitions */
  --duration-fast: 150ms;
  --duration-base: 250ms;
  --ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
}

/* Dark Mode */
[data-theme="dark"] {
  --color-background-primary: var(--color-neutral-900);
  --color-text-primary: var(--color-neutral-50);
  /* ... other dark mode overrides */
}
```

## Figma File Organization

### Recommended Structure

```
📁 Design System
 ├── 🎨 0 – Design Tokens
 │     ├── Colors
 │     │   ├── Primitives (Base colors)
 │     │   ├── Semantic (Background, Text, Border)
 │     │   └── Component (Button, Input, etc.)
 │     ├── Typography
 │     │   ├── Text Styles (H1-H6, Body, Labels)
 │     │   └── Typography Tokens (Size, Weight, Line Height)
 │     ├── Spacing
 │     │   └── Spacing Scale (4px base unit)
 │     ├── Border Radius
 │     │   └── Radius Tokens
 │     └── Shadows
 │         └── Elevation Tokens
 ├── ⚛️ 1 – Atoms
 │     ├── Buttons
 │     ├── Inputs
 │     ├── Icons
 │     └── Badges
 ├── 🧩 2 – Molecules
 │     ├── Form Fields
 │     ├── Cards
 │     └── Navigation Items
 ├── 🏗️ 3 – Organisms
 │     ├── Header
 │     ├── Footer
 │     ├── Sidebar
 │     └── Forms
 └── 📐 4 – Templates / Screens
       ├── Dashboard
       ├── Login
       └── Settings
```

## Usage Guidelines

### Do's

1. ✅ **Always use tokens**: Never hardcode values, always reference tokens
2. ✅ **Use semantic tokens**: Prefer semantic tokens over primitives when available
3. ✅ **Maintain consistency**: Use the same tokens for similar purposes
4. ✅ **Test accessibility**: Verify color contrast ratios meet WCAG standards
5. ✅ **Document usage**: Document when and how to use each token
6. ✅ **Version control**: Track changes to tokens over time

### Don'ts

1. ❌ **Don't hardcode values**: Avoid using raw pixel/color values
2. ❌ **Don't mix token types**: Don't use primitives when semantic tokens exist
3. ❌ **Don't create new tokens**: Use existing tokens before creating new ones
4. ❌ **Don't skip documentation**: Always document token usage and purpose
5. ❌ **Don't ignore themes**: Ensure tokens work in all theme modes

## Best Practices

1. **Token Naming**: Use clear, descriptive names that indicate purpose
2. **Token Hierarchy**: Follow primitive → semantic → component hierarchy
3. **Responsive Design**: Consider different token values for different breakpoints
4. **Theme Support**: Design tokens to work across all theme modes
5. **Accessibility**: Ensure all color combinations meet contrast requirements
6. **Performance**: Limit the number of tokens to essential values
7. **Documentation**: Maintain clear documentation for all tokens
8. **Testing**: Test tokens across different platforms and devices

## Version

**Based On**: Figma Style Guidelines - Community Design System  
**Last Updated**: January 2025  
**Version**: 3.0  
**Figma File**: [Style Guidelines - Community](https://www.figma.com/design/7G0X5C3IfqImmKIwawzjPB/Style-Guidelines--Community-?node-id=24-32)
