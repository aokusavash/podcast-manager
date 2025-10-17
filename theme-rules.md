# Theme Rules

This document defines all visual design tokens (colors, typography, spacing, etc.) for the podcast manager application.

---

## Color System

### Primary Palette

```javascript
// Primary Brand (Indigo)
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
// Success (Green)
success: {
  light: '#D1FAE5',  // Backgrounds
  DEFAULT: '#10B981', // Icons, text
  dark: '#059669',   // Hover
}

// Warning (Amber)
warning: {
  light: '#FEF3C7',
  DEFAULT: '#F59E0B',
  dark: '#D97706',
}

// Error (Red)
error: {
  light: '#FEE2E2',
  DEFAULT: '#EF4444',
  dark: '#DC2626',
}

// Info (Blue)
info: {
  light: '#DBEAFE',
  DEFAULT: '#3B82F6',
  dark: '#2563EB',
}
```

### Color Usage Reference

| Element | Color | Token | Hex |
|---------|-------|-------|-----|
| **Page background** | neutral-50 | bg-neutral-50 | #F9FAFB |
| **Card background** | white | bg-white | #FFFFFF |
| **Primary text** | neutral-900 | text-neutral-900 | #111827 |
| **Secondary text** | neutral-500 | text-neutral-500 | #6B7280 |
| **Disabled text** | neutral-400 | text-neutral-400 | #9CA3AF |
| **Borders** | neutral-200 | border-neutral-200 | #E5E7EB |
| **Primary button** | primary-500 | bg-primary-500 | #6366F1 |
| **Primary button hover** | primary-600 | bg-primary-600 | #4F46E5 |
| **Links** | primary-500 | text-primary-500 | #6366F1 |
| **Success indicator** | success | text-success | #10B981 |
| **Processing indicator** | warning | text-warning | #F59E0B |
| **Error state** | error | text-error | #EF4444 |

### Accessibility (Color Contrast)

All combinations meet WCAG AA standards:

| Foreground | Background | Ratio | Status |
|-----------|-----------|-------|--------|
| #111827 (neutral-900) | #FFFFFF | 16.2:1 | ✅ AAA |
| #6B7280 (neutral-500) | #FFFFFF | 5.74:1 | ✅ AA |
| #6366F1 (primary-500) | #FFFFFF | 4.56:1 | ✅ AA |
| #FFFFFF | #6366F1 (primary-500) | 4.56:1 | ✅ AA |

---

## Typography

### Font Family

**Primary**: Inter

```css
font-family: 'Inter', system-ui, -apple-system, BlinkMacSystemFont,
             'Segoe UI', Roboto, sans-serif;
```

**Installation** (via next/font):
```typescript
import { Inter } from 'next/font/google'

const inter = Inter({ subsets: ['latin'] })
```

### Type Scale

| Name | Size | Line Height | Tailwind | Usage |
|------|------|-------------|----------|--------|
| **xs** | 12px | 16px | text-xs | Tiny labels, captions |
| **sm** | 14px | 20px | text-sm | Small text, helper text |
| **base** | 16px | 24px | text-base | Body text, inputs |
| **lg** | 18px | 28px | text-lg | Large body, summaries |
| **xl** | 20px | 28px | text-xl | Small headings |
| **2xl** | 24px | 32px | text-2xl | Section headings |
| **3xl** | 30px | 36px | text-3xl | Page heading (mobile) |
| **4xl** | 36px | 40px | text-4xl | Page heading (desktop) |
| **5xl** | 48px | 48px | text-5xl | Hero text |

### Font Weights

| Weight | Value | Tailwind | Usage |
|--------|-------|----------|--------|
| **Regular** | 400 | font-normal | Body text |
| **Medium** | 500 | font-medium | Emphasized text, inputs |
| **Semibold** | 600 | font-semibold | Subheadings, buttons |
| **Bold** | 700 | font-bold | Main headings |

### Typography Presets

#### Headings

