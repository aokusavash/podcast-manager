# UI Rules

This document defines the design principles, UX patterns, and component behaviors for the podcast manager application.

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

## Layout Principles

### Page Structure

**Phase 1 uses a simple centered layout:**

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

### Layout Guidelines

- **Keep it centered**: All content should be centered horizontally
- **Limit width**: Max 672px for forms, 768px for summaries
- **Maintain margins**: 16px (mobile) to 24px (desktop)
- **Vertical rhythm**: Consistent spacing between sections (32px+)
- **Avoid clutter**: One primary action per screen

---

## Responsive Design Strategy

### Mobile-First Approach

Start with mobile styles, enhance for larger screens.

**Mobile Priorities (< 640px):**
- Stack elements vertically
- Larger touch targets (min 44px)
- Smaller text sizes
- Reduced padding
- Full-width buttons

**Desktop Enhancements (≥ 640px):**
- Centered layout with max-width
- Larger typography
- More generous padding
- Horizontal button layouts (if needed)

### Breakpoint Usage

Phase 1 uses only **two breakpoints**:
- `mobile`: < 640px
- `desktop`: ≥ 640px

**Don't create intermediate breakpoints** unless absolutely necessary.

---

## Component Behavior Patterns

### Buttons

**Primary Button (Call-to-Action):**
- Use for main actions: "Summarize", "Submit"
- Only ONE primary button per screen
- Should be visually prominent
- Hover: Slight lift + shadow increase
- Active: Return to baseline (pressed effect)
- Disabled: Grayed out, no hover effects

**Secondary Button:**
- Use for less important actions: "Try Another", "Cancel"
- Multiple secondary buttons are OK
- Subtle styling compared to primary
- Hover: Light background change

**Button Sizing:**
- Large: Primary CTAs on landing page
- Medium: Standard actions
- Small: Inline actions (future phases)

### Input Fields

**Text Inputs:**
- Always full-width on mobile
- Clear placeholder text
- Focus: Border color change + subtle ring
- Error: Red border + error message below
- Disabled: Grayed background, no cursor

**URL Input (Phase 1 specific):**
- Large size (60px height) for prominence
- Monospace font for URL display (optional)
- Validate on submit, not on every keystroke

### Cards

**Base Card:**
- White background with subtle border
- Gentle shadow for depth
- Rounded corners (12px)
- Padding: 16px mobile, 24px desktop

**Hover Cards (future phases):**
- Only for clickable/interactive cards
- Slight lift + shadow increase on hover
- Clear cursor change

### Progress Indicators

**3-Stage Indicator (Fetching → Transcribing → Summarizing):**
- Show all three stages at once
- Clearly indicate: pending, active, complete
- Active stage: Animated (pulse or spinner)
- Complete stage: Checkmark or color change
- Don't hide completed stages

**Progress Display Rules:**
- Center on screen
- Use icons or circles for each stage
- Label each stage clearly
- Maintain equal spacing between stages

### Summary Display

**Bullet Points:**
- Custom styled bullets (not default `<ul>`)
- Generous spacing between items (16px+)
- Large, readable text (18px)
- High contrast for scannability
- Color-coded bullet points (optional accent)

**Summary Container:**
- Wider than input (768px max)
- Card-style presentation
- Clear visual hierarchy

### Alerts / Messages

**Error Messages:**
- Red background with red text
- Icon + text for clarity
- Positioned near relevant input
- Dismissible (with X) or auto-dismiss

**Info Messages:**
- Blue background with blue text
- For helpful tips or guidance
- Not alarming, just informative

**Success Messages:**
- Green background (if needed in future)
- Brief, celebratory

---

## Interaction Patterns

### Form Submission

1. User enters URL
2. Click "Summarize" button
3. Button becomes disabled (prevent double-submit)
4. Form transitions to progress view
5. Progress indicators update in real-time
6. Summary appears with smooth transition

### State Transitions

**Smooth transitions between states:**
- Landing → Processing: Fade form, show progress
- Processing → Complete: Fade progress, slide in summary
- Use 200-300ms transitions
- Avoid jarring cuts

