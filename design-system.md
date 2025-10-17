# Design System

This document defines the visual design system for the podcast manager application, following Modern Minimalist principles.

---

## Design Philosophy

**Modern Minimalist**: Clean, spacious, content-focused design that emphasizes clarity and professionalism. The design serves the function without unnecessary decoration.

### Core Principles
1. **Content First**: Let AI-generated summaries be the hero
2. **Clarity**: Clear hierarchy, high contrast, easy to scan
3. **Spaciousness**: Generous whitespace and padding
4. **Consistency**: Systematic use of colors, spacing, and typography
5. **Restraint**: Use color sparingly and purposefully

---

## Color System

### Primary Palette

```javascript
// Primary Brand
primary: {
  50:  '#EEF2FF',  // Lightest - for backgrounds
  100: '#E0E7FF',
  200: '#C7D2FE',
  300: '#A5B4FC',
  400: '#818CF8',
  500: '#6366F1',  // Main brand color - CTAs, links
  600: '#4F46E5',  // Hover states
  700: '#4338CA',
  800: '#3730A3',
  900: '#312E81',  // Darkest
}

// Neutral Grays
neutral: {
  50:  '#F9FAFB',  // Page background
  100: '#F3F4F6',  // Card backgrounds
  200: '#E5E7EB',  // Borders
  300: '#D1D5DB',
  400: '#9CA3AF',  // Disabled text
  500: '#6B7280',  // Secondary text
  600: '#4B5563',
  700: '#374151',
  800: '#1F2937',
  900: '#111827',  // Primary text
}
```

### Semantic Colors

```javascript
// Feedback Colors
success: {
  light: '#D1FAE5',  // Backgrounds
  DEFAULT: '#10B981', // Icons, text
  dark: '#059669',   // Hover
}

warning: {
  light: '#FEF3C7',
  DEFAULT: '#F59E0B',
  dark: '#D97706',
}

error: {
  light: '#FEE2E2',
  DEFAULT: '#EF4444',
  dark: '#DC2626',
}

info: {
  light: '#DBEAFE',
  DEFAULT: '#3B82F6',
  dark: '#2563EB',
}
```

### Color Usage Guidelines

| Element | Color | Token | Example |
|---------|-------|-------|---------|
| **Page background** | #F9FAFB | neutral-50 | Body background |
| **Card background** | #FFFFFF | white | Summary cards, input containers |
| **Primary text** | #111827 | neutral-900 | Headings, body text |
| **Secondary text** | #6B7280 | neutral-500 | Helper text, labels |
| **Disabled text** | #9CA3AF | neutral-400 | Disabled states |
| **Borders** | #E5E7EB | neutral-200 | Card borders, dividers |
| **Primary button** | #6366F1 | primary-500 | Main CTA |
| **Primary button hover** | #4F46E5 | primary-600 | Hover state |
| **Links** | #6366F1 | primary-500 | Interactive text |
| **Success indicator** | #10B981 | success | Complete state |
| **Processing indicator** | #F59E0B | warning | Active processing |
| **Error state** | #EF4444 | error | Error messages |

---

## Typography

### Font Family

**Primary**: Inter (fallback: system-ui, -apple-system, sans-serif)

```css
font-family: 'Inter', system-ui, -apple-system, BlinkMacSystemFont,
             'Segoe UI', Roboto, sans-serif;
```

**Why Inter**: Modern, highly readable, excellent at all sizes, free, optimized for screens.

### Type Scale

```javascript
// Font Sizes (mobile → desktop)
text-xs:   '12px / 16px'  // Line height
text-sm:   '14px / 20px'  // Small text, captions
text-base: '16px / 24px'  // Body text, inputs
text-lg:   '18px / 28px'  // Large body
text-xl:   '20px / 28px'  // Small headings
text-2xl:  '24px / 32px'  // Section headings
text-3xl:  '30px / 36px'  // Page headings (mobile)
text-4xl:  '36px / 40px'  // Page headings (desktop)
text-5xl:  '48px / 1'     // Hero text (desktop only)
```

### Font Weights