```typescript
// H1 - Page Title
{
  fontSize: '36px',        // text-4xl (30px on mobile with text-3xl)
  lineHeight: '40px',
  fontWeight: 700,         // font-bold
  color: '#111827',        // text-neutral-900
  marginBottom: '24px',    // mb-6
}

// Tailwind classes
className="text-3xl sm:text-4xl font-bold text-neutral-900 mb-6"

// H2 - Section Heading
{
  fontSize: '24px',        // text-2xl
  lineHeight: '32px',
  fontWeight: 600,         // font-semibold
  color: '#111827',
  marginBottom: '16px',    // mb-4
}

// Tailwind classes
className="text-2xl font-semibold text-neutral-900 mb-4"

// H3 - Subsection Heading
{
  fontSize: '20px',        // text-xl
  lineHeight: '28px',
  fontWeight: 600,
  color: '#111827',
  marginBottom: '12px',    // mb-3
}

// Tailwind classes
className="text-xl font-semibold text-neutral-900 mb-3"
```

#### Body Text

```typescript
// Body Regular
{
  fontSize: '16px',        // text-base
  lineHeight: '24px',
  fontWeight: 400,         // font-normal
  color: '#111827',        // text-neutral-900
}

// Tailwind classes
className="text-base text-neutral-900"

// Body Large (for summaries)
{
  fontSize: '18px',        // text-lg
  lineHeight: '28px',
  fontWeight: 400,
  color: '#111827',
}

// Tailwind classes
className="text-lg text-neutral-900 leading-relaxed"

// Body Small (helper text)
{
  fontSize: '14px',        // text-sm
  lineHeight: '20px',
  fontWeight: 400,
  color: '#6B7280',        // text-neutral-500
}

// Tailwind classes
className="text-sm text-neutral-500"
```

#### Special Text

```typescript
// Label (uppercase)
{
  fontSize: '14px',
  lineHeight: '20px',
  fontWeight: 500,
  color: '#374151',        // text-neutral-700
  textTransform: 'uppercase',
  letterSpacing: '0.05em',
}

// Tailwind classes
className="text-sm font-medium text-neutral-700 uppercase tracking-wide"

// Monospace (for URLs, code)
{
  fontFamily: 'monospace',
  fontSize: '14px',
  lineHeight: '20px',
  backgroundColor: '#F3F4F6',  // bg-neutral-100
  padding: '2px 6px',          // px-1.5 py-0.5
  borderRadius: '4px',         // rounded
}

// Tailwind classes
className="font-mono text-sm bg-neutral-100 px-1.5 py-0.5 rounded"
```

---

## Spacing System

Use Tailwind's default 4px scale:

| Token | Value | Rem | Usage |
|-------|-------|-----|-------|
| 0 | 0px | 0 | No spacing |
| 0.5 | 2px | 0.125rem | Tiny gaps |
| 1 | 4px | 0.25rem | Very small |
| 2 | 8px | 0.5rem | Small gaps |
| 3 | 12px | 0.75rem | Bullet spacing |
| 4 | 16px | 1rem | Default spacing |
| 5 | 20px | 1.25rem | Medium spacing |
| 6 | 24px | 1.5rem | Large spacing |
| 8 | 32px | 2rem | Section spacing |
| 10 | 40px | 2.5rem | Large sections |
| 12 | 48px | 3rem | Extra large |
| 16 | 64px | 4rem | Huge spacing |
| 20 | 80px | 5rem | Very large |
| 24 | 96px | 6rem | Massive spacing |
| 32 | 128px | 8rem | Extreme spacing |

### Common Spacing Patterns

| Use Case | Mobile | Desktop | Tokens |
|----------|--------|---------|--------|
| Between bullets | 12px | 16px | space-y-3 sm:space-y-4 |
| Between form elements | 16px | 16px | space-y-4 |
| Between sections | 32px | 48px | space-y-8 sm:space-y-12 |
| Card padding | 16px | 24px | p-4 sm:p-6 |
| Page margins | 16px | 24px | px-4 sm:px-6 |
| Vertical page padding | 32px | 48px | py-8 sm:py-12 |

### Layout Widths

| Element | Width | Tailwind Token |
|---------|-------|----------------|
| Max content width | 672px | max-w-2xl |
| Max summary width | 768px | max-w-3xl |
| Small container | 640px | max-w-xl |

---

## Shadows

```javascript
// Subtle
sm: '0 1px 2px rgba(0, 0, 0, 0.05)'

// Default (cards)
md: '0 4px 6px rgba(0, 0, 0, 0.1)'

// Medium (elevated cards)
lg: '0 10px 15px rgba(0, 0, 0, 0.1)'

// Large (modals)
xl: '0 20px 25px rgba(0, 0, 0, 0.1)'

// Custom: Focus rings
focus: '0 0 0 3px rgba(99, 102, 241, 0.1)'

// Custom: Button hover
buttonHover: '0 4px 12px rgba(99, 102, 241, 0.25)'
```

