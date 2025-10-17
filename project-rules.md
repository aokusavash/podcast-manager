# Project Rules

This document defines the coding standards, file organization, and development practices for the podcast manager project. These rules ensure the codebase remains AI-first: modular, scalable, and easy to understand.

---

## Core Principles

### AI-First Development

This codebase is optimized for AI readability and collaboration:

1. **Maximum File Length**: No file should exceed **500 lines**
   - AI tools process shorter files more effectively
   - Easier to understand and maintain
   - Forces good modularity
   - If a file approaches 500 lines, split it into smaller modules

2. **Clear File Purpose**: Every file has one clear responsibility
   - Easy to locate functionality
   - Reduces cognitive load
   - Simplifies refactoring

3. **Comprehensive Documentation**: All files and functions are documented
   - File headers explain contents
   - Functions use JSDoc/TSDoc
   - Complex logic has inline comments

4. **Descriptive Naming**: Names reveal intent
   - No abbreviations unless standard (e.g., `URL`, `API`)
   - Function names describe what they do
   - Variable names describe what they hold

5. **Flat Structure**: Avoid deep nesting
   - Maximum 3 levels of directory nesting where possible
   - Use clear naming instead of hierarchy
   - Easier to navigate and understand

---

## Directory Structure

### Overview

```
podcast-manager/
├── app/                          # Next.js 14 App Router
│   ├── layout.tsx               # Root layout (metadata, fonts)
│   ├── page.tsx                 # Home page (URL input + results)
│   ├── globals.css              # Global styles (Tailwind imports)
│   └── api/                     # API routes
│       ├── summarize/
│       │   └── route.ts         # POST - Create summarization job
│       └── status/
│           └── [jobId]/
│               └── route.ts     # GET - Job status polling
├── components/                   # React components
│   ├── ui/                      # ShadCN UI primitives
│   │   ├── button.tsx
│   │   ├── input.tsx
│   │   ├── card.tsx
│   │   └── alert.tsx
│   ├── UrlInputForm.tsx         # URL input + submit
│   ├── ProcessingStatus.tsx     # Progress indicator
│   └── SummaryDisplay.tsx       # Summary results
├── lib/                         # Utility functions & services
│   ├── youtube.ts               # YouTube transcript fetching
│   ├── openai.ts                # OpenAI client & prompts
│   ├── jobs.ts                  # Job state management
│   ├── validation.ts            # Input validation (Zod schemas)
│   └── utils.ts                 # General utilities (cn, etc.)
├── types/                       # TypeScript type definitions
│   ├── index.ts                 # Shared types
│   ├── api.ts                   # API request/response types
│   └── job.ts                   # Job-related types
├── config/                      # Configuration files
│   └── constants.ts             # App constants
├── .env.local                   # Environment variables (gitignored)
├── .env.example                 # Example env vars (committed)
├── .gitignore
├── tailwind.config.js
├── tsconfig.json
├── next.config.js
├── package.json
└── README.md
```

### Directory Purposes

#### `app/` - Next.js App Router
- **Pages**: Each `page.tsx` is a route
- **Layouts**: `layout.tsx` wraps child routes
- **API Routes**: `route.ts` files in `api/` directory
- **Convention**: Use Server Components by default, Client Components (`'use client'`) when needed

#### `components/` - React Components
- **UI Components** (`components/ui/`): ShadCN primitives, reusable across app
- **Feature Components** (`components/`): Specific to our app (UrlInputForm, etc.)
- **Organization**: One component per file
- **Colocation**: Keep related components together

#### `lib/` - Business Logic & Utilities
- **Services**: External API clients (YouTube, OpenAI)
- **Utilities**: Helper functions
- **State Management**: Job state, caching
- **Validation**: Zod schemas for data validation

#### `types/` - TypeScript Definitions
- **Shared Types**: Used across multiple files
- **API Types**: Request/response interfaces
- **Domain Types**: Job, Summary, etc.

#### `config/` - Configuration
- **Constants**: App-wide constants
- **Environment**: Type-safe env variable access

---

## File Naming Conventions

### Components (React)

```typescript
// PascalCase for component files
UrlInputForm.tsx
ProcessingStatus.tsx
SummaryDisplay.tsx

// UI primitives (ShadCN)
button.tsx
input.tsx
card.tsx
```

**Rules**:
- PascalCase for all React component files
- Match component name to file name
- Use `.tsx` extension (TypeScript + JSX)

### Utilities & Services

```typescript
// camelCase for utility files
youtube.ts
openai.ts
validation.ts
utils.ts
```

