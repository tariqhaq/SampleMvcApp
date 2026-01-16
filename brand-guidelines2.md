# Brand Guidelines - Bracket Theme

## Overview
This document outlines the brand guidelines based on the **Bracket Responsive Bootstrap 3 Admin Template** theme. The Bracket theme features a modern, flat design with a dark sidebar navigation and clean, professional interface optimized for admin dashboards.

## Design Philosophy

### Core Principles
- **Flat Design**: Minimal use of gradients, emphasis on clean flat color blocks
- **Modern Interface**: Simple, clean visuals that prioritize usability
- **Responsive First**: Fully responsive layout optimized for phones, tablets, and desktops
- **Retina Ready**: High-quality images and icons for high-DPI displays
- **Bootstrap Based**: Built on Bootstrap 3 framework with jQuery plugins

## Color Palette

### Primary Theme Colors

#### Header & Navigation
- **Header Background**: `#2f4050` (Dark Slate Gray)
- **Header Text/Logo**: `#ffffff` (White)
- **Header Border**: `#293846` (Darker Slate)

#### Sidebar
- **Sidebar Background**: `#293846` (Dark Slate)
- **Sidebar Text (Normal)**: `#a7b1c2` (Light Gray-Blue)
- **Sidebar Text (Active/Hover)**: `#ffffff` (White)
- **Sidebar Icons**: `#c8cccf` (Light Gray)
- **Sidebar Active/Hover Background**: `#1ab394` (Mint/Sea Green)
- **Sidebar Divider**: `#e7eaec` (Very Light Gray)

#### Content Area
- **Background**: `#f3f3f4` (Light Gray)
- **Content Background**: `#ffffff` (White)
- **Border/Divider**: `#e7eaec` (Light Gray)

### Accent Colors
- **Primary Accent**: `#1ab394` (Mint/Sea Green) - Used for active states, buttons, links
- **Success**: `#1ab394` (Mint Green)
- **Info**: `#1c84c6` (Blue)
- **Warning**: `#f8ac59` (Orange)
- **Danger**: `#ed5565` (Red/Pink)
- **Secondary**: `#6c757d` (Gray)

### Text Colors
- **Primary Text**: `#676a6c` (Dark Gray)
- **Secondary Text**: `#a7b1c2` (Light Gray-Blue)
- **Muted Text**: `#999999` (Medium Gray)
- **Link Color**: `#1ab394` (Mint Green)
- **Link Hover**: `#18a689` (Darker Mint)

### Neutral Colors
- **White**: `#ffffff`
- **Light Gray 1**: `#f3f3f4`
- **Light Gray 2**: `#e7eaec`
- **Medium Gray**: `#a7b1c2`
- **Dark Gray 1**: `#676a6c`
- **Dark Gray 2**: `#293846`
- **Dark Gray 3**: `#2f4050`

## Typography

### Font Families
- **Primary Font**: `"Helvetica Neue", Helvetica, Arial, sans-serif`
- **Monospace Font**: `Monaco, Menlo, "Ubuntu Mono", Consolas, "source-code-pro", monospace`

### Font Sizes (Bootstrap 3 Scale)
- **H1**: `36px` (2.25rem) - Font weight: 300 (Light)
- **H2**: `30px` (1.875rem) - Font weight: 300 (Light)
- **H3**: `24px` (1.5rem) - Font weight: 400 (Normal)
- **H4**: `18px` (1.125rem) - Font weight: 400 (Normal)
- **H5**: `14px` (0.875rem) - Font weight: 400 (Normal)
- **H6**: `12px` (0.75rem) - Font weight: 400 (Normal)
- **Body**: `14px` (0.875rem) - Line height: 1.42857
- **Small**: `12px` (0.75rem)
- **Extra Small**: `11px` (0.6875rem)

### Font Weights
- **Light**: 300
- **Normal**: 400
- **Medium**: 500
- **Semibold**: 600
- **Bold**: 700

### Line Heights
- **Tight**: 1.2
- **Normal**: 1.42857
- **Relaxed**: 1.6

## Layout Specifications

### Sidebar
- **Width**: `220px` (Desktop)
- **Collapsed Width**: `60px` (Mobile/Collapsed state)
- **Background**: `#293846`
- **Position**: Fixed left
- **Z-index**: 1000
- **Transition**: Smooth slide animation (250ms)