```javascript
regular: 400  // Body text
medium:  500  // Emphasized text, input values
semibold: 600 // Subheadings, button text
bold: 700     // Main headings
```

### Typography Styles

#### Headings

```typescript
// Page Title (H1)
{
  fontSize: '36px',      // mobile: 30px
  lineHeight: '40px',    // mobile: 36px
  fontWeight: 700,
  color: '#111827',
  marginBottom: '24px',
}

// Section Heading (H2)
{
  fontSize: '24px',
  lineHeight: '32px',
  fontWeight: 600,
  color: '#111827',
  marginBottom: '16px',
}

// Subsection Heading (H3)
{
  fontSize: '20px',
  lineHeight: '28px',
  fontWeight: 600,
  color: '#111827',
  marginBottom: '12px',
}
```

#### Body Text

```typescript
// Body Regular
{
  fontSize: '16px',
  lineHeight: '24px',
  fontWeight: 400,
  color: '#111827',
}

// Body Large (for summaries)
{
  fontSize: '18px',
  lineHeight: '28px',
  fontWeight: 400,
  color: '#111827',
}

// Body Small (helper text)
{
  fontSize: '14px',
  lineHeight: '20px',
  fontWeight: 400,
  color: '#6B7280',
}
```

#### Special Text

```typescript
// Label
{
  fontSize: '14px',
  lineHeight: '20px',
  fontWeight: 500,
  color: '#374151',
  textTransform: 'uppercase',
  letterSpacing: '0.05em',
}

// Code/Monospace (for URLs)
{
  fontFamily: 'monospace',
  fontSize: '14px',
  lineHeight: '20px',
  backgroundColor: '#F3F4F6',
  padding: '2px 6px',
  borderRadius: '4px',
}
```

---

## Spacing System

Use Tailwind's default 4px scale:

```javascript
0:    '0px'
0.5:  '2px'
1:    '4px'
2:    '8px'
3:    '12px'
4:    '16px'
5:    '20px'
6:    '24px'
8:    '32px'
10:   '40px'
12:   '48px'
16:   '64px'
20:   '80px'
24:   '96px'
32:   '128px'
```

### Spacing Guidelines

| Use Case | Spacing | Token |
|----------|---------|-------|
| Between bullet points | 12px | space-3 |
| Between form elements | 16px | space-4 |
| Between sections | 32px | space-8 |
| Card padding (mobile) | 16px | p-4 |
| Card padding (desktop) | 24px | p-6 |
| Page margins (mobile) | 16px | px-4 |
| Page margins (desktop) | 24px | px-6 |
| Max content width | 672px | max-w-2xl |
| Max summary width | 768px | max-w-3xl |

---

## Layout Grid

### Container Widths

```javascript
// Content containers
sm:  '640px'   // Small devices
md:  '768px'   // Tablets
lg:  '1024px'  // Desktops (not used in Phase 1)
xl:  '1280px'  // Large desktops (not used in Phase 1)

// Phase 1 specific
maxContentWidth: '672px'  // max-w-2xl - for main content area
maxSummaryWidth: '768px'  // max-w-3xl - for summary display
```

### Breakpoints

```javascript
sm: '640px'   // Small tablets
md: '768px'   // Tablets
lg: '1024px'  // Desktops
xl: '1280px'  // Large desktops
```

### Page Layout Structure

```
Mobile (< 640px):
┌─────────────────────────┐
│  px-4 (16px margins)    │
│  ┌───────────────────┐  │
│  │   Content Area    │  │
│  │   (full width)    │  │
│  └───────────────────┘  │
└─────────────────────────┘

Desktop (≥ 640px):
┌───────────────────────────────┐
│     Centered Container        │
│  ┌─────────────────────────┐  │
│  │    Content Area         │  │
│  │    max-w-2xl (672px)    │  │
│  └─────────────────────────┘  │
└───────────────────────────────┘
```

---

## Components

### Buttons

#### Primary Button (CTA)