**Rules**:
- camelCase for non-component TypeScript files
- Use `.ts` extension (no JSX)
- Descriptive names that indicate purpose

### API Routes

```typescript
// Next.js API route files
route.ts

// Directory structure provides the endpoint
app/api/summarize/route.ts         → /api/summarize
app/api/status/[jobId]/route.ts    → /api/status/:jobId
```

**Rules**:
- Always named `route.ts`
- Directory structure defines the URL path
- Use `[param]` for dynamic routes

### Type Definitions

```typescript
// camelCase for type files
index.ts
api.ts
job.ts
```

**Rules**:
- camelCase for type definition files
- Group related types in same file
- Export all types as named exports

### Configuration Files

```typescript
// Standard names (kebab-case where applicable)
tailwind.config.js
next.config.js
tsconfig.json

// Custom config
constants.ts
```

---

## File Header Documentation

Every file must have a header comment explaining its purpose.

### Component Files

```typescript
/**
 * UrlInputForm Component
 *
 * Renders the URL input field and submit button for the podcast summarization tool.
 * Handles URL validation and form submission.
 *
 * Features:
 * - YouTube URL validation
 * - Form state management
 * - Error display
 * - Disabled state during processing
 */

'use client'

import { useState } from 'react'
import { Button } from '@/components/ui/button'
// ... rest of component
```

### Utility/Service Files

```typescript
/**
 * YouTube Transcript Service
 *
 * Handles fetching transcripts from YouTube videos using the youtube-transcript package.
 * Provides functions for:
 * - Extracting video IDs from URLs
 * - Fetching transcripts
 * - Error handling for missing/private videos
 */

import { YoutubeTranscript } from 'youtube-transcript'
// ... rest of file
```

### API Route Files

```typescript
/**
 * Summarize API Route
 *
 * POST /api/summarize
 *
 * Creates a new summarization job for a YouTube video.
 * Returns a job ID that can be used to poll for status.
 *
 * Request Body:
 * - url: string - YouTube video URL
 *
 * Response:
 * - jobId: string - Unique identifier for polling
 * - status: 'pending' - Initial job status
 */

import { NextRequest, NextResponse } from 'next/server'
// ... rest of route
```

### Type Definition Files

```typescript
/**
 * Job Type Definitions
 *
 * Defines TypeScript interfaces and types for summarization jobs.
 * Used across API routes, components, and utilities.
 */

export interface SummarizationJob {
  id: string
  status: 'fetching' | 'transcribing' | 'summarizing' | 'complete' | 'error'
  // ... rest of interface
}
```

---

## Function Documentation (JSDoc/TSDoc)

All exported functions must have JSDoc comments.

### Standard Function Documentation

```typescript
/**
 * Extracts the video ID from a YouTube URL.
 *
 * Supports multiple URL formats:
 * - https://www.youtube.com/watch?v=VIDEO_ID
 * - https://youtu.be/VIDEO_ID
 * - https://www.youtube.com/watch?v=VIDEO_ID&t=123s
 *
 * @param url - The YouTube URL to parse
 * @returns The extracted video ID, or null if invalid
 *
 * @example
 * ```typescript
 * extractVideoId('https://youtube.com/watch?v=abc123')
 * // Returns: 'abc123'
 * ```
 */
export function extractVideoId(url: string): string | null {
  // Implementation
}
```

### Async Function Documentation

```typescript
/**
 * Fetches the transcript for a YouTube video.
 *
 * @param videoId - The YouTube video ID
 * @returns Promise that resolves to transcript segments
 * @throws {Error} If transcript is not available or video is private
 *
 * @example
 * ```typescript
 * const transcript = await fetchTranscript('abc123')
 * console.log(transcript[0].text)
 * ```
 */
export async function fetchTranscript(
  videoId: string
): Promise<TranscriptSegment[]> {
  // Implementation
}
```

### React Component Props Documentation

```typescript
/**
 * Props for the UrlInputForm component
 */
export interface UrlInputFormProps {
  /** Callback fired when form is submitted with valid URL */
  onSubmit: (url: string) => void

  /** Whether the form is currently disabled (processing) */
  isDisabled?: boolean

  /** Error message to display below input */
  error?: string
}

/**
 * URL Input Form Component
 *
 * @param props - Component props
 * @returns Rendered form component
 */
export function UrlInputForm({
  onSubmit,
  isDisabled = false,
  error,
}: UrlInputFormProps) {
  // Implementation
}
```

---

## Code Organization Standards

### Component Structure

Components should follow this order:

