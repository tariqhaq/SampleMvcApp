# Brand Guidelines

## Overview
This document outlines the brand guidelines for SampleMvcApp, including colors, typography, spacing, components, and design principles.

## Color Palette

### Primary Colors
- **Primary**: `#6366f1` (Indigo)
- **Primary Dark**: `#4f46e5`
- **Primary Light**: `#818cf8`

### Secondary Colors
- **Secondary**: `#64748b` (Slate Gray)
- **Accent**: `#10b981` (Green)
- **Success**: `#22c55e`
- **Danger**: `#ef4444` (Red)
- **Warning**: `#f59e0b` (Amber)
- **Info**: `#06b6d4` (Cyan)
- **Purple**: `#8b5cf6`

### Neutral Colors
- **White**: `#ffffff`
- **Gray 50**: `#f8fafc`
- **Gray 100**: `#f1f5f9`
- **Gray 200**: `#e2e8f0`
- **Gray 300**: `#cbd5e1`
- **Gray 400**: `#94a3b8`
- **Gray 500**: `#64748b`
- **Gray 600**: `#475569`
- **Gray 700**: `#334155`
- **Gray 800**: `#1e293b`
- **Gray 900**: `#0f172a`

## Typography

### Font Families
- **Primary Font**: `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`
- **Heading Font**: Same as primary (system font stack)

### Font Sizes
- **H1**: `2.25rem` (36px) - Font weight: 700
- **H2**: `1.875rem` (30px) - Font weight: 600
- **H3**: `1.5rem` (24px) - Font weight: 600
- **H4**: `1.25rem` (20px) - Font weight: 600
- **Body**: `1rem` (16px) - Line height: 1.6
- **Small**: `0.875rem` (14px)
- **Extra Small**: `0.75rem` (12px)

### Font Weights
- **Light**: 300
- **Regular**: 400
- **Medium**: 500
- **Semibold**: 600
- **Bold**: 700

## Spacing Scale

The spacing system uses a consistent scale based on rem units:

- **XS**: `0.25rem` (4px)
- **SM**: `0.5rem` (8px)
- **MD**: `1rem` (16px)
- **LG**: `1.5rem` (24px)
- **XL**: `2rem` (32px)
- **2XL**: `3rem` (48px)

## Border Radius

- **Small**: `0.25rem` (4px)
- **Medium**: `0.5rem` (8px)
- **Large**: `0.75rem` (12px)
- **Extra Large**: `1rem` (16px)

## Shadows

- **Small**: `0 1px 2px 0 rgba(0, 0, 0, 0.05)`
- **Medium**: `0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06)`
- **Large**: `0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05)`
- **Extra Large**: `0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04)`

## Transitions

- **Fast**: `150ms ease-in-out`
- **Base**: `250ms ease-in-out`
- **Slow**: `350ms ease-in-out`

## Components

### Dashboard Layout
- **Sidebar Width**: `280px`
- **Header Height**: `80px`
- **Background**: Light gray (`#f8fafc`)

### Cards
- **Border Radius**: `0.75rem` (12px)
- **Padding**: `1.5rem` (24px)
- **Border**: `1px solid #e2e8f0`
- **Shadow**: Small shadow with hover effect

### Buttons
- **Border Radius**: `0.5rem` (8px)
- **Padding**: `0.5rem 1.5rem`
- **Font Weight**: 500
- **Transition**: All properties with base transition

### Forms
- **Input Border Radius**: `0.5rem` (8px)
- **Input Padding**: `0.5rem 1rem`
- **Focus Border**: Primary color with shadow

## Design Principles

1. **Consistency**: Use the defined spacing, colors, and typography scales consistently across all components.

2. **Accessibility**: Ensure sufficient color contrast ratios (WCAG AA minimum).

3. **Responsiveness**: Design mobile-first with breakpoints at:
   - Mobile: `< 768px`
   - Tablet: `768px - 1199px`
   - Desktop: `≥ 1200px`

4. **Visual Hierarchy**: Use font sizes, weights, and colors to establish clear information hierarchy.

5. **Whitespace**: Utilize spacing scale to create breathing room and improve readability.

## Usage in CSS

All brand values are available as CSS custom properties (variables) in `wwwroot/css/site.css`:

```css
:root {
  --brand-primary: #6366f1;
  --brand-primary-dark: #4f46e5;
  --brand-primary-light: #818cf8;
  /* ... and more */
}
```

Use these variables in your CSS for consistency:

```css
.my-component {
  color: var(--brand-primary);
  padding: var(--spacing-md);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-md);
}
```

## Icon System

- Use SVG icons for consistency
- Standard icon size: `20px × 20px`
- Stroke width: `2px`
- Color: Inherit from parent or use brand colors

## Status Colors

- **Success**: Green (`#22c55e`) - For positive actions and success states
- **Warning**: Amber (`#f59e0b`) - For warnings and caution
- **Danger**: Red (`#ef4444`) - For errors and destructive actions
- **Info**: Cyan (`#06b6d4`) - For informational messages

## Best Practices

1. Always use CSS variables instead of hardcoded values
2. Follow the spacing scale for consistent margins and padding
3. Use semantic color names (primary, success, danger) rather than specific colors
4. Maintain consistent border radius across similar components
5. Apply transitions to interactive elements for smooth user experience
6. Test color contrast for accessibility compliance

## Version

**Last Updated**: January 2025
**Version**: 1.0