```typescript
{
  // Base styles
  backgroundColor: '#6366F1',  // primary-500
  color: '#FFFFFF',
  fontSize: '16px',
  fontWeight: 600,
  padding: '12px 24px',       // py-3 px-6
  borderRadius: '8px',        // rounded-lg
  border: 'none',
  cursor: 'pointer',
  transition: 'all 150ms ease',

  // Hover
  '&:hover': {
    backgroundColor: '#4F46E5', // primary-600
    transform: 'translateY(-1px)',
    boxShadow: '0 4px 12px rgba(99, 102, 241, 0.25)',
  },

  // Active/Pressed
  '&:active': {
    transform: 'translateY(0)',
  },

  // Disabled
  '&:disabled': {
    backgroundColor: '#E5E7EB',  // neutral-200
    color: '#9CA3AF',            // neutral-400
    cursor: 'not-allowed',
    transform: 'none',
  },
}
```

#### Secondary Button

```typescript
{
  backgroundColor: '#FFFFFF',
  color: '#374151',           // neutral-700
  fontSize: '16px',
  fontWeight: 500,
  padding: '12px 24px',
  borderRadius: '8px',
  border: '1px solid #E5E7EB', // neutral-200
  cursor: 'pointer',
  transition: 'all 150ms ease',

  '&:hover': {
    backgroundColor: '#F9FAFB', // neutral-50
    borderColor: '#D1D5DB',     // neutral-300
  },
}
```

#### Button Sizes

```javascript
// Large (primary CTA)
lg: {
  padding: '14px 28px',  // py-3.5 px-7
  fontSize: '18px',
}

// Medium (default)
md: {
  padding: '12px 24px',  // py-3 px-6
  fontSize: '16px',
}

// Small (secondary actions)
sm: {
  padding: '8px 16px',   // py-2 px-4
  fontSize: '14px',
}
```

---

### Input Fields

#### Text Input

```typescript
{
  // Base styles
  width: '100%',
  fontSize: '18px',
  fontWeight: 400,
  padding: '16px',           // p-4
  borderRadius: '8px',       // rounded-lg
  border: '2px solid #E5E7EB', // neutral-200
  backgroundColor: '#FFFFFF',
  color: '#111827',          // neutral-900
  transition: 'all 150ms ease',

  // Placeholder
  '&::placeholder': {
    color: '#9CA3AF',        // neutral-400
    fontWeight: 400,
  },

  // Focus
  '&:focus': {
    outline: 'none',
    borderColor: '#6366F1',  // primary-500
    boxShadow: '0 0 0 3px rgba(99, 102, 241, 0.1)',
  },

  // Error state
  '&.error': {
    borderColor: '#EF4444',  // error
  },

  // Disabled
  '&:disabled': {
    backgroundColor: '#F3F4F6', // neutral-100
    color: '#9CA3AF',           // neutral-400
    cursor: 'not-allowed',
  },
}
```

#### Large Input (for URL)

```typescript
{
  fontSize: '18px',
  padding: '18px 20px',      // py-4.5 px-5
  height: '60px',
  borderRadius: '12px',      // rounded-xl
}
```

---

### Cards

#### Base Card

```typescript
{
  backgroundColor: '#FFFFFF',
  borderRadius: '12px',        // rounded-xl
  border: '1px solid #E5E7EB', // neutral-200
  padding: '24px',             // p-6
  boxShadow: '0 1px 3px rgba(0, 0, 0, 0.1)',

  // Mobile
  '@media (max-width: 640px)': {
    padding: '16px',           // p-4
    borderRadius: '8px',       // rounded-lg
  },
}
```

#### Card with Hover (for future phases)

```typescript
{
  ...baseCard,
  transition: 'all 200ms ease',
  cursor: 'pointer',

  '&:hover': {
    boxShadow: '0 4px 12px rgba(0, 0, 0, 0.08)',
    transform: 'translateY(-2px)',
    borderColor: '#D1D5DB',    // neutral-300
  },
}
```

---

### Progress Indicators

#### Stage Indicator (3 stages)

