# Tech Stack

This document defines the technology choices for the podcast manager project, including best practices, limitations, conventions, and common pitfalls.

---

## Core Stack Overview

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Language** | TypeScript | Type safety, better DX, industry standard |
| **Frontend Framework** | React | Component-based UI, massive ecosystem |
| **Fullstack Framework** | Next.js 14 (App Router) | Single codebase for frontend + API routes, seamless Vercel deployment |
| **Styling** | Tailwind CSS | Utility-first, rapid development |
| **UI Components** | ShadCN | Pre-built accessible components with Tailwind |

---

# Technology Deep Dive

## 1. TypeScript

### Why We Chose It
- Catch errors at compile time, not runtime
- Better IDE autocomplete and refactoring
- Self-documenting code through types
- Industry standard for modern JavaScript projects

### Best Practices
- **Enable strict mode**: Use `"strict": true` in `tsconfig.json`
- **Avoid `any`**: Use `unknown` if you don't know the type, then narrow it
- **Use type inference**: Let TypeScript infer types when obvious (`const count = 0` instead of `const count: number = 0`)
- **Create interfaces for data shapes**: Define interfaces for API responses, props, etc.
- **Use utility types**: `Partial<T>`, `Pick<T, K>`, `Omit<T, K>` for type transformations

### Common Pitfalls
- **Implicit any**: Forgetting to type function parameters
- **Type assertions as any**: Using `as any` to bypass errors (defeats the purpose)
- **Overly complex types**: Creating types so complex they're hard to understand
- **Not typing external data**: Assuming API responses match your types without validation

### Conventions
- Use PascalCase for types and interfaces: `UserProfile`, `ApiResponse`
- Use camelCase for variables and functions: `fetchUserData`, `isLoading`
- Prefer interfaces over types for object shapes (better error messages)
- Use `type` for unions, primitives, and computed types

### Limitations
- Learning curve for developers new to static typing
- Compilation step adds slight overhead to development
- Can become verbose for simple scripts

---

## 2. React

### Why We Chose It
- Component-based architecture for reusable UI
- Massive ecosystem of libraries and resources
- Virtual DOM for efficient updates
- You already have experience with it

### Best Practices
- **Use functional components**: Class components are legacy
- **Follow Hooks rules**: Only call Hooks at the top level, only in React functions
- **Keep components small**: Single Responsibility Principle
- **Lift state up**: Share state by moving it to common ancestor
- **Use proper key props**: Unique, stable keys for list items (not array index if list can change)
- **Memoize expensive calculations**: Use `useMemo` for heavy computations
- **Avoid inline function definitions in JSX**: Can cause unnecessary re-renders

### Common Pitfalls
- **Stale closures in useEffect**: Not including all dependencies in dependency array
- **Infinite loops**: Setting state inside useEffect without proper dependencies
- **Mutating state directly**: Always create new objects/arrays for state updates
- **Using index as key**: Causes issues when list order changes
- **Too many re-renders**: Not memoizing values or functions passed as props

### Conventions
- Component files: PascalCase (`UrlInput.tsx`, `SummaryDisplay.tsx`)
- One component per file (exceptions for small helper components)
- Props interfaces named `ComponentNameProps`
- Event handlers prefixed with `handle`: `handleSubmit`, `handleChange`
- Boolean props prefixed with `is`, `has`, `should`: `isLoading`, `hasError`

### React Hooks to Use
- `useState`: Component state
- `useEffect`: Side effects (API calls, subscriptions)
- `useCallback`: Memoize functions
- `useMemo`: Memoize computed values
- `useRef`: DOM references or mutable values that don't trigger re-renders

### Limitations
- Learning curve for Hooks and their rules
- Can be verbose for simple interactions
- Need to understand re-render behavior to optimize performance

---

## 3. Next.js 14 (App Router)

### Why We Chose It
- Full-stack framework: React frontend + API backend in one codebase
- File-based routing (no router config needed)
- Built-in API routes for backend logic
- Optimized for Vercel deployment
- Server and Client components for performance