### Error Handling

**Graceful degradation:**
- Show clear error message
- Suggest solutions ("Check URL format", "Try again")
- Keep user input (don't clear the form)
- Provide "Try Again" button
- Log errors for debugging (don't show stack traces)

---

## Accessibility Guidelines

### Keyboard Navigation

- All interactive elements must be keyboard accessible
- Logical tab order (top to bottom, left to right)
- Visible focus indicators (outline or ring)
- Skip to main content link (if header added in future)
- Enter key submits forms

### Screen Readers

**Semantic HTML:**
- Use `<button>` for buttons (not `<div>` with onClick)
- Use `<input>` with proper `type` attribute
- Use `<label>` for all form inputs
- Use heading hierarchy (`<h1>`, `<h2>`, etc.)

**ARIA Attributes:**
- `aria-label` for icon-only buttons
- `aria-live="polite"` for status updates
- `aria-busy="true"` during processing
- `aria-describedby` for input error messages

### Color Contrast

- All text meets WCAG AA standards (4.5:1 minimum)
- Don't rely solely on color to convey information
- Use icons + text for status indicators
- Test with grayscale filter

### Focus States

**All interactive elements need visible focus:**
- Use outline or ring effect
- Don't remove outlines with `outline: none` without replacement
- Focus indicators should be 2px minimum
- Color should be distinct from non-focused state

---

## Animation Guidelines

### When to Animate

✅ **Use animations for:**
- Button hover/active states (subtle)
- Input focus transitions
- Progress indicators (spinning, pulsing)
- State transitions (fade, slide)
- Success/error messages (slide in)
- Summary appearing (fade in)

❌ **Don't animate:**
- Text content rendering
- Static page elements
- Background decorations
- Continuous/infinite animations (except progress indicators)

### Animation Principles

**Keep it fast:**
- Micro-interactions: 150ms
- Standard transitions: 200ms
- Page transitions: 300ms max

**Use easing:**
- `ease-in-out` for most transitions
- `ease-out` for entering elements
- `ease-in` for exiting elements
- `linear` for spinners/continuous animations

**Respect user preferences:**
- Check `prefers-reduced-motion` media query
- Disable decorative animations if user prefers reduced motion
- Keep functional animations (progress indicators) but simplify

---

## Component State Matrix

| Component | Default | Hover | Active | Focus | Disabled | Error |
|-----------|---------|-------|--------|-------|----------|-------|
| **Primary Button** | Solid color | Darker + shadow | Pressed (no lift) | Ring outline | Gray, no pointer | - |
| **Secondary Button** | Outlined | Light fill | Pressed | Ring outline | Gray | - |
| **Text Input** | Outlined | - | - | Border + ring | Gray background | Red border |
| **Card** | Subtle border | - | - | - | - | - |
| **Link** | Colored text | Underline | - | Ring outline | Grayed out | - |

---

## Content Guidelines

### Microcopy

**Be clear and concise:**
- Button text: Action verbs ("Summarize", "Try Another")
- Placeholder: Describe expected input ("https://youtube.com/watch?v=...")
- Error messages: Explain problem + solution
- Success messages: Brief confirmation

**Examples:**

Good:
- "Enter a YouTube URL to get started"
- "This doesn't look like a YouTube URL. Please try again."

Bad:
- "Input required"
- "Error: Invalid input"

### Empty States

**Landing page is an empty state:**
- Clear headline explaining the purpose
- Subtext with brief instructions
- Prominent input field
- Inviting CTA button

**Error states should help recovery:**
- Icon + message
- Suggested action
- Don't blame the user

---

## Page States (Phase 1)

### 1. Landing State

**What's visible:**
- Logo/branding (subtle, top-left)
- Headline: "Get podcast insights in seconds"
- Subtext: "Paste a YouTube URL below"
- Large URL input field
- Primary "Summarize" button

**User can:**
- Paste or type URL
- Click Summarize
- Tab through elements

### 2. Processing State

**What's visible:**
- Logo (same position)
- "Processing your video..." heading
- 3-stage progress indicator
- Current stage highlighted and animated

**User can:**
- Watch progress (no interaction needed)
- Wait patiently

**Don't show:**
- Input form (hide it during processing)
- Cancel button (too complex for Phase 1)

### 3. Summary Display State

**What's visible:**
- Logo
- "Summary" heading
- Bullet point list of insights
- "Summarize Another" secondary button

**User can:**
- Read summary
- Click to start over
- (Future: Copy, share, save)

### 4. Error State

**What's visible:**
- Logo
- Error message with icon
- Suggested solution
- "Try Again" button
- Keep the URL input visible (pre-filled)

**User can:**
- Edit URL
- Try again
- Start fresh

---

## Visual Hierarchy

### Importance Levels

**Level 1 - Primary Action:**
- Largest button
- Highest contrast color
- Most prominent position

**Level 2 - Content:**
- Large, readable text
- High contrast
- Ample spacing

**Level 3 - Secondary Actions:**
- Smaller buttons
- Subtle styling
- Less prominent position

**Level 4 - Metadata:**
- Small text
- Lower contrast
- Supporting information

### Example Hierarchy (Landing Page):

1. **Most important**: "Summarize" button
2. **Second**: URL input field
3. **Third**: Headline text
4. **Fourth**: Subtext / instructions
5. **Least**: Logo/branding

---

## Consistency Rules

### Maintain Consistency In:

- **Spacing**: Use the spacing scale systematically
- **Colors**: Use defined color tokens only
- **Typography**: Stick to type scale
- **Borders**: Same radius for similar elements
- **Shadows**: Use shadow scale consistently
- **Animations**: Same duration for similar actions

### Create Patterns:

- All buttons should behave the same way
- All inputs should have same focus behavior
- All error messages should look identical
- All transitions should feel similar

---

## Future-Proofing (Phases 2 & 3)

### Design Decisions That Scale:

**For Phase 2 (Playlists):**
- Card design works for displaying multiple summaries
- Can add navigation without redesigning
- Color system supports new UI elements

**For Phase 3 (Speaker Profiles):**
- Typography scale works for longer content
- Layout accommodates new sections
- Component patterns are reusable

### Don't Optimize For:

- Features that don't exist yet
- Complex navigation (not needed in Phase 1)
- Advanced interactions (keep it simple)

---

## Testing Checklist

Before considering a UI complete:

### Functionality
- [ ] All interactive elements are keyboard accessible
- [ ] Tab order is logical
- [ ] Enter key submits forms
- [ ] Escape key closes modals (if any)

### Visual
- [ ] Looks good on mobile (375px width minimum)
- [ ] Looks good on desktop (1280px+ width)
- [ ] Focus states are visible
- [ ] Hover states work correctly
- [ ] Text is readable at all sizes

### Accessibility
- [ ] Color contrast passes WCAG AA
- [ ] Screen reader announces all content
- [ ] All images have alt text (if any)
- [ ] Form inputs have labels
- [ ] Error messages are associated with inputs

### Performance
- [ ] Animations don't feel janky
- [ ] Page loads quickly
- [ ] No layout shift during load

---

## Quick Decision Framework

When designing a new UI element, ask:

1. **Is it necessary?** (Minimalism principle)
2. **Does it follow existing patterns?** (Consistency)
3. **Can users understand it immediately?** (Clarity)
4. **Is it accessible?** (Inclusivity)
5. **Does it scale to future phases?** (Future-proofing)

If "no" to any of these, reconsider the design.

---

## Implementation Priorities

### Must Have:
- Keyboard accessibility
- Mobile responsiveness
- Clear error states
- Proper focus indicators

### Nice to Have:
- Subtle animations
- Enhanced hover states
- Loading skeletons
- Empty state illustrations

### Don't Need (Phase 1):
- Dark mode
- Themes/customization
- Complex transitions
- Advanced animations

---

This document focuses on *how* to design. For specific visual values (colors, sizes, etc.), see `theme-rules.md`.
