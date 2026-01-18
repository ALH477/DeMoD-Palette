# DeMoD Design System

## Brand Identity & Philosophy

### Core Manifesto

**DeMoD** (Decentralized Modern Design) is the anti-corporate aesthetic. Where modern tech interfaces choose safety, we choose energy. Where they choose blue, we choose turquoise. Where they choose gray, we choose black. Where they choose pastels, we choose neon.

This is the aesthetic of:
- CRT phosphor glow at 2AM
- Arcade cabinets in dark rooms
- Terminal cursors blinking in the void
- Oscilloscope traces dancing
- Synthwave sunsets rendered in scanlines

### Design Principles

1. **Darkness First** — True black backgrounds, not gray. Let the colors breathe.
2. **Neon Accents** — Colors should feel electric, not muted.
3. **White Typography** — Maximum contrast, maximum clarity.
4. **Abstract Over Literal** — Violet over pink. Geometry over illustration.
5. **Function Reveals Form** — UI elements are invisible until needed, then they glow.

---

## Color Palette

### Primary Colors

| Name | Hex | RGB | Usage |
|------|-----|-----|-------|
| **Void** | `#080810` | `8, 8, 16` | Primary background |
| **Deep Space** | `#0C0C14` | `12, 12, 20` | Alternate background |
| **Surface** | `#101018` | `16, 16, 24` | Cards, panels |
| **Elevated** | `#161620` | `22, 22, 32` | Raised surfaces |
| **Overlay** | `#1C1C28` | `28, 28, 40` | Modals, dropdowns |

### Accent Colors

| Name | Hex | RGB | Usage |
|------|-----|-----|-------|
| **Electric Turquoise** | `#00F5D4` | `0, 245, 212` | Primary accent, links, focus |
| **Turquoise Dim** | `#00E5C7` | `0, 229, 199` | Secondary accent |
| **Turquoise Muted** | `#00B89F` | `0, 184, 159` | Disabled accent states |
| **Electric Violet** | `#8B5CF6` | `139, 92, 246` | Secondary accent, gradients |
| **Soft Violet** | `#A78BFA` | `167, 139, 250` | Visited links, tertiary |

### Text Colors

| Name | Hex | RGB | Usage |
|------|-----|-----|-------|
| **White** | `#FFFFFF` | `255, 255, 255` | Primary text, headings |
| **Soft White** | `#E0E0E0` | `224, 224, 224` | Body text |
| **Gray** | `#808080` | `128, 128, 128` | Disabled, placeholder |
| **Dark** | `#080810` | `8, 8, 16` | Text on accent backgrounds |

### Semantic Colors

| Name | Hex | RGB | Usage |
|------|-----|-----|-------|
| **Electric Green** | `#39FF14` | `57, 255, 20` | Success, positive |
| **Banana Yellow** | `#FFE814` | `255, 232, 20` | Warning, caution |
| **Coral Red** | `#FF3B5C` | `255, 59, 92` | Error, destructive |
| **Amber** | `#FF9500` | `255, 149, 0` | Attention, notifications |

### Border Colors

| Name | Hex | RGB | Usage |
|------|-----|-----|-------|
| **Border Default** | `#252530` | `37, 37, 48` | Inactive borders |
| **Border Hover** | `#8B5CF6` | `139, 92, 246` | Hovered elements |
| **Border Focus** | `#00F5D4` | `0, 245, 212` | Focused elements |

---

## Gradients

### Primary Gradient (DeMoD Signature)

```css
background: linear-gradient(135deg, #00F5D4 0%, #8B5CF6 100%);
```

- **Angle:** 135° (diagonal, top-left to bottom-right)
- **Start:** Electric Turquoise `#00F5D4`
- **End:** Electric Violet `#8B5CF6`

**Usage:** Active states, selected items, primary buttons, progress bars, switches

### Accent Variations