### Best Practices
- **Use Server Components by default**: Only use Client Components when needed (interactivity, hooks, browser APIs)
- **Mark Client Components explicitly**: Add `'use client'` directive at top of file
- **Keep API routes thin**: Business logic in separate functions/services
- **Use environment variables**: Never hardcode API keys
- **Validate API inputs**: Use Zod or similar for request validation
- **Handle errors properly**: Use try-catch, return proper HTTP status codes
- **Use proper HTTP methods**: GET for reads, POST for writes
- **Leverage file-based routing**: `app/page.tsx` = `/`, `app/api/summarize/route.ts` = `/api/summarize`

### Server vs Client Components
**Server Components** (default):
- Can fetch data directly (no API route needed for internal data)
- Can use Node.js APIs
- Don't increase client bundle size
- No useState, useEffect, or browser APIs

**Client Components** (`'use client'`):
- Can use React Hooks
- Can use browser APIs (localStorage, window, etc.)
- Can have event handlers (onClick, onChange)
- Increase bundle size

### API Route Best Practices
```typescript
// app/api/example/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function POST(request: NextRequest) {
  try {
    const body = await request.json();
    // Validate with Zod
    // Process request
    return NextResponse.json({ success: true, data: result });
  } catch (error) {
    console.error('API Error:', error);
    return NextResponse.json(
      { success: false, error: 'Internal server error' },
      { status: 500 }
    );
  }
}
```