### Header/Navbar
- **Height**: `60px`
- **Background**: `#2f4050`
- **Position**: Fixed top
- **Z-index**: 999
- **Padding**: `0 20px`

### Content Area
- **Padding**: `20px` (Desktop), `15px` (Tablet), `10px` (Mobile)
- **Margin Top**: `60px` (to account for fixed header)
- **Margin Left**: `220px` (Desktop, when sidebar is open)
- **Background**: `#f3f3f4`

### Container
- **Max Width**: `1200px` (with padding)
- **Padding**: `15px`

## Spacing Scale

Based on Bootstrap 3 grid system:
- **XS**: `5px` (0.3125rem)
- **SM**: `10px` (0.625rem)
- **MD**: `15px` (0.9375rem)
- **LG**: `20px` (1.25rem)
- **XL**: `30px` (1.875rem)
- **2XL**: `40px` (2.5rem)

## Border Radius

- **None**: `0` (for panels, cards)
- **Small**: `3px` (0.1875rem)
- **Medium**: `4px` (0.25rem)
- **Large**: `6px` (0.375rem)
- **Round**: `50%` (for circular elements)

## Shadows

- **None**: `none` (flat design principle)
- **Subtle**: `0 1px 3px rgba(0, 0, 0, 0.12), 0 1px 2px rgba(0, 0, 0, 0.24)`
- **Medium**: `0 3px 6px rgba(0, 0, 0, 0.16), 0 3px 6px rgba(0, 0, 0, 0.23)`
- **Large**: `0 10px 20px rgba(0, 0, 0, 0.19), 0 6px 6px rgba(0, 0, 0, 0.23)`

## Components

### Panels/Cards
- **Background**: `#ffffff`
- **Border**: `1px solid #e7eaec`
- **Border Radius**: `0` (square corners, flat design)
- **Padding**: `15px`
- **Margin Bottom**: `20px`
- **Shadow**: Subtle shadow

### Buttons
- **Primary Button**: 
  - Background: `#1ab394`
  - Text: `#ffffff`
  - Border: `none`
  - Border Radius: `3px`
  - Padding: `6px 12px`
  - Font Size: `14px`
  - Font Weight: `400`

- **Default Button**:
  - Background: `#ffffff`
  - Text: `#676a6c`
  - Border: `1px solid #e7eaec`
  - Border Radius: `3px`

- **Success Button**: `#1ab394`
- **Info Button**: `#1c84c6`
- **Warning Button**: `#f8ac59`
- **Danger Button**: `#ed5565`

### Forms
- **Input Background**: `#ffffff`
- **Input Border**: `1px solid #e7eaec`
- **Input Border Radius**: `3px`
- **Input Padding**: `6px 12px`
- **Input Height**: `34px`
- **Focus Border**: `1px solid #1ab394`
- **Focus Shadow**: `inset 0 1px 1px rgba(0,0,0,.075), 0 0 8px rgba(26, 179, 148, 0.6)`

### Tables
- **Background**: `#ffffff`
- **Border**: `1px solid #e7eaec`
- **Header Background**: `#f3f3f4`
- **Header Text**: `#676a6c`
- **Row Hover**: `#f9f9f9`
- **Cell Padding**: `8px`

### Navigation
- **Sidebar Link Padding**: `14px 20px`
- **Sidebar Link Height**: `48px`
- **Active Indicator**: Left border `3px solid #1ab394`
- **Icon Size**: `18px`
- **Icon Margin Right**: `10px`

### Badges & Labels
- **Badge Background**: `#1ab394`
- **Badge Text**: `#ffffff`
- **Badge Border Radius**: `10px`
- **Badge Padding**: `3px 8px`
- **Font Size**: `11px`

### Alerts
- **Success Alert**: Background `#d4edda`, Border `#c3e6cb`, Text `#155724`
- **Info Alert**: Background `#d1ecf1`, Border `#bee5eb`, Text `#0c5460`
- **Warning Alert**: Background `#fff3cd`, Border `#ffeaa7`, Text `#856404`
- **Danger Alert**: Background `#f8d7da`, Border `#f5c6cb`, Text `#721c24`

## Icons

### Icon Library
- **Primary**: Font Awesome 4.x (or later versions)
- **Standard Size**: `18px × 18px`
- **Large Size**: `24px × 24px`
- **Color**: Inherit from parent or use `#c8cccf` for sidebar icons