| Name | CSS | Usage |
|------|-----|-------|
| **Turquoise Glow** | `linear-gradient(135deg, #00F5D4 0%, #00E5C7 100%)` | Subtle accent |
| **Violet Glow** | `linear-gradient(135deg, #8B5CF6 0%, #A78BFA 100%)` | Secondary accent |
| **Success** | `linear-gradient(135deg, #39FF14 0%, #00F5D4 100%)` | Success states |
| **Warning** | `linear-gradient(135deg, #FFE814 0%, #FF9500 100%)` | Warning states |
| **Danger** | `linear-gradient(135deg, #FF3B5C 0%, #8B5CF6 100%)` | Destructive actions |

### Background Gradient (Subtle)

```css
background: linear-gradient(180deg, #080810 0%, #101018 100%);
```

Used for: Window backgrounds, panel backgrounds

---

## Typography

### Font Stack

```css
/* Primary - UI, Body */
font-family: "Inter", "SF Pro Display", -apple-system, BlinkMacSystemFont, sans-serif;

/* Monospace - Code, Terminal, Data */
font-family: "JetBrains Mono", "Fira Code", "SF Mono", monospace;

/* Icons */
font-family: "JetBrainsMono Nerd Font", "Symbols Nerd Font";
```

### Type Scale

| Name | Size | Weight | Line Height | Usage |
|------|------|--------|-------------|-------|
| **Display** | 48px | 700 | 1.1 | Hero sections |
| **H1** | 32px | 700 | 1.2 | Page titles |
| **H2** | 24px | 600 | 1.25 | Section headers |
| **H3** | 18px | 600 | 1.3 | Subsections |
| **Body Large** | 16px | 400 | 1.5 | Primary content |
| **Body** | 14px | 400 | 1.5 | Default text |
| **Body Small** | 12px | 400 | 1.4 | Captions, labels |
| **Mono** | 13px | 400 | 1.5 | Code, data |
| **Mono Small** | 11px | 400 | 1.4 | Terminal, logs |

### Text Styling

- **Links:** Electric Turquoise `#00F5D4`, no underline, underline on hover
- **Visited Links:** Soft Violet `#A78BFA`
- **Selection:** Turquoise background `#00F5D4`, dark text `#080810`
- **Code Inline:** Surface background `#101018`, Soft White text

---

## Spacing & Layout

### Spacing Scale

| Token | Value | Usage |
|-------|-------|-------|
| `--space-1` | 4px | Tight spacing, icon gaps |
| `--space-2` | 8px | Compact elements |
| `--space-3` | 12px | Default padding |
| `--space-4` | 16px | Card padding |
| `--space-5` | 24px | Section spacing |
| `--space-6` | 32px | Large gaps |
| `--space-7` | 48px | Page sections |
| `--space-8` | 64px | Major divisions |

### Border Radius

| Token | Value | Usage |
|-------|-------|-------|
| `--radius-sm` | 4px | Small buttons, tags |
| `--radius-md` | 8px | Inputs, small cards |
| `--radius-lg` | 12px | Cards, panels |
| `--radius-xl` | 16px | Modals, large panels |
| `--radius-2xl` | 20px | Hero elements |
| `--radius-full` | 9999px | Pills, avatars |

### Shadows

```css
/* Subtle elevation */
--shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.3);

/* Cards, panels */
--shadow-md: 0 4px 16px rgba(0, 0, 0, 0.4);

/* Modals, dropdowns */
--shadow-lg: 0 8px 32px rgba(0, 0, 0, 0.5);

/* Accent glow (on turquoise elements) */
--shadow-glow-turquoise: 0 0 20px rgba(0, 245, 212, 0.3);

/* Accent glow (on violet elements) */
--shadow-glow-violet: 0 0 20px rgba(139, 92, 246, 0.3);
```

---

## Component Specifications

### Buttons

#### Primary Button
```
Background: gradient(135deg, #00F5D4, #8B5CF6)
Text: #080810 (dark)
Border: none
Radius: 12px
Padding: 12px 24px
Shadow: 0 4px 12px rgba(0, 245, 212, 0.3)

Hover:
  Background: gradient(135deg, #00E5C7, #7C4DE8)
  Shadow: 0 6px 20px rgba(0, 245, 212, 0.4)
  Transform: translateY(-1px)

Active:
  Transform: translateY(0)
  Shadow: 0 2px 8px rgba(0, 245, 212, 0.3)
```