### Common Pitfalls
- **Forgetting 'use client'**: Using hooks in Server Components
- **Over-using Client Components**: Making everything client-side (defeats purpose)
- **Not handling API errors**: Missing try-catch in API routes
- **Forgetting to return NextResponse**: API routes must return Response object
- **Not validating inputs**: Trusting client data without validation
- **Mixing App Router and Pages Router**: Stick to one (we're using App Router)
- **Not understanding request/response in API routes**: Using req/res from old Pages Router instead of NextRequest/NextResponse

### Conventions
- Pages: `app/[route]/page.tsx`
- Layouts: `app/layout.tsx` (shared layout)
- API routes: `app/api/[name]/route.ts`
- Components: `components/` directory (outside `app/`)
- Use `export async function GET/POST/PUT/DELETE` for API route handlers

### Limitations for Our Project
- **Serverless timeout limits on Vercel**:
  - Free tier: 10 seconds max
  - Pro tier: 60 seconds max
  - If GPT-4 + transcript fetching takes >10s, requests will timeout
  - Solution: Use job queue pattern or upgrade to Pro
- **Cold starts**: First request after inactivity takes 1-3 seconds
- **No WebSockets**: Can't use WebSockets in serverless (polling is fine)

---

## 4. Tailwind CSS

### Why We Chose It
- Utility-first approach for rapid prototyping
- No CSS file management needed
- Responsive design with simple class modifiers
- Works perfectly with ShadCN components
- Tree-shaking removes unused styles in production

### Best Practices
- **Use Tailwind config for custom values**: Don't use arbitrary values like `w-[237px]` everywhere
- **Create reusable components**: Extract repeated patterns into React components
- **Use responsive modifiers**: `sm:`, `md:`, `lg:`, `xl:` for breakpoints
- **Group related utilities**: `className="flex items-center gap-2"` (easier to read)
- **Use Tailwind @apply sparingly**: Only for truly global styles, prefer inline utilities
- **Leverage dark mode**: `dark:` prefix for dark mode variants (if needed later)

### Common Pitfalls
- **Class bloat**: Too many utilities on one element (extract to component)
- **Arbitrary values overuse**: `w-[237px]` instead of using design system spacing
- **Not using Prettier plugin**: Manually ordering classes (use `prettier-plugin-tailwindcss`)
- **Fighting with specificity**: Creating custom CSS that conflicts with Tailwind
- **Not understanding breakpoints**: Mobile-first approach (`md:` means "medium and up")

### Conventions
- Mobile-first: Base styles are mobile, add `md:` for desktop
- Use standard spacing scale: `p-4`, `m-2`, `gap-6` (4px increments)
- Color classes: `bg-gray-100`, `text-blue-600`, `border-red-500`
- Use ShadCN's design tokens when available

### Configuration
```javascript
// tailwind.config.js
module.exports = {
  content: ['./app/**/*.{ts,tsx}', './components/**/*.{ts,tsx}'],
  theme: {
    extend: {
      // Add custom values here, not in className
    },
  },
  plugins: [],
}
```

### Limitations
- Can look verbose in JSX (lots of className text)
- Harder to reuse complex style patterns without components
- Learning curve for remembering class names

---

## 5. ShadCN UI

### Why We Chose It
- Copy-paste components (not an npm dependency that can break)
- Built on Radix UI (accessibility built-in)
- Styled with Tailwind (full customization)
- TypeScript-first

### Best Practices
- **Initialize properly**: Run `npx shadcn-ui@latest init` to set up config
- **Add components as needed**: `npx shadcn-ui@latest add button` (don't add all at once)
- **Customize in your codebase**: Components live in `components/ui/`, modify them freely
- **Use accessible patterns**: ShadCN components have ARIA attributes built-in
- **Follow composition pattern**: Build complex components from primitives

### Common Pitfalls
- **Not running init first**: Adding components before initializing config
- **Overwriting customizations**: Running `add` again overwrites your changes
- **Not understanding it's not a library**: These are copied files, not npm packages
- **Fighting with styles**: Trying to override with custom CSS instead of modifying component

### Conventions
- UI primitives go in `components/ui/`: `button.tsx`, `input.tsx`, `card.tsx`
- Composed components go in `components/`: `url-input-form.tsx`, `summary-display.tsx`
- Import from `@/components/ui/button` (uses path alias)

### Limitations
- Components are copied, so updates require manual merge
- Need to understand Radix UI primitives for complex customizations
- Can add bloat if you add many components you don't use

---

## Phase 1 Services & Libraries

## 6. YouTube Transcript (`youtube-transcript`)

### Why We Chose It
- Free, no API key required
- Fast (no audio processing)
- Simple npm package
- Good enough accuracy for summarization

### Best Practices
- **Validate video ID first**: Check format before fetching
- **Handle missing transcripts gracefully**: Not all videos have captions
- **Cache transcripts**: Don't re-fetch for same video (store in memory or temp storage)
- **Set timeout**: Don't let requests hang indefinitely

### Common Pitfalls
- **Assuming transcripts exist**: Many videos don't have auto-generated captions
- **Not handling errors**: Network failures, invalid video IDs, private videos
- **Rate limiting**: YouTube may rate-limit if you hammer their servers
- **Video ID extraction bugs**: Handling different URL formats (youtube.com, youtu.be, etc.)

### Error Handling
```typescript
try {
  const transcript = await YoutubeTranscript.fetchTranscript(videoId);
} catch (error) {
  if (error.message.includes('Transcript not available')) {
    // Handle no captions case
  } else if (error.message.includes('Video unavailable')) {
    // Handle private/deleted video
  } else {
    // Network or other error
  }
}
```

### Limitations
- **YouTube-only**: Doesn't work for podcasts, Spotify, etc.
- **Requires captions**: Fails if video has no auto-generated or manual captions
- **No speaker labels**: Can't distinguish between speakers
- **Formatting issues**: Auto-generated captions may lack punctuation
- **Unofficial API**: Could break if YouTube changes their internal format

### Video ID Extraction Patterns
Handle these formats:
- `https://www.youtube.com/watch?v=VIDEO_ID`
- `https://youtu.be/VIDEO_ID`
- `https://www.youtube.com/watch?v=VIDEO_ID&t=123s`
- `https://m.youtube.com/watch?v=VIDEO_ID`

---

## 7. OpenAI GPT-4

### Why We Chose It
- Best-in-class summarization
- Reliable API with good uptime
- Reasonable pricing for our use case
- Follows instructions well for structured output

### Best Practices
- **Use environment variables**: Store API key in `.env.local`, never commit it
- **Set max_tokens**: Limit response length to control costs
- **Use system messages**: Set context/instructions in system message
- **Implement retry logic**: Handle rate limits and temporary failures
- **Stream responses**: For better UX (show partial results), though not needed for Phase 1
- **Log token usage**: Track costs by logging prompt_tokens and completion_tokens
- **Use gpt-4-turbo**: Cheaper and faster than base gpt-4

### Prompt Engineering for Summaries
```typescript
const systemPrompt = `You are a podcast summarization assistant.
Provide concise bullet-point summaries highlighting key insights,
main topics, and actionable takeaways. Keep summaries under 10 bullet points.`;

const userPrompt = `Summarize this podcast transcript:\n\n${transcript}`;
```

### Common Pitfalls
- **Exposing API key**: Committing `.env` to git, using key in client-side code
- **No error handling**: Not catching rate limits (429), server errors (500+)
- **Unbounded costs**: Not setting max_tokens, processing extremely long transcripts
- **Poor prompts**: Vague instructions lead to inconsistent outputs
- **Not handling timeouts**: Long transcripts can take 30+ seconds

### Rate Limits (Tier 1 - default for new accounts)
- 10,000 TPM (tokens per minute)
- 500 RPM (requests per minute)
- A typical 1-hour podcast summary uses ~4,000-8,000 tokens (prompt + response)
- Should be fine for Phase 1, but implement exponential backoff for 429 errors

### Cost Management
- **GPT-4-turbo pricing**: $10/1M input tokens, $30/1M output tokens
- Typical summary:
  - Input: 5,000 tokens (transcript) = $0.05
  - Output: 500 tokens (summary) = $0.015
  - **Total: ~$0.065 per summary**
- Set a budget alert in OpenAI dashboard

### Error Handling
```typescript
try {
  const completion = await openai.chat.completions.create({...});
} catch (error) {
  if (error.status === 429) {
    // Rate limit - retry with exponential backoff
  } else if (error.status === 500 || error.status === 503) {
    // OpenAI server error - retry once
  } else if (error.status === 401) {
    // Invalid API key
  } else {
    // Other error
  }
}
```

### Limitations
- **Cost per request**: Not free (though cheap)
- **Rate limits**: Can hit limits with concurrent requests
- **Response time**: Can take 5-30 seconds for long transcripts
- **Context limits**: gpt-4-turbo has 128k context, but very long transcripts cost more
- **Non-deterministic**: Same input may produce slightly different outputs

---

## 8. HTTP Polling (Progress Updates)

### Why We Chose It
- Simple to implement
- Works everywhere (no special server requirements)
- Adequate for 3-stage progress updates
- No WebSocket complexity

### Implementation Pattern
**Backend**: Store job status in memory (or Redis for production)
```typescript
// In-memory store (Phase 1)
const jobs = new Map<string, { status: string, progress: number }>();

// API route: POST /api/summarize
// 1. Create job ID, store initial status
// 2. Start async processing
// 3. Return job ID

// API route: GET /api/status/[jobId]
// Return current job status
```

**Frontend**: Poll every 2 seconds
```typescript
const pollStatus = async (jobId: string) => {
  const interval = setInterval(async () => {
    const res = await fetch(`/api/status/${jobId}`);
    const data = await res.json();

    if (data.status === 'complete') {
      clearInterval(interval);
      // Show results
    } else if (data.status === 'error') {
      clearInterval(interval);
      // Show error
    }
    // Update progress UI
  }, 2000);
};
```

### Best Practices
- **Use exponential backoff**: If job is taking long, slow down polling
- **Clear intervals**: Always cleanup on unmount or completion
- **Add timeout**: Don't poll forever (max 5 minutes, then assume failure)
- **Show last known state**: If poll fails, don't clear previous status
- **Use job IDs**: Don't store state in client, fetch from server

### Common Pitfalls
- **Memory leaks**: Forgetting to clear intervals
- **Polling too fast**: Hammering server every 500ms
- **No timeout**: Polling forever on failed jobs
- **Not handling network errors**: Assuming fetch always works
- **Storing job state in client**: Use server as source of truth

### Limitations
- **Not real-time**: 2-second delay between updates
- **More requests**: Each poll is a separate HTTP request
- **Harder to scale**: Storing job state in memory doesn't work with multiple servers (use Redis for production)

---

## 9. Vercel Deployment

### Why We Chose It
- Made by Next.js creators (optimized for it)
- Zero-config deployment
- Automatic HTTPS and CDN
- Free tier sufficient for Phase 1
- Environment variable management built-in

### Best Practices
- **Use environment variables**: Add secrets in Vercel dashboard, not in code
- **Preview deployments**: Every git branch gets a preview URL
- **Use production API keys only in production env**: Separate dev/prod keys
- **Enable Analytics**: Track performance (free on Vercel)
- **Set up domain**: Custom domain for production (optional)
- **Monitor logs**: Check Function Logs in Vercel dashboard for errors

### Deployment Flow
1. Push to GitHub
2. Vercel auto-detects Next.js
3. Builds and deploys
4. Get deployment URL
5. Production URL on `main` branch, preview URLs on other branches

### Environment Variables Setup
```bash
# Add in Vercel Dashboard → Settings → Environment Variables
OPENAI_API_KEY=sk-...

# Access in code
const apiKey = process.env.OPENAI_API_KEY;
```

### Common Pitfalls
- **Forgetting to add env vars**: Code works locally, fails in production
- **Using wrong env var names**: Next.js public vars must start with `NEXT_PUBLIC_`
- **Not understanding serverless timeouts**: Functions timeout after 10s (free) or 60s (pro)
- **Exceeding function size limit**: 50MB limit (usually not an issue for Next.js)
- **Ignoring build warnings**: Can cause production issues

### Serverless Function Limits (Vercel Free Tier)
- **Execution timeout**: 10 seconds
- **Memory**: 1024 MB
- **Payload size**: 4.5 MB request body
- **Bandwidth**: 100 GB/month
- **Builds**: 100/day

**For our project**: If YouTube transcript fetch + GPT-4 summarization takes >10s, we'll need to:
1. Use job queue pattern (return job ID immediately, process async)
2. Upgrade to Pro ($20/mo for 60s timeout)
3. Use a different host (Railway, Fly.io) for longer-running functions

### Monitoring
- Check **Function Logs** for errors
- Monitor **Usage** to stay within free tier limits
- Set up **Deploy Hooks** for notifications

### Limitations
- **Serverless constraints**: 10s timeout on free tier
- **Cold starts**: First request after inactivity is slower
- **No persistent storage**: Can't store files (use external storage if needed)
- **No WebSockets**: HTTP only (polling is fine)
- **Geographic limitations**: Functions run in specific regions (may add latency)

---

# Implementation Details

## Phase 1 Architecture Flow

```
User submits YouTube URL
    ↓
[Client] Validate URL format
    ↓
[Client] POST to /api/summarize with URL
    ↓
[API] Extract video ID from URL
    ↓
[API] Create job ID, store status: "fetching"
    ↓
[API] Return job ID to client
    ↓
[Client] Start polling /api/status/[jobId]
    ↓
[Background] Fetch YouTube transcript → Update status: "transcribing"
    ↓
[Background] Send to GPT-4 → Update status: "summarizing"
    ↓
[Background] Receive summary → Update status: "complete"
    ↓
[Client] Poll detects completion → Display summary
```

### Critical Timeout Consideration
**Problem**: Vercel free tier has 10-second timeout. Our flow may take 15-30 seconds.

**Solution**: Job queue pattern (already shown above)
1. API route returns immediately with job ID
2. Processing happens in background (or subsequent request)
3. Client polls for status updates
4. This keeps each individual request under 10s

---

## Project Structure (Proposed)

```
podcast-manager/
├── app/
│   ├── layout.tsx                 # Root layout
│   ├── page.tsx                   # Home page (URL input + results)
│   ├── api/
│   │   ├── summarize/
│   │   │   └── route.ts          # POST - Create summarization job
│   │   └── status/
│   │       └── [jobId]/
│   │           └── route.ts      # GET - Check job status
│   └── globals.css                # Tailwind imports
├── components/
│   ├── ui/                        # ShadCN components
│   │   ├── button.tsx
│   │   ├── input.tsx
│   │   ├── card.tsx
│   │   └── ...
│   ├── UrlInputForm.tsx           # URL input + submit
│   ├── ProcessingStatus.tsx       # Progress display
│   └── SummaryDisplay.tsx         # Summary results
├── lib/
│   ├── youtube.ts                 # YouTube video ID extraction, transcript fetching
│   ├── openai.ts                  # GPT-4 client and prompt templates
│   ├── jobs.ts                    # Job state management
│   └── utils.ts                   # Utility functions (cn, etc.)
├── types/
│   └── index.ts                   # Shared TypeScript types
├── .env.local                     # Environment variables (git-ignored)
├── .gitignore
├── tailwind.config.js
├── tsconfig.json
├── next.config.js
└── package.json
```

---

## Type Definitions (Proposed)

```typescript
// types/index.ts

export interface SummarizationJob {
  id: string;
  status: 'fetching' | 'transcribing' | 'summarizing' | 'complete' | 'error';
  videoId: string;
  progress: number; // 0-100
  summary?: string[];
  error?: string;
  createdAt: Date;
  updatedAt: Date;
}

export interface YouTubeTranscript {
  text: string;
  offset: number;
  duration: number;
}

export interface ApiResponse<T> {
  success: boolean;
  data?: T;
  error?: string;
}
```

---

## Not Needed for Phase 1

The following are **explicitly out of scope** for Phase 1:

- ❌ Database (no data persistence)
- ❌ User authentication
- ❌ Audio/video download tools
- ❌ Transcription services (AssemblyAI, Whisper)
- ❌ Speaker diarization
- ❌ Podcast RSS support
- ❌ History or saved summaries
- ❌ User accounts
- ❌ Sharing or exporting summaries

These may be added in future phases.

---

## Dependencies

### Core Dependencies
```json
{
  "next": "^14.0.0",
  "react": "^18.2.0",
  "react-dom": "^18.2.0",
  "typescript": "^5.0.0",
  "tailwindcss": "^3.4.0",
  "openai": "^4.20.0",
  "youtube-transcript": "^1.0.6",
  "zod": "^3.22.0"
}
```

### Dev Dependencies
```json
{
  "@types/node": "^20.0.0",
  "@types/react": "^18.2.0",
  "@types/react-dom": "^18.2.0",
  "prettier": "^3.1.0",
  "prettier-plugin-tailwindcss": "^0.5.9",
  "eslint": "^8.0.0",
  "eslint-config-next": "^14.0.0"
}
```

### ShadCN Components (Add as needed)
- Button
- Input
- Card
- Alert
- Skeleton (for loading states)

---

## Development Workflow

### Setup
1. Clone repository
2. Run `npm install`
3. Copy `.env.example` to `.env.local`
4. Add `OPENAI_API_KEY` to `.env.local`
5. Run `npm run dev`

### Development Process
- **Local development**: `npm run dev` (runs on localhost:3000)
- **Linting**: `npm run lint`
- **Type checking**: `npx tsc --noEmit`
- **Formatting**: `npx prettier --write .`

### Git Workflow
1. Work on feature branch
2. Commit changes
3. Push to GitHub
4. Vercel auto-deploys preview
5. Test preview deployment
6. Merge to `main` for production

### Environment Variables
```bash
# .env.local (local development)
OPENAI_API_KEY=sk-...

# .env.example (committed to git, no real values)
OPENAI_API_KEY=your_openai_api_key_here
```

---

## Configuration Files

### TypeScript Config (`tsconfig.json`)
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": {
      "@/*": ["./*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

### Prettier Config (`.prettierrc`)
```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

### Git Ignore Additions
```
# Environment variables
.env*.local

# Next.js
.next/
out/

# Dependencies
node_modules/

# Debug
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# OS
.DS_Store
```

---

## Future Considerations

### When Expanding Beyond Phase 1

#### Phase 2: Playlist Monitoring
- **Database**: Vercel Postgres, Supabase, or PlanetScale
- **Authentication**: NextAuth.js for YouTube OAuth
- **Cron jobs**: Vercel Cron or GitHub Actions for periodic playlist checks
- **Storage**: Store summaries, user preferences

#### Phase 3: Speaker Tracking
- **Transcription**: Switch to AssemblyAI (has speaker diarization)
- **Vector database**: Pinecone or Supabase Vector for semantic search
- **Advanced features**: Speaker profiles, timeline views, quote aggregation

#### Scaling Considerations
- **Job queue**: Bull or BullMQ with Redis for long-running tasks
- **Caching**: Redis for transcript caching, rate limiting
- **CDN**: Cache static summaries at edge
- **Database**: Switch from in-memory to persistent storage
- **Monitoring**: Sentry for error tracking, Vercel Analytics for performance

---

## Security Best Practices

### API Key Management
- ✅ Store in environment variables
- ✅ Never commit to git (add `.env.local` to `.gitignore`)
- ✅ Use different keys for dev/prod
- ✅ Rotate keys periodically
- ❌ Never use API keys in client-side code

### Input Validation
- Validate all API inputs with Zod
- Sanitize YouTube URLs before processing
- Rate limit API endpoints (consider `next-rate-limit` package)
- Set maximum transcript length to prevent abuse

### Error Handling
- Don't expose internal errors to client
- Log errors server-side for debugging
- Return generic error messages to users
- Handle edge cases gracefully

---

## Performance Optimization

### For Phase 1
- Use Server Components for static content
- Minimize client-side JavaScript
- Lazy load components if needed
- Optimize images (though Phase 1 has minimal images)

### For Future Phases
- Implement caching for repeated video transcripts
- Use React.lazy() for code splitting
- Consider static generation for popular summaries
- Add service worker for offline support (PWA)

---

## Testing Strategy (Future)

Phase 1 focuses on shipping fast, but consider adding tests later:

- **Unit tests**: Jest + React Testing Library for components
- **API tests**: Test API routes with mock data
- **E2E tests**: Playwright for critical user flows
- **Integration tests**: Test YouTube transcript + GPT-4 flow

---

## Success Metrics (Phase 1)

How we'll know Phase 1 is successful:

- ✅ User can submit YouTube URL
- ✅ System fetches transcript
- ✅ GPT-4 generates summary
- ✅ Summary displays as bullet points
- ✅ Process completes in <60 seconds
- ✅ Costs stay under $0.10 per summary
- ✅ Works on Vercel free tier
- ✅ No crashes or critical bugs

---

## Known Risks & Mitigations

| Risk | Mitigation |
|------|-----------|
| **Vercel timeout (10s)** | Use job queue pattern, poll for status |
| **YouTube transcript unavailable** | Clear error message, suggest enabling captions |
| **OpenAI rate limits** | Implement exponential backoff, show retry message |
| **Costs spiral out of control** | Set OpenAI usage limits, track token usage |
| **`youtube-transcript` breaks** | Pin version, monitor for errors, have fallback plan |
| **GPT-4 slow responses** | Set reasonable timeout (60s), show progress updates |

---

## Quick Reference

### Common Commands
```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Run linter
npm run lint

# Add ShadCN component
npx shadcn-ui@latest add button

# Type check
npx tsc --noEmit
```

### Useful Links
- [Next.js Docs](https://nextjs.org/docs)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [ShadCN UI](https://ui.shadcn.com/)
- [OpenAI API Docs](https://platform.openai.com/docs)
- [Vercel Docs](https://vercel.com/docs)