```typescript
// Container
{
  display: 'flex',
  justifyContent: 'center',
  alignItems: 'center',
  gap: '16px',               // gap-4
  padding: '32px 0',         // py-8
}

// Individual Stage
{
  display: 'flex',
  flexDirection: 'column',
  alignItems: 'center',
  gap: '8px',                // gap-2
}

// Stage Circle
{
  // Inactive
  width: '48px',
  height: '48px',
  borderRadius: '50%',
  backgroundColor: '#F3F4F6',  // neutral-100
  border: '2px solid #E5E7EB', // neutral-200
  display: 'flex',
  alignItems: 'center',
  justifyContent: 'center',

  // Active
  '&.active': {
    backgroundColor: '#FEF3C7',  // warning-light
    borderColor: '#F59E0B',      // warning
    animation: 'pulse 2s ease-in-out infinite',
  },

  // Complete
  '&.complete': {
    backgroundColor: '#D1FAE5',  // success-light
    borderColor: '#10B981',      // success
  },
}

// Stage Label
{
  fontSize: '14px',
  fontWeight: 500,
  color: '#6B7280',          // neutral-500

  '&.active': {
    color: '#F59E0B',        // warning
    fontWeight: 600,
  },

  '&.complete': {
    color: '#10B981',        // success
  },
}
```

#### Spinner (for active stage)

```typescript
{
  width: '24px',
  height: '24px',
  border: '3px solid #FEF3C7',     // warning-light
  borderTopColor: '#F59E0B',       // warning
  borderRadius: '50%',
  animation: 'spin 1s linear infinite',
}

// Animation
@keyframes spin {
  to { transform: rotate(360deg); }
}
```

---

### Summary Display

#### Summary Container

```typescript
{
  backgroundColor: '#FFFFFF',
  borderRadius: '12px',
  border: '1px solid #E5E7EB',
  padding: '32px',             // p-8
  maxWidth: '768px',           // max-w-3xl
  margin: '0 auto',

  '@media (max-width: 640px)': {
    padding: '20px',           // p-5
  },
}
```

#### Summary Bullet Points

```typescript
// List container
{
  listStyle: 'none',
  padding: 0,
  margin: 0,
  display: 'flex',
  flexDirection: 'column',
  gap: '16px',               // space-y-4
}

// Individual bullet
{
  position: 'relative',
  paddingLeft: '28px',       // pl-7
  fontSize: '18px',
  lineHeight: '28px',
  color: '#111827',          // neutral-900

  // Bullet point (custom)
  '&::before': {
    content: '•',
    position: 'absolute',
    left: '0',
    color: '#6366F1',        // primary-500
    fontSize: '24px',
    fontWeight: 700,
  },
}
```

---

### Alerts / Messages

#### Error Message

```typescript
{
  backgroundColor: '#FEE2E2',  // error-light
  color: '#DC2626',            // error-dark
  fontSize: '14px',
  padding: '12px 16px',        // py-3 px-4
  borderRadius: '8px',         // rounded-lg
  border: '1px solid #FCA5A5',
  display: 'flex',
  alignItems: 'center',
  gap: '8px',
}
```

#### Info Message

```typescript
{
  backgroundColor: '#DBEAFE',  // info-light
  color: '#1E40AF',            // info-dark
  fontSize: '14px',
  padding: '12px 16px',
  borderRadius: '8px',
  border: '1px solid #93C5FD',
  display: 'flex',
  alignItems: 'center',
  gap: '8px',
}
```

---

## Shadows

```javascript
// Shadow scale
sm: '0 1px 2px rgba(0, 0, 0, 0.05)'           // Subtle
md: '0 4px 6px rgba(0, 0, 0, 0.1)'            // Cards
lg: '0 10px 15px rgba(0, 0, 0, 0.1)'          // Modals
xl: '0 20px 25px rgba(0, 0, 0, 0.1)'          // Overlays

// Custom shadows
focus: '0 0 0 3px rgba(99, 102, 241, 0.1)'    // Focus rings
buttonHover: '0 4px 12px rgba(99, 102, 241, 0.25)' // Primary button
```

---

## Border Radius

```javascript
sm:   '4px'   // Small elements, badges
md:   '8px'   // Buttons, inputs (default)
lg:   '12px'  // Cards
xl:   '16px'  // Large containers
full: '9999px' // Pills, circles
```