#### Secondary Button
```
Background: transparent
Text: #00F5D4
Border: 2px solid #00F5D4
Radius: 12px

Hover:
  Background: rgba(0, 245, 212, 0.1)
  Border: 2px solid #00E5C7
```

#### Ghost Button
```
Background: transparent
Text: #E0E0E0
Border: none

Hover:
  Background: rgba(255, 255, 255, 0.05)
  Text: #FFFFFF
```

#### Destructive Button
```
Background: #FF3B5C
Text: #FFFFFF
Border: none

Hover:
  Background: #E62E4D
  Shadow: 0 4px 12px rgba(255, 59, 92, 0.3)
```

### Inputs

#### Text Input
```
Background: #0C0C14
Text: #FFFFFF
Placeholder: #808080
Border: 2px solid #252530
Radius: 12px
Padding: 12px 16px

Focus:
  Border: 2px solid #00F5D4
  Shadow: 0 0 0 3px rgba(0, 245, 212, 0.15)

Error:
  Border: 2px solid #FF3B5C
  Shadow: 0 0 0 3px rgba(255, 59, 92, 0.15)
```

#### Checkbox / Radio (Checked)
```
Background: gradient(135deg, #00F5D4, #8B5CF6)
Check Mark: #080810
Border: none
```

#### Switch (On)
```
Track: gradient(135deg, #00F5D4, #8B5CF6)
Thumb: #FFFFFF
```

#### Slider
```
Track: #252530
Fill: gradient(135deg, #00F5D4, #8B5CF6)
Thumb: #FFFFFF
```

### Cards

```
Background: #101018
Border: 1px solid #252530
Radius: 16px
Padding: 20px
Shadow: 0 4px 16px rgba(0, 0, 0, 0.4)

Hover (interactive):
  Border: 1px solid #8B5CF6
  Shadow: 0 6px 24px rgba(0, 0, 0, 0.5)
```

### Modals / Dialogs

```
Background: #101018
Border: 1px solid #252530
Radius: 20px
Padding: 24px
Shadow: 0 8px 32px rgba(0, 0, 0, 0.6)

Backdrop: rgba(8, 8, 16, 0.85)
Backdrop Blur: 8px
```

### Tooltips

```
Background: #161620
Text: #FFFFFF
Border: 1px solid #00F5D4
Radius: 8px
Padding: 8px 12px
Shadow: 0 4px 12px rgba(0, 0, 0, 0.4)
```

### Progress Bar

```
Track: #252530
Fill: gradient(135deg, #00F5D4, #8B5CF6)
Height: 8px
Radius: 4px
```

### Scrollbars

```
Track: transparent
Thumb: rgba(0, 245, 212, 0.3)
Thumb Hover: rgba(0, 245, 212, 0.5)
Thumb Active: #00F5D4
Width: 8px
Radius: 4px
```

### Tabs

```
Inactive:
  Background: transparent
  Text: #808080
  Border-bottom: 2px solid transparent

Active:
  Background: transparent
  Text: #FFFFFF
  Border-bottom: 2px solid #00F5D4

Hover:
  Text: #E0E0E0
  Background: rgba(255, 255, 255, 0.03)
```

### Tags / Badges

```
Background: rgba(0, 245, 212, 0.15)
Text: #00F5D4
Border: 1px solid rgba(0, 245, 212, 0.3)
Radius: 6px
Padding: 4px 10px

Variants:
  Success: bg rgba(57, 255, 20, 0.15), text #39FF14
  Warning: bg rgba(255, 232, 20, 0.15), text #FFE814
  Error: bg rgba(255, 59, 92, 0.15), text #FF3B5C
  Violet: bg rgba(139, 92, 246, 0.15), text #8B5CF6
```

---

## Animation & Motion

### Timing Functions

```css
/* Standard ease - most transitions */
--ease-standard: cubic-bezier(0.4, 0, 0.2, 1);

/* Decelerate - entering elements */
--ease-decelerate: cubic-bezier(0, 0, 0.2, 1);

/* Accelerate - exiting elements */
--ease-accelerate: cubic-bezier(0.4, 0, 1, 1);

/* Bounce - playful interactions */
--ease-bounce: cubic-bezier(0.68, -0.55, 0.265, 1.55);

/* Smooth - subtle movements */
--ease-smooth: cubic-bezier(0.25, 0.1, 0.25, 1);
```

