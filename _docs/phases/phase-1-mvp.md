# Phase 1: MVP (Minimum Viable Product)

**Status**: Functional Core
**Goal**: Build end-to-end summarization that works with basic UI
**Duration**: 4-6 hours
**Outcome**: A working app that can take a YouTube URL and return a summary

---

## Overview

This phase implements the core value proposition: paste a YouTube URL, get a summary. The focus is on making the happy path work, with minimal error handling and basic UI. Polish comes later.

**What Works After This Phase:**
- User can input a YouTube URL
- System fetches transcript from YouTube
- GPT-4 generates a bullet-point summary
- Summary displays on the page
- Basic error messages appear when things fail

**What's Still Missing:**
- Real-time progress indicators
- Detailed error states
- Responsive design polish
- Loading animations
- Accessibility features

---

## Features & Tasks

### Feature 1: YouTube Transcript Service

**Steps:**
1. Install `youtube-transcript` package: `npm install youtube-transcript`
2. Create `lib/youtube.ts` with file header and exports
3. Implement `extractVideoId(url: string): string | null` function with JSDoc
4. Implement `fetchTranscript(videoId: string): Promise<TranscriptSegment[]>` function
5. Add basic error handling for missing transcripts and private videos

**Deliverable**: `lib/youtube.ts` with working transcript fetching

**Test**: Call `fetchTranscript('dQw4w9WgXcQ')` and verify it returns transcript array

---

### Feature 2: OpenAI Integration

**Steps:**
1. Install OpenAI SDK: `npm install openai`
2. Create `lib/openai.ts` with OpenAI client initialization
3. Implement `summarizeTranscript(transcript: string): Promise<string[]>` function
4. Create system prompt for bullet-point summaries (max 10 bullets)
5. Add error handling for API failures and rate limits

**Deliverable**: `lib/openai.ts` with working summarization

**Test**: Pass a sample transcript and verify bullet points are returned

---

### Feature 3: Type Definitions

**Steps:**
1. Create `types/job.ts` with `SummarizationJob` interface
2. Create `types/api.ts` with API request/response types
3. Add `TranscriptSegment` type for YouTube transcript data
4. Export all types from `types/index.ts`
5. Update imports across the project to use new types

**Deliverable**: Complete TypeScript type definitions

---

### Feature 4: Job State Management

**Steps:**
1. Create `lib/jobs.ts` for in-memory job storage
2. Implement `createJob(videoId: string): SummarizationJob` function
3. Implement `updateJobStatus(jobId: string, status: JobStatus): void` function
4. Implement `getJob(jobId: string): SummarizationJob | null` function
5. Use `Map<string, SummarizationJob>` for storage (in-memory for MVP)

**Deliverable**: `lib/jobs.ts` with job CRUD operations

**Test**: Create a job, update it, retrieve it successfully

---

### Feature 5: Summarization API Route

**Steps:**
1. Create `app/api/summarize/route.ts` with file header
2. Implement POST handler that accepts `{ url: string }`
3. Validate URL with Zod schema
4. Create job, trigger async processing, return job ID immediately
5. Process job in background: fetch transcript → summarize → update job status

**Deliverable**: `/api/summarize` endpoint working

**Test**: POST to `/api/summarize` with YouTube URL, get job ID back

---

### Feature 6: Status Polling API Route

**Steps:**
1. Create `app/api/status/[jobId]/route.ts` with file header
2. Implement GET handler that accepts job ID from URL params
3. Retrieve job from storage and return current status
4. Return summary when job is complete
5. Return appropriate error status when job fails

**Deliverable**: `/api/status/:jobId` endpoint working

**Test**: GET `/api/status/[jobId]` returns current job status

---

### Feature 7: Input Validation

**Steps:**
1. Create `lib/validation.ts` with Zod schemas
2. Define `urlInputSchema` for YouTube URL validation
3. Add regex pattern to verify YouTube domain
4. Add URL format validation
5. Export validation helpers for use in API routes

**Deliverable**: `lib/validation.ts` with URL validation

---

### Feature 8: URL Input Component

**Steps:**
1. Create `components/UrlInputForm.tsx` as Client Component
2. Add state for URL input and error messages
3. Implement form submission handler that calls `/api/summarize`
4. Add basic validation (non-empty, looks like URL)
5. Display inline errors below input field

**Deliverable**: Working input form component

**Test**: Type URL, click submit, see API call in network tab

---

### Feature 9: Summary Display Component

**Steps:**
1. Create `components/SummaryDisplay.tsx` as Client Component
2. Accept `summary: string[]` as props
3. Render bullet points with custom styling (colored bullets from theme-rules.md)
4. Add card container with proper spacing
5. Include "Summarize Another" button that resets to input form

**Deliverable**: Working summary display component

**Test**: Pass mock summary data, verify it renders correctly

---

### Feature 10: Main Page Integration

**Steps:**
1. Update `app/page.tsx` to be a Client Component
2. Add state management for: input mode, processing mode, results mode
3. Implement polling logic that checks `/api/status/:jobId` every 2 seconds
4. Switch between UrlInputForm and SummaryDisplay based on state
5. Show simple "Processing..." text during polling

**Deliverable**: Fully integrated homepage with working flow

**Test**: Complete end-to-end: URL → processing → summary

---

### Feature 11: Basic Error Handling