---

## Animations & Transitions

### Timing

```javascript
// Duration
fast:   '150ms'  // Micro-interactions (hover, focus)
base:   '200ms'  // Standard transitions
slow:   '300ms'  // Page transitions
```

### Easing

```javascript
// Easings
ease:        'ease'
easeIn:      'ease-in'
easeOut:     'ease-out'
easeInOut:   'ease-in-out'
custom:      'cubic-bezier(0.4, 0, 0.2, 1)'  // Tailwind default
```

### Common Animations

```css
/* Fade In */
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

/* Slide Up */
@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Pulse (for active states) */
@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.6; }
}

/* Spin (for loaders) */
@keyframes spin {
  to { transform: rotate(360deg); }
}
```

### Usage Guidelines

```javascript
// When to animate
✅ Button hover/active states
✅ Input focus states
✅ Progress indicators
✅ Summary appearing
✅ Error/success messages

// When NOT to animate
❌ Text rendering
❌ Page loads (keep minimal)
❌ Background decorations
❌ Constant movement
```

---

## Icons

### Icon System

**Library**: Lucide React (https://lucide.dev)

**Why Lucide**: Clean, consistent, modern icons. Great match for minimalist design.

```bash
npm install lucide-react
```

### Common Icons Needed

```typescript
import {
  Send,           // Submit button
  Loader2,        // Loading spinner
  CheckCircle2,   // Success/complete
  XCircle,        // Error
  AlertCircle,    // Warning/info
  Youtube,        // YouTube indicator (optional)
  ArrowRight,     // Navigation
  RotateCw,       // Try again
} from 'lucide-react'
```

### Icon Sizing

```javascript
xs: '16px'   // Inline with text
sm: '20px'   // Small buttons
md: '24px'   // Standard
lg: '32px'   // Large features
xl: '48px'   // Hero/empty states
```

### Icon Usage

```typescript
// In buttons
<Button>
  <Send className="w-5 h-5 mr-2" />
  Summarize
</Button>

// Status indicators
<CheckCircle2 className="w-6 h-6 text-success" />

// Loading
<Loader2 className="w-6 h-6 animate-spin text-warning" />
```

---

## Accessibility

### Color Contrast

All text must meet WCAG AA standards (4.5:1 for normal text, 3:1 for large text).

| Text | Background | Contrast Ratio | Status |
|------|-----------|----------------|--------|
| #111827 | #FFFFFF | 16.2:1 | ✅ AAA |
| #6B7280 | #FFFFFF | 5.74:1 | ✅ AA |
| #6366F1 | #FFFFFF | 4.56:1 | ✅ AA |
| #FFFFFF | #6366F1 | 4.56:1 | ✅ AA |

### Focus States

All interactive elements must have visible focus indicators:

```typescript
{
  '&:focus-visible': {
    outline: '2px solid #6366F1',    // primary-500
    outlineOffset: '2px',
  }
}
```

### Screen Readers

- Use semantic HTML (`<button>`, `<input>`, `<nav>`)
- Provide `aria-label` for icon-only buttons
- Use `aria-live` regions for status updates
- Label form inputs with `<label>` elements

---

## Responsive Design

### Mobile-First Approach

Start with mobile styles, add complexity for larger screens.

```typescript
// Base (mobile)
{
  fontSize: '16px',
  padding: '16px',
}

// Desktop
{
  '@media (min-width: 640px)': {
    fontSize: '18px',
    padding: '24px',
  }
}
```

### Breakpoint Strategy

```javascript
// Phase 1 needs only two breakpoints
mobile:  '< 640px'   // Stack vertically, smaller text, less padding
desktop: '≥ 640px'   // Centered layout, larger text, more padding
```

---

## Component State Matrix

| Component | Default | Hover | Active | Focus | Disabled | Error |
|-----------|---------|-------|--------|-------|----------|-------|
| **Primary Button** | bg-primary-500 | bg-primary-600, shadow | translateY(0) | ring-4 | bg-neutral-200, text-neutral-400 | - |
| **Input** | border-neutral-200 | - | - | border-primary-500, ring-4 | bg-neutral-100 | border-error |
| **Card** | border-neutral-200 | - | - | - | - | - |
| **Link** | text-primary-500 | underline | - | ring-2 | text-neutral-400 | - |

---

## Design Tokens (Tailwind Config)

Here's how to extend your Tailwind config with these values:

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#EEF2FF',
          500: '#6366F1',
          600: '#4F46E5',
        },
        neutral: {
          50: '#F9FAFB',
          100: '#F3F4F6',
          200: '#E5E7EB',
          400: '#9CA3AF',
          500: '#6B7280',
          700: '#374151',
          900: '#111827',
        },
        success: {
          DEFAULT: '#10B981',
          light: '#D1FAE5',
        },
        warning: {
          DEFAULT: '#F59E0B',
          light: '#FEF3C7',
        },
        error: {
          DEFAULT: '#EF4444',
          light: '#FEE2E2',
        },
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
      },
      maxWidth: {
        'content': '672px',
        'summary': '768px',
      },
    },
  },
}
```

---

## Quick Reference Cheat Sheet

### Common Patterns

```typescript
// Page container
className="min-h-screen bg-neutral-50 px-4 py-8 sm:px-6 sm:py-12"