### Duration Scale

| Token | Value | Usage |
|-------|-------|-------|
| `--duration-fast` | 150ms | Micro-interactions, hovers |
| `--duration-normal` | 250ms | Standard transitions |
| `--duration-slow` | 400ms | Complex animations |
| `--duration-slower` | 600ms | Page transitions |

### Standard Transitions

```css
/* Button hover */
transition: all 0.2s var(--ease-standard);

/* Color changes */
transition: color 0.15s var(--ease-standard), 
            background-color 0.15s var(--ease-standard);

/* Transform effects */
transition: transform 0.25s var(--ease-bounce);

/* Opacity/visibility */
transition: opacity 0.2s var(--ease-standard);
```

### Keyframe Animations

```css
/* Pulse glow for urgent states */
@keyframes pulse-glow {
  0%, 100% { box-shadow: 0 0 8px currentColor; }
  50% { box-shadow: 0 0 20px currentColor; }
}

/* Gradient rotation for loading states */
@keyframes gradient-rotate {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

/* Slide in from bottom */
@keyframes slide-up {
  from { transform: translateY(20px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}

/* Fade in */
@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}
```

---

## Iconography

### Icon Sizes

| Size | Value | Usage |
|------|-------|-------|
| **XS** | 12px | Inline indicators |
| **SM** | 16px | Buttons, inputs |
| **MD** | 20px | Navigation, lists |
| **LG** | 24px | Headers, cards |
| **XL** | 32px | Feature icons |
| **2XL** | 48px | Hero sections |

### Icon Colors

- **Default:** `#E0E0E0` (Soft White)
- **Active:** `#00F5D4` (Electric Turquoise)
- **Muted:** `#808080` (Gray)
- **On Accent:** `#080810` (Dark)

### Recommended Icon Sets

1. **Nerd Fonts** — Terminal, development icons
2. **Lucide** — Clean, consistent UI icons
3. **Phosphor** — Flexible weight options
4. **Tabler** — Comprehensive set

---

## Desktop Environment Specifics

### Window Decorations

```
Title Bar Background: #080810
Title Bar Text: #FFFFFF
Close Button Hover: #FF3B5C
Minimize/Maximize Hover: rgba(255, 255, 255, 0.1)
Border: 1px solid #252530
Active Border: gradient(135deg, #00F5D4, #8B5CF6)
```

### Panel / Taskbar

```
Background: rgba(8, 8, 16, 0.92)
Blur: 12px
Border: 1px solid rgba(37, 37, 48, 0.6)
Radius: 16px (floating) or 0 (docked)
Height: 42-48px
```

### Workspaces

```
Inactive: rgba(255, 255, 255, 0.1) background, #808080 text
Active: gradient(135deg, #00F5D4, #8B5CF6) background, #080810 text
Urgent: #FF3B5C background, pulsing animation
```

### Notifications

```
Background: rgba(16, 16, 24, 0.95)
Border: 2px solid #00F5D4
Radius: 14px
Shadow: 0 8px 32px rgba(0, 0, 0, 0.5)

Urgency Levels:
  Low: Border #808080
  Normal: Border #00F5D4
  Critical: Border #FF3B5C, no timeout
```

### Lock Screen

```
Background: Screenshot + Blur (10px) + Dim (40%)
Time: 96px, Bold, #00F5D4
Date: 20px, Regular, #E0E0E0
Input Field: 320x55px, #101018 bg, #00F5D4 border
```

---

## Code Syntax Highlighting

### Token Colors

| Token | Color | Hex |
|-------|-------|-----|
| **Keyword** | Electric Violet | `#8B5CF6` |
| **String** | Electric Green | `#39FF14` |
| **Number** | Amber | `#FF9500` |
| **Function** | Electric Turquoise | `#00F5D4` |
| **Variable** | White | `#FFFFFF` |
| **Comment** | Gray | `#808080` |
| **Type** | Soft Violet | `#A78BFA` |
| **Constant** | Banana Yellow | `#FFE814` |
| **Operator** | Soft White | `#E0E0E0` |
| **Punctuation** | Gray | `#808080` |
| **Tag** | Coral Red | `#FF3B5C` |
| **Attribute** | Electric Turquoise | `#00F5D4` |
| **Property** | Soft Violet | `#A78BFA` |