```typescript
/**
 * File header comment
 */

// 1. Imports (grouped)
import React from 'react'                    // External dependencies
import { useState, useEffect } from 'react'

import { Button } from '@/components/ui/button'  // Internal UI components

import { extractVideoId } from '@/lib/youtube'   // Internal utilities

import type { UrlInputFormProps } from '@/types' // Type imports

// 2. Type definitions (if not in separate file)
interface FormState {
  url: string
  error: string | null
}

// 3. Constants (component-specific)
const MAX_URL_LENGTH = 500
const YOUTUBE_URL_PATTERN = /^https?:\/\/(www\.)?youtube\.com/

// 4. Main component
export function UrlInputForm({
  onSubmit,
  isDisabled = false,
  error,
}: UrlInputFormProps) {
  // 4a. Hooks (grouped by type)
  const [formState, setFormState] = useState<FormState>({
    url: '',
    error: null,
  })

  // 4b. Derived values
  const isValidUrl = formState.url.length > 0 && !formState.error

  // 4c. Effects
  useEffect(() => {
    // Effect logic
  }, [])

  // 4d. Event handlers
  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault()
    // Handle submit
  }

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    // Handle change
  }

  // 4e. Render
  return (
    // JSX
  )
}

// 5. Helper components (if small and related)
function ErrorMessage({ message }: { message: string }) {
  return <div className="text-error text-sm">{message}</div>
}
```

### Utility File Structure

```typescript
/**
 * File header comment
 */

// 1. Imports
import { z } from 'zod'

// 2. Types & Constants
const VIDEO_ID_REGEX = /[a-zA-Z0-9_-]{11}/

// 3. Main exports (most important first)
export function extractVideoId(url: string): string | null {
  // Implementation
}

export async function fetchTranscript(videoId: string) {
  // Implementation
}

// 4. Helper functions (private, not exported)
function sanitizeUrl(url: string): string {
  // Implementation
}
```

### API Route Structure

```typescript
/**
 * File header comment
 */

// 1. Imports
import { NextRequest, NextResponse } from 'next/server'
import { z } from 'zod'

import { createJob } from '@/lib/jobs'
import { extractVideoId } from '@/lib/youtube'

// 2. Validation schemas
const requestSchema = z.object({
  url: z.string().url(),
})

// 3. HTTP method handlers
export async function POST(request: NextRequest) {
  try {
    // 3a. Parse and validate input
    const body = await request.json()
    const { url } = requestSchema.parse(body)

    // 3b. Business logic
    const videoId = extractVideoId(url)
    if (!videoId) {
      return NextResponse.json(
        { error: 'Invalid YouTube URL' },
        { status: 400 }
      )
    }

    const job = await createJob(videoId)

    // 3c. Return response
    return NextResponse.json({
      jobId: job.id,
      status: job.status,
    })
  } catch (error) {
    // 3d. Error handling
    console.error('API Error:', error)
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    )
  }
}

// 4. Other HTTP methods (if needed)
export async function GET(request: NextRequest) {
  // Implementation
}
```

---

## TypeScript Standards

### Strict Mode

Always use strict mode in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true
  }
}
```

### Type Definitions

```typescript
// ✅ Good: Use interfaces for object shapes
export interface SummarizationJob {
  id: string
  status: JobStatus
  videoId: string
}

// ✅ Good: Use type for unions and primitives
export type JobStatus = 'fetching' | 'transcribing' | 'summarizing' | 'complete' | 'error'

// ❌ Bad: Don't use any
function processData(data: any) { } // Bad

// ✅ Good: Use unknown and type guards
function processData(data: unknown) {
  if (typeof data === 'string') {
    // Now TypeScript knows data is a string
  }
}
```

### Naming Conventions

```typescript
// Interfaces and Types: PascalCase
interface UserProfile { }
type ApiResponse = { }

// Functions and variables: camelCase
const fetchUserData = () => { }
let isLoading = false

// Constants: SCREAMING_SNAKE_CASE (for true constants)
const MAX_RETRIES = 3
const API_BASE_URL = 'https://api.example.com'

// Enums: PascalCase (keys also PascalCase)
enum JobStatus {
  Pending = 'pending',
  Processing = 'processing',
  Complete = 'complete',
}
```

### Props Interfaces

```typescript
// ✅ Good: Named ComponentNameProps
export interface UrlInputFormProps {
  onSubmit: (url: string) => void
  isDisabled?: boolean
}

export function UrlInputForm(props: UrlInputFormProps) {
  // Implementation
}

// ❌ Bad: Generic names
interface Props { }  // Too generic
interface IUrlInputForm { }  // Don't use I prefix
```

---

## React/Next.js Standards

### Component Types

```typescript
// ✅ Server Component (default in Next.js 14 App Router)
// No 'use client' directive needed
export function StaticContent() {
  // Can fetch data directly
  // Cannot use hooks or browser APIs
  return <div>Static content</div>
}