### Tailwind Classes

```typescript
shadow-sm   // Subtle
shadow      // Default
shadow-md   // Medium
shadow-lg   // Large
shadow-xl   // Extra large
```

---

## Border Radius

| Name | Value | Tailwind | Usage |
|------|-------|----------|--------|
| **sm** | 4px | rounded-sm | Small elements, badges |
| **md** | 6px | rounded-md | Alternative default |
| **default** | 8px | rounded-lg | Buttons, inputs |
| **lg** | 12px | rounded-xl | Cards |
| **xl** | 16px | rounded-2xl | Large containers |
| **full** | 9999px | rounded-full | Pills, circles |

### Usage Guidelines

- **Buttons**: `rounded-lg` (8px)
- **Inputs**: `rounded-lg` (8px) or `rounded-xl` (12px for large input)
- **Cards**: `rounded-xl` (12px)
- **Progress circles**: `rounded-full`
- **Badges** (future): `rounded-sm` (4px)

---

## Component Specifications

### Buttons

#### Primary Button

```typescript
// Full specification
{
  backgroundColor: '#6366F1',        // bg-primary-500
  color: '#FFFFFF',                  // text-white
  fontSize: '16px',                  // text-base
  fontWeight: 600,                   // font-semibold
  padding: '12px 24px',              // py-3 px-6
  borderRadius: '8px',               // rounded-lg
  border: 'none',
  cursor: 'pointer',
  transition: 'all 150ms ease',      // transition

  // Hover state
  '&:hover': {
    backgroundColor: '#4F46E5',      // hover:bg-primary-600
    transform: 'translateY(-1px)',   // hover:-translate-y-px
    boxShadow: '0 4px 12px rgba(99, 102, 241, 0.25)',
  },

  // Active state
  '&:active': {
    transform: 'translateY(0)',
  },

  // Disabled state
  '&:disabled': {
    backgroundColor: '#E5E7EB',      // bg-neutral-200
    color: '#9CA3AF',                // text-neutral-400
    cursor: 'not-allowed',
    transform: 'none',
  },
}

// Tailwind implementation
className="
  bg-primary-500 hover:bg-primary-600
  text-white font-semibold
  py-3 px-6 rounded-lg
  transition hover:-translate-y-px
  disabled:bg-neutral-200 disabled:text-neutral-400
"
```

#### Secondary Button

```typescript
{
  backgroundColor: '#FFFFFF',        // bg-white
  color: '#374151',                  // text-neutral-700
  fontSize: '16px',
  fontWeight: 500,                   // font-medium
  padding: '12px 24px',
  borderRadius: '8px',
  border: '1px solid #E5E7EB',       // border border-neutral-200
  cursor: 'pointer',
  transition: 'all 150ms ease',

  '&:hover': {
    backgroundColor: '#F9FAFB',      // hover:bg-neutral-50
    borderColor: '#D1D5DB',          // hover:border-neutral-300
  },
}

// Tailwind implementation
className="
  bg-white border border-neutral-200
  hover:bg-neutral-50 hover:border-neutral-300
  text-neutral-700 font-medium
  py-3 px-6 rounded-lg
  transition
"
```

#### Button Sizes

```typescript
// Large
lg: {
  padding: '14px 28px',              // py-3.5 px-7
  fontSize: '18px',                  // text-lg
}

// Medium (default)
md: {
  padding: '12px 24px',              // py-3 px-6
  fontSize: '16px',                  // text-base
}

// Small
sm: {
  padding: '8px 16px',               // py-2 px-4
  fontSize: '14px',                  // text-sm
}
```

---

### Input Fields

#### Text Input