### Icon Usage
- Sidebar navigation icons
- Button icons
- Status indicators
- Action icons in tables

## Responsive Breakpoints

Based on Bootstrap 3:
- **Extra Small (XS)**: `< 768px` (Phones)
- **Small (SM)**: `≥ 768px` (Tablets)
- **Medium (MD)**: `≥ 992px` (Desktops)
- **Large (LG)**: `≥ 1200px` (Large Desktops)

### Mobile Behavior
- Sidebar collapses to hamburger menu
- Header remains fixed
- Content area takes full width
- Touch-friendly button sizes (minimum 44px)

## Transitions & Animations

- **Fast**: `150ms ease-in-out`
- **Base**: `250ms ease-in-out`
- **Slow**: `350ms ease-in-out`

### Common Animations
- Sidebar slide: `250ms ease-in-out`
- Dropdown menu: `200ms ease-in-out`
- Modal fade: `300ms ease-in-out`
- Tooltip fade: `150ms ease-in-out`

## Grid System

Based on Bootstrap 3 12-column grid:
- **Container Max Width**: `1170px` (Large), `970px` (Medium), `750px` (Small)
- **Gutter Width**: `30px` (15px on each side)
- **Column Count**: 12 columns

## Design Patterns

### Dashboard Layout
1. Fixed header at top (`#2f4050`)
2. Fixed sidebar on left (`#293846`)
3. Main content area with padding
4. Panels/cards for content sections
5. Consistent spacing between elements

### Data Tables
- Striped rows for readability
- Hover effects on rows
- Sortable columns
- Pagination at bottom
- Search/filter functionality

### Forms
- Horizontal form layout (label left, input right)
- Inline validation messages
- Required field indicators
- Grouped related fields

### Modals
- Dark overlay background
- Centered modal dialog
- Close button in top right
- Footer with action buttons

## Status Colors

- **Success**: `#1ab394` (Mint Green) - Positive actions, success states
- **Info**: `#1c84c6` (Blue) - Informational messages
- **Warning**: `#f8ac59` (Orange) - Warnings and cautions
- **Danger**: `#ed5565` (Red/Pink) - Errors and destructive actions

## Best Practices

1. **Consistency**: Use the defined color palette consistently across all components
2. **Flat Design**: Avoid gradients, use solid colors
3. **Spacing**: Follow the spacing scale for margins and padding
4. **Typography**: Use the defined font sizes and weights
5. **Responsive**: Design mobile-first, test on all breakpoints
6. **Accessibility**: Ensure sufficient color contrast (WCAG AA minimum)
7. **Icons**: Use Font Awesome icons consistently
8. **Shadows**: Use subtle shadows sparingly, maintain flat design aesthetic

## CSS Implementation

### Recommended CSS Variables

```css
:root {
  /* Header & Navigation */
  --bracket-header-bg: #2f4050;
  --bracket-header-text: #ffffff;
  --bracket-header-border: #293846;
  
  /* Sidebar */
  --bracket-sidebar-bg: #293846;
  --bracket-sidebar-text: #a7b1c2;
  --bracket-sidebar-text-active: #ffffff;
  --bracket-sidebar-icon: #c8cccf;
  --bracket-sidebar-active: #1ab394;
  --bracket-sidebar-divider: #e7eaec;
  
  /* Content */
  --bracket-content-bg: #f3f3f4;
  --bracket-panel-bg: #ffffff;
  --bracket-border: #e7eaec;
  
  /* Accent Colors */
  --bracket-primary: #1ab394;
  --bracket-success: #1ab394;
  --bracket-info: #1c84c6;
  --bracket-warning: #f8ac59;
  --bracket-danger: #ed5565;
  
  /* Text Colors */
  --bracket-text-primary: #676a6c;
  --bracket-text-secondary: #a7b1c2;
  --bracket-text-muted: #999999;
  
  /* Spacing */
  --bracket-spacing-xs: 5px;
  --bracket-spacing-sm: 10px;
  --bracket-spacing-md: 15px;
  --bracket-spacing-lg: 20px;
  --bracket-spacing-xl: 30px;
  
  /* Layout */
  --bracket-sidebar-width: 220px;
  --bracket-header-height: 60px;
}
```

## Version

**Theme**: Bracket Responsive Bootstrap 3 Admin Template  
**Last Updated**: January 2025  
**Version**: 2.0  
**Based On**: ThemeForest Item #6894362