// ✅ Client Component (needs interactivity)
'use client'

export function InteractiveForm() {
  // Can use useState, useEffect, etc.
  const [value, setValue] = useState('')
  return <input value={value} onChange={(e) => setValue(e.target.value)} />
}
```

### Hooks Rules

```typescript
// ✅ Good: Hooks at top level
function MyComponent() {
  const [count, setCount] = useState(0)
  const [name, setName] = useState('')

  // ... rest of component
}

// ❌ Bad: Conditional hooks
function MyComponent() {
  if (condition) {
    const [count, setCount] = useState(0)  // NEVER do this!
  }
}

// ✅ Good: All dependencies in array
useEffect(() => {
  fetchData(userId)
}, [userId])  // userId is in dependency array

// ❌ Bad: Missing dependencies
useEffect(() => {
  fetchData(userId)
}, [])  // userId should be in array!
```

### Event Handlers

```typescript
// ✅ Good: Prefix with 'handle'
const handleSubmit = (e: React.FormEvent) => { }
const handleChange = (value: string) => { }
const handleClick = () => { }

// ❌ Bad: Generic names
const submit = () => { }
const onChange = () => { }
```

### Boolean Props

```typescript
// ✅ Good: Use is/has/should prefix
interface ButtonProps {
  isLoading: boolean
  hasError: boolean
  shouldAutoFocus: boolean
}

// ❌ Bad: No prefix
interface ButtonProps {
  loading: boolean  // Ambiguous
  error: boolean    // Could be error state or has error
}
```

---

## Import/Export Rules

### Import Order

Organize imports in this order:

```typescript
// 1. External dependencies (React, Next.js, third-party)
import React from 'react'
import { useState, useEffect } from 'react'
import { NextRequest } from 'next/server'

// 2. Internal UI components (from components/)
import { Button } from '@/components/ui/button'
import { UrlInputForm } from '@/components/UrlInputForm'

// 3. Internal utilities/services (from lib/)
import { extractVideoId } from '@/lib/youtube'
import { summarizeTranscript } from '@/lib/openai'

// 4. Types (type imports)
import type { SummarizationJob } from '@/types/job'
import type { ApiResponse } from '@/types/api'

// 5. Styles (if needed)
import styles from './Component.module.css'
```

### Named vs Default Exports

```typescript
// ✅ Prefer named exports (better for refactoring)
export function UrlInputForm() { }
export function ProcessingStatus() { }

// ✅ Use for components
import { UrlInputForm } from '@/components/UrlInputForm'

// ⚠️ Use default exports sparingly
// Only for Next.js pages and layouts (when required)
export default function Page() { }
```

### Path Aliases

Use `@/` alias for imports:

```typescript
// ✅ Good: Use alias
import { Button } from '@/components/ui/button'
import { extractVideoId } from '@/lib/youtube'

// ❌ Bad: Relative paths
import { Button } from '../../../components/ui/button'
import { extractVideoId } from '../../lib/youtube'
```

---

## Error Handling

### API Routes

```typescript
export async function POST(request: NextRequest) {
  try {
    // Main logic
    const data = await processRequest()
    return NextResponse.json({ success: true, data })
  } catch (error) {
    // Log full error for debugging
    console.error('API Error:', error)

    // Return generic error to client (don't expose internals)
    return NextResponse.json(
      { success: false, error: 'Internal server error' },
      { status: 500 }
    )
  }
}
```

### Components

```typescript
function MyComponent() {
  const [error, setError] = useState<string | null>(null)

  const handleAction = async () => {
    try {
      setError(null)
      await performAction()
    } catch (err) {
      // Set user-friendly error message
      setError('Something went wrong. Please try again.')

      // Log full error for debugging
      console.error('Action failed:', err)
    }
  }

  return (
    <div>
      {error && <Alert variant="error">{error}</Alert>}
      {/* Rest of component */}
    </div>
  )
}
```

### Utility Functions

```typescript
/**
 * Fetches YouTube transcript
 * @throws {Error} If transcript not available or video private
 */
export async function fetchTranscript(videoId: string) {
  try {
    const transcript = await YoutubeTranscript.fetchTranscript(videoId)
    return transcript
  } catch (error) {
    // Enhance error with context
    throw new Error(
      `Failed to fetch transcript for video ${videoId}: ${error.message}`
    )
  }
}
```

---

## Validation

Use Zod for runtime validation:

```typescript
import { z } from 'zod'