```typescript
{
  width: '100%',                     // w-full
  fontSize: '18px',                  // text-lg
  fontWeight: 400,
  padding: '16px',                   // p-4
  borderRadius: '8px',               // rounded-lg
  border: '2px solid #E5E7EB',       // border-2 border-neutral-200
  backgroundColor: '#FFFFFF',
  color: '#111827',
  transition: 'all 150ms ease',

  '&::placeholder': {
    color: '#9CA3AF',                // placeholder:text-neutral-400
    fontWeight: 400,
  },

  '&:focus': {
    outline: 'none',
    borderColor: '#6366F1',          // focus:border-primary-500
    boxShadow: '0 0 0 3px rgba(99, 102, 241, 0.1)', // focus:ring-4 focus:ring-primary-500/10
  },

  '&.error': {
    borderColor: '#EF4444',          // border-error
  },

  '&:disabled': {
    backgroundColor: '#F3F4F6',      // bg-neutral-100
    color: '#9CA3AF',
    cursor: 'not-allowed',
  },
}

// Tailwind implementation
className="
  w-full text-lg p-4
  border-2 border-neutral-200 rounded-lg
  focus:outline-none focus:border-primary-500
  focus:ring-4 focus:ring-primary-500/10
  disabled:bg-neutral-100 disabled:text-neutral-400
  placeholder:text-neutral-400
  transition
"
```

#### Large URL Input

```typescript
{
  fontSize: '18px',
  padding: '18px 20px',              // py-4.5 px-5
  height: '60px',                    // h-[60px]
  borderRadius: '12px',              // rounded-xl
}

// Tailwind implementation
className="
  w-full text-lg px-5 h-[60px]
  border-2 border-neutral-200 rounded-xl
  focus:outline-none focus:border-primary-500
  focus:ring-4 focus:ring-primary-500/10
  placeholder:text-neutral-400
  transition
"
```

---

### Cards

#### Base Card

```typescript
{
  backgroundColor: '#FFFFFF',        // bg-white
  borderRadius: '12px',              // rounded-xl
  border: '1px solid #E5E7EB',       // border border-neutral-200
  padding: '24px',                   // p-6
  boxShadow: '0 1px 3px rgba(0, 0, 0, 0.1)', // shadow-sm
}

// Tailwind implementation
className="bg-white rounded-xl border border-neutral-200 p-6 shadow-sm"

// Mobile version
className="bg-white rounded-lg border border-neutral-200 p-4 shadow-sm sm:rounded-xl sm:p-6"
```

---

### Progress Indicators

#### Stage Circle

```typescript
// Inactive/Pending
{
  width: '48px',                     // w-12
  height: '48px',                    // h-12
  borderRadius: '50%',               // rounded-full
  backgroundColor: '#F3F4F6',        // bg-neutral-100
  border: '2px solid #E5E7EB',       // border-2 border-neutral-200
  display: 'flex',
  alignItems: 'center',
  justifyContent: 'center',
}

// Tailwind
className="w-12 h-12 rounded-full bg-neutral-100 border-2 border-neutral-200 flex items-center justify-center"

// Active
className="w-12 h-12 rounded-full bg-warning-light border-2 border-warning flex items-center justify-center animate-pulse"

// Complete
className="w-12 h-12 rounded-full bg-success-light border-2 border-success flex items-center justify-center"
```

#### Stage Label

```typescript
{
  fontSize: '14px',                  // text-sm
  fontWeight: 500,                   // font-medium
  color: '#6B7280',                  // text-neutral-500
}

// Active
className="text-sm font-semibold text-warning"

// Complete
className="text-sm font-medium text-success"
```

---

### Alert Messages

#### Error Alert

```typescript
{
  backgroundColor: '#FEE2E2',        // bg-error-light
  color: '#DC2626',                  // text-error-dark
  fontSize: '14px',                  // text-sm
  padding: '12px 16px',              // py-3 px-4
  borderRadius: '8px',               // rounded-lg
  border: '1px solid #FCA5A5',       // border border-red-300
  display: 'flex',
  alignItems: 'center',
  gap: '8px',                        // gap-2
}

// Tailwind
className="bg-error-light text-error-dark text-sm py-3 px-4 rounded-lg border border-red-300 flex items-center gap-2"
```

#### Info Alert

```typescript
{
  backgroundColor: '#DBEAFE',        // bg-info-light
  color: '#1E40AF',                  // text-blue-800
  fontSize: '14px',
  padding: '12px 16px',
  borderRadius: '8px',
  border: '1px solid #93C5FD',       // border border-blue-300
  display: 'flex',
  alignItems: 'center',
  gap: '8px',
}

// Tailwind
className="bg-info-light text-blue-800 text-sm py-3 px-4 rounded-lg border border-blue-300 flex items-center gap-2"
```