### Editor Chrome

```
Background: #080810
Gutter: #0C0C14
Line Number: #404050
Active Line: rgba(0, 245, 212, 0.05)
Selection: rgba(0, 245, 212, 0.2)
Find Match: rgba(255, 232, 20, 0.3)
Cursor: #00F5D4
```

---

## Accessibility

### Contrast Ratios

All text combinations meet WCAG AA standards:

| Combination | Ratio | Rating |
|-------------|-------|--------|
| White on Void | 18.1:1 | AAA |
| Soft White on Void | 13.8:1 | AAA |
| Turquoise on Void | 11.2:1 | AAA |
| Violet on Void | 5.8:1 | AA |
| Gray on Void | 4.6:1 | AA |
| Dark on Turquoise | 11.2:1 | AAA |

### Focus States

All interactive elements must have visible focus indicators:
- 2px solid border in Electric Turquoise `#00F5D4`
- Optional: 3px outer glow `rgba(0, 245, 212, 0.3)`

### Motion

- Respect `prefers-reduced-motion` media query
- Provide option to disable animations
- Keep essential animations under 300ms

---

## File Naming & Organization

### Color Tokens (CSS Custom Properties)

```css
:root {
  /* Backgrounds */
  --color-bg-primary: #080810;
  --color-bg-secondary: #0C0C14;
  --color-bg-surface: #101018;
  --color-bg-elevated: #161620;
  --color-bg-overlay: #1C1C28;
  
  /* Accents */
  --color-accent-primary: #00F5D4;
  --color-accent-secondary: #8B5CF6;
  --color-accent-muted: #00B89F;
  
  /* Text */
  --color-text-primary: #FFFFFF;
  --color-text-secondary: #E0E0E0;
  --color-text-muted: #808080;
  --color-text-inverse: #080810;
  
  /* Semantic */
  --color-success: #39FF14;
  --color-warning: #FFE814;
  --color-error: #FF3B5C;
  --color-info: #00F5D4;
  
  /* Borders */
  --color-border-default: #252530;
  --color-border-hover: #8B5CF6;
  --color-border-focus: #00F5D4;
}
```

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│  DeMoD Design System - Quick Reference                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  BACKGROUNDS                                                │
│  ■ #080810  Void (primary)                                  │
│  ■ #0C0C14  Deep Space                                      │
│  ■ #101018  Surface                                         │
│  ■ #161620  Elevated                                        │
│                                                             │
│  ACCENTS                                                    │
│  ■ #00F5D4  Electric Turquoise (primary)                    │
│  ■ #8B5CF6  Electric Violet (secondary)                     │
│  ■ #A78BFA  Soft Violet (tertiary)                          │
│                                                             │
│  TEXT                                                       │
│  ■ #FFFFFF  White (headings, primary)                       │
│  ■ #E0E0E0  Soft White (body)                               │
│  ■ #808080  Gray (muted, disabled)                          │
│                                                             │
│  SEMANTIC                                                   │
│  ■ #39FF14  Electric Green (success)                        │
│  ■ #FFE814  Banana Yellow (warning)                         │
│  ■ #FF3B5C  Coral Red (error)                               │
│  ■ #FF9500  Amber (attention)                               │
│                                                             │
│  GRADIENT                                                   │
│  ━━━━━━━━  135°  #00F5D4 → #8B5CF6                          │
│                                                             │
│  TYPOGRAPHY                                                 │
│  Sans: Inter                                                │
│  Mono: JetBrains Mono                                       │
│                                                             │
│  RADIUS                                                     │
│  sm: 4px  md: 8px  lg: 12px  xl: 16px  2xl: 20px            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2024-01 | Initial specification |
| 1.1.0 | 2025-01 | Replaced hot magenta with electric violet |
| | | Changed to pure white text |
| | | Deepened background colors |
| | | Added KDE Plasma 6 specifications |

---

*DeMoD Design System — Built for the void.*