// Define schema
export const urlInputSchema = z.object({
  url: z
    .string()
    .url('Please enter a valid URL')
    .regex(/youtube\.com|youtu\.be/, 'Must be a YouTube URL'),
})

// Use in API route
export async function POST(request: NextRequest) {
  const body = await request.json()

  // Validate and get typed data
  const result = urlInputSchema.safeParse(body)

  if (!result.success) {
    return NextResponse.json(
      { error: result.error.errors[0].message },
      { status: 400 }
    )
  }

  const { url } = result.data  // Fully typed!
  // ... rest of logic
}
```

---

## Testing Standards (Future)

When we add tests:

### File Naming

```
ComponentName.tsx       → ComponentName.test.tsx
utils.ts               → utils.test.ts
```

### Test Structure

```typescript
import { describe, it, expect } from 'vitest'
import { extractVideoId } from './youtube'

describe('extractVideoId', () => {
  it('extracts video ID from standard YouTube URL', () => {
    const url = 'https://youtube.com/watch?v=abc123'
    expect(extractVideoId(url)).toBe('abc123')
  })

  it('returns null for invalid URL', () => {
    const url = 'https://example.com'
    expect(extractVideoId(url)).toBeNull()
  })
})
```

---

## Git Workflow

### Branch Naming

```
feature/url-input-form
fix/youtube-url-validation
refactor/api-error-handling
docs/update-readme
```

### Commit Messages

```
Add URL input form component

- Create UrlInputForm component with validation
- Add Zod schema for YouTube URL validation
- Include error state handling
```

**Format**:
- First line: Imperative mood summary (50 chars)
- Blank line
- Bullet points for details (if needed)

### Pull Requests

```markdown
## Summary
Brief description of changes

## Changes
- Added URL input form
- Implemented YouTube URL validation
- Added error handling

## Testing
- [ ] Tested valid YouTube URLs
- [ ] Tested invalid URLs
- [ ] Tested error states
```

---

## Code Review Checklist

Before submitting code:

### Functionality
- [ ] Code works as intended
- [ ] Edge cases handled
- [ ] Errors handled gracefully

### Code Quality
- [ ] No file exceeds 500 lines
- [ ] File has header comment
- [ ] All functions have JSDoc comments
- [ ] Descriptive variable/function names
- [ ] No `any` types (use `unknown` if needed)

### Standards
- [ ] Follows file naming conventions
- [ ] Imports are organized
- [ ] TypeScript strict mode passes
- [ ] No console.logs in production code (except intentional logging)

### UI/UX (for components)
- [ ] Follows ui-rules.md principles
- [ ] Uses theme-rules.md tokens
- [ ] Responsive (mobile + desktop)
- [ ] Keyboard accessible

---

## AI Collaboration Tips

### Writing AI-Friendly Code

```typescript
// ✅ Good: Clear, descriptive
function calculateTotalPriceWithTax(
  price: number,
  taxRate: number
): number {
  const tax = price * taxRate
  const total = price + tax
  return total
}

// ❌ Bad: Cryptic, abbreviated
function calc(p: number, t: number): number {
  return p + p * t
}
```

### Documenting Complex Logic

```typescript
/**
 * Implements exponential backoff retry logic for API calls
 */
export async function retryWithBackoff<T>(
  fn: () => Promise<T>,
  maxRetries: number = 3
): Promise<T> {
  let lastError: Error

  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await fn()
    } catch (error) {
      lastError = error as Error

      // Calculate exponential backoff: 2^attempt * 1000ms
      const delay = Math.pow(2, attempt) * 1000

      // Wait before next retry
      await new Promise(resolve => setTimeout(resolve, delay))
    }
  }

  throw lastError
}
```

---

## Quick Reference

### File Checklist

Creating a new file? Ensure:
- [ ] Header comment explaining purpose
- [ ] Descriptive file name
- [ ] Under 500 lines
- [ ] Imports organized
- [ ] All exports documented
- [ ] TypeScript strict mode compliant

### Component Checklist

Creating a component? Ensure:
- [ ] Props interface defined and documented
- [ ] Component documented with JSDoc
- [ ] Event handlers prefixed with `handle`
- [ ] Boolean props prefixed with `is`/`has`/`should`
- [ ] Follows ui-rules.md patterns
- [ ] Uses theme-rules.md tokens

### Function Checklist

Creating a function? Ensure:
- [ ] JSDoc comment with description
- [ ] Parameter types documented
- [ ] Return type documented
- [ ] Throws documented (if applicable)
- [ ] Example provided (if complex)

---

This document is the source of truth for code organization and standards. When in doubt, refer to this guide.