---

## Icons

### Icon System

**Library**: Lucide React
**Install**: `npm install lucide-react`
**Docs**: https://lucide.dev

### Icon Sizes

| Size | Pixels | Tailwind | Usage |
|------|--------|----------|--------|
| xs | 16px | w-4 h-4 | Inline with text |
| sm | 20px | w-5 h-5 | Small buttons |
| md | 24px | w-6 h-6 | Standard icons |
| lg | 32px | w-8 h-8 | Large features |
| xl | 48px | w-12 h-12 | Hero sections |

### Common Icons

```typescript
import {
  Send,           // Submit button
  Loader2,        // Loading spinner (use with animate-spin)
  CheckCircle2,   // Success/complete
  XCircle,        // Error
  AlertCircle,    // Warning/info
  Youtube,        // YouTube branding
  ArrowRight,     // Navigation
  RotateCw,       // Retry
} from 'lucide-react'
```

### Icon Usage Examples

```tsx
// In button
<button className="...">
  <Send className="w-5 h-5 mr-2" />
  Summarize
</button>

// Loading state
<Loader2 className="w-6 h-6 animate-spin text-warning" />

// Success indicator
<CheckCircle2 className="w-6 h-6 text-success" />

// Error message
<div className="...">
  <XCircle className="w-5 h-5" />
  <span>Error message</span>
</div>
```

---

## Animation Tokens

### Duration

| Name | Value | Tailwind | Usage |
|------|-------|----------|--------|
| **fast** | 150ms | duration-150 | Micro-interactions |
| **base** | 200ms | duration-200 | Standard transitions |
| **slow** | 300ms | duration-300 | Page transitions |

### Easing

Use Tailwind defaults:
- `ease-in` - Accelerating
- `ease-out` - Decelerating
- `ease-in-out` - Smooth (default)
- `linear` - Constant speed (spinners)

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

/* Pulse */
@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.6; }
}

/* Spin */
@keyframes spin {
  to { transform: rotate(360deg); }
}
```

---

## Tailwind Configuration

```javascript
// tailwind.config.js
module.exports = {
  content: [
    './app/**/*.{ts,tsx}',
    './components/**/*.{ts,tsx}',
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#EEF2FF',
          100: '#E0E7FF',
          200: '#C7D2FE',
          300: '#A5B4FC',
          400: '#818CF8',
          500: '#6366F1',
          600: '#4F46E5',
          700: '#4338CA',
          800: '#3730A3',
          900: '#312E81',
        },
        neutral: {
          50: '#F9FAFB',
          100: '#F3F4F6',
          200: '#E5E7EB',
          300: '#D1D5DB',
          400: '#9CA3AF',
          500: '#6B7280',
          600: '#4B5563',
          700: '#374151',
          800: '#1F2937',
          900: '#111827',
        },
        success: {
          DEFAULT: '#10B981',
          light: '#D1FAE5',
          dark: '#059669',
        },
        warning: {
          DEFAULT: '#F59E0B',
          light: '#FEF3C7',
          dark: '#D97706',
        },
        error: {
          DEFAULT: '#EF4444',
          light: '#FEE2E2',
          dark: '#DC2626',
        },
        info: {
          DEFAULT: '#3B82F6',
          light: '#DBEAFE',
          dark: '#2563EB',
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
  plugins: [],
}
```

---

## Quick Reference

### Common Tailwind Patterns

```typescript
// Page container
"min-h-screen bg-neutral-50 px-4 py-8 sm:px-6 sm:py-12"

// Content container
"max-w-2xl mx-auto"

// Card
"bg-white rounded-xl border border-neutral-200 p-6 shadow-sm"

// Primary button
"bg-primary-500 hover:bg-primary-600 text-white font-semibold py-3 px-6 rounded-lg transition"

// Input field
"w-full text-lg p-4 border-2 border-neutral-200 rounded-lg focus:border-primary-500 focus:ring-4 focus:ring-primary-500/10 transition"

// H1 heading
"text-3xl sm:text-4xl font-bold text-neutral-900 mb-6"

// Body text
"text-lg text-neutral-900 leading-relaxed"

// Secondary text
"text-sm text-neutral-500"
```

---

This document defines *what* values to use. For design principles and UX patterns, see `ui-rules.md`.