// Content container
className="max-w-2xl mx-auto"

// Card
className="bg-white rounded-xl border border-neutral-200 p-6 shadow-sm"

// Primary button
className="bg-primary-500 hover:bg-primary-600 text-white font-semibold py-3 px-6 rounded-lg transition"

// Input
className="w-full text-lg p-4 border-2 border-neutral-200 rounded-lg focus:border-primary-500 focus:ring-4 focus:ring-primary-500/10"

// Heading
className="text-3xl sm:text-4xl font-bold text-neutral-900 mb-6"

// Body text
className="text-lg text-neutral-900 leading-relaxed"

// Secondary text
className="text-sm text-neutral-500"
```

---

## Example Screens (Phase 1)

### Landing State

```
┌─────────────────────────────────────┐
│  Logo                               │ Subtle, top-left
├─────────────────────────────────────┤
│                                     │
│   Get podcast insights in seconds   │ H1, 36-48px, bold
│   Paste a YouTube URL below         │ Body, 18px, gray
│                                     │
│   ┌───────────────────────────────┐ │
│   │ Enter YouTube URL...          │ │ Large input, 60px height
│   └───────────────────────────────┘ │
│                                     │
│        [ Summarize ]                │ Primary button, prominent
│                                     │
└─────────────────────────────────────┘
```

### Processing State

```
┌─────────────────────────────────────┐
│  Logo                               │
├─────────────────────────────────────┤
│                                     │
│      Processing your video...       │ H2, 24px
│                                     │
│   ○ Fetching  ⟳ Transcribing  ○ Summarizing
│   Complete    Active           Pending
│                                     │
└─────────────────────────────────────┘
```

### Summary Display State

```
┌─────────────────────────────────────┐
│  Logo                               │
├─────────────────────────────────────┤
│                                     │
│   Summary                           │ H2, 24px
│                                     │
│   • First key insight from video    │
│                                     │
│   • Second key insight              │
│                                     │
│   • Third key insight               │
│                                     │
│   [ Summarize Another ]             │ Secondary button
│                                     │
└─────────────────────────────────────┘
```

---

## Implementation Notes

1. **Install Inter font**: Add via Google Fonts or next/font
2. **Install Lucide icons**: `npm install lucide-react`
3. **Configure Tailwind**: Use provided config extensions
4. **Use ShadCN components**: Button, Input, Card match this design system
5. **Test accessibility**: Use browser dev tools to check contrast and focus states

---

## Next Steps

1. Implement base layout and typography
2. Build input component with focus states
3. Create progress indicator component
4. Design summary display component
5. Test responsive behavior on mobile and desktop
6. Verify accessibility with screen reader

This design system should guide all UI decisions for Phase 1 and scale cleanly to Phases 2 & 3.