**Steps:**
1. Add try-catch blocks to all API routes
2. Return user-friendly error messages (not stack traces)
3. Log errors to console for debugging
4. Display errors in UI with red text
5. Allow user to retry after errors

**Deliverable**: Basic error handling across the app

**Test**: Submit invalid URL, see error message; submit valid URL for video without transcript, see error

---

### Feature 12: Environment Variables

**Steps:**
1. Add `OPENAI_API_KEY` to `.env.local`
2. Update `.env.example` with all required variables
3. Add runtime checks in `lib/openai.ts` to verify API key exists
4. Document required environment variables in README
5. Add to Vercel environment variables

**Deliverable**: Configured environment variables

---

## Success Criteria

- [ ] User can paste a YouTube URL into input field
- [ ] Clicking submit creates a job and starts processing
- [ ] Transcript is fetched from YouTube successfully
- [ ] GPT-4 generates a bullet-point summary
- [ ] Summary displays on the page
- [ ] "Summarize Another" button resets the flow
- [ ] Basic errors are shown to the user
- [ ] App works on Vercel deployment

---

## End-to-End Test Flow

**Happy Path:**
1. Open app in browser
2. Paste YouTube URL: `https://www.youtube.com/watch?v=dQw4w9WgXcQ`
3. Click "Summarize" button
4. See "Processing..." message
5. Wait 10-30 seconds
6. See bullet-point summary appear
7. Click "Summarize Another"
8. Form resets to input state

**Error Paths:**
1. Submit empty input → See "URL is required" error
2. Submit non-YouTube URL → See "Must be a YouTube URL" error
3. Submit YouTube URL with no transcript → See "Transcript not available" error
4. Network error → See "Something went wrong" error

---

## File Checklist

After Phase 1, you should have added:

```
New Files:
├── app/
│   ├── page.tsx                     # Updated: Full integration
│   └── api/
│       ├── summarize/
│       │   └── route.ts            # POST handler
│       └── status/
│           └── [jobId]/
│               └── route.ts        # GET handler
├── components/
│   ├── UrlInputForm.tsx            # Input component
│   └── SummaryDisplay.tsx          # Summary component
├── lib/
│   ├── youtube.ts                  # YouTube service
│   ├── openai.ts                   # OpenAI service
│   ├── jobs.ts                     # Job management
│   └── validation.ts               # Zod schemas
└── types/
    ├── job.ts                      # Job types
    ├── api.ts                      # API types
    └── index.ts                    # Updated exports
```

---

## Testing Phase 1

### Unit Testing (Manual)

Test individual functions:

```typescript
// lib/youtube.ts
extractVideoId('https://youtube.com/watch?v=abc123') // → 'abc123'
extractVideoId('https://youtu.be/abc123') // → 'abc123'
extractVideoId('https://example.com') // → null

// lib/jobs.ts
const job = createJob('abc123')
console.log(job.status) // → 'pending'
updateJobStatus(job.id, 'complete')
const retrieved = getJob(job.id)
console.log(retrieved.status) // → 'complete'
```

### API Testing

Use `curl` or Postman:

```bash
# Create job
curl -X POST http://localhost:3000/api/summarize \
  -H "Content-Type: application/json" \
  -d '{"url":"https://youtube.com/watch?v=dQw4w9WgXcQ"}'

# Response: {"jobId": "some-uuid", "status": "pending"}

# Check status
curl http://localhost:3000/api/status/some-uuid

# Response: {"status": "processing"} or {"status": "complete", "summary": [...]}
```

### Integration Testing

1. Open app in browser
2. Open DevTools Network tab
3. Submit a real YouTube URL
4. Watch API calls in Network tab
5. Verify polling requests every 2 seconds
6. Confirm summary appears

---

## Common Issues & Solutions

**Issue**: "Transcript not available" for most videos
**Solution**: Some videos don't have auto-generated captions. Test with popular videos that definitely have captions (like music videos, TED talks)

**Issue**: OpenAI API rate limit errors
**Solution**: Add exponential backoff retry logic, or upgrade to paid tier

**Issue**: Vercel function timeout (10s on free tier)
**Solution**: Job queue pattern should prevent this, but if it happens, upgrade to Pro ($20/mo for 60s timeout)

**Issue**: Polling never completes
**Solution**: Check that background processing is actually running. Add console.logs to verify job status updates.

**Issue**: CORS errors on API calls
**Solution**: Next.js API routes should handle this automatically, but verify you're using `NextResponse.json()`

---

## Known Limitations (To Be Addressed in Phase 2)

- No real-time progress indicator (just "Processing...")
- No detailed error messages (generic errors only)
- Not responsive on mobile (desktop-focused)
- No loading animations
- No accessibility features (keyboard nav, screen readers)
- No cost tracking
- No rate limiting

---

## Performance Notes

**Expected Processing Time:**
- YouTube transcript fetch: 1-3 seconds
- GPT-4 summarization: 5-20 seconds (depends on transcript length)
- Total: 6-25 seconds typically

**Cost Per Summary:**
- Transcript: Free (YouTube provides it)
- GPT-4: ~$0.05-0.10 per summary (depending on transcript length)

---

## Next Phase

Once Phase 1 is complete and you can successfully summarize YouTube videos, proceed to **Phase 2: Polish & UX** where we'll add progress indicators, better error handling, and responsive design.
