# Tech Stack

This document defines the technology choices for the podcast manager project.

---

## Core Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Language** | TypeScript | Type safety, better DX, industry standard |
| **Frontend Framework** | React | Component-based UI, massive ecosystem |
| **Fullstack Framework** | Next.js 14 (App Router) | Single codebase for frontend + API routes, seamless Vercel deployment |
| **Styling** | Tailwind CSS | Utility-first, rapid development |
| **UI Components** | ShadCN | Pre-built accessible components with Tailwind |

---

## Phase 1 Services & Libraries

### Transcript Fetching
- **Service**: YouTube native transcripts
- **Library**: `youtube-transcript` npm package
- **Why**: Free, fast, no audio processing needed. Sufficient for V1 YouTube-only support.
- **Future**: Add AssemblyAI or Whisper API when expanding to podcasts

### LLM Summarization
- **Service**: OpenAI GPT-4
- **Why**: Cost-effective, reliable, excellent summarization quality
- **API**: OpenAI REST API
- **Estimated cost**: ~$0.01-0.03 per summary

### Progress Updates
- **Method**: HTTP Polling
- **Implementation**: Frontend polls `/api/status/:jobId` endpoint every 2 seconds
- **Why**: Simple, reliable, adequate for 3-stage progress (Fetching → Transcribing → Summarizing)
- **Future**: Consider Server-Sent Events (SSE) if real-time updates become critical

---

## Deployment & Infrastructure

| Component | Choice | Details |
|-----------|--------|---------|
| **Hosting** | Vercel | Zero-config Next.js deployment, free tier sufficient for V1 |
| **API Routes** | Next.js API Routes (serverless) | Built into Next.js, runs on AWS Lambda via Vercel |
| **Environment Variables** | Vercel Environment Variables | For OpenAI API keys and other secrets |

---

## Phase 1 Architecture Flow

```
User submits YouTube URL
    ↓
Next.js API Route: Extract video ID
    ↓
Fetch YouTube transcript (youtube-transcript package)
    ↓
Send transcript to GPT-4 for summarization
    ↓
Return bullet-point summary
    ↓
Display to user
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

These may be added in future phases.

---

## Dependencies (Estimated)

### Core
- `next` - Fullstack React framework
- `react` - UI library
- `typescript` - Type safety
- `tailwindcss` - Styling
- `shadcn/ui` - UI components

### Phase 1 Specific
- `youtube-transcript` - Fetch YouTube captions
- `openai` - GPT-4 API client
- `zod` - Runtime validation for API inputs

---

## Development Workflow

- **Package Manager**: npm or pnpm (to be decided)
- **Version Control**: Git
- **Deployment**: Push to GitHub → Auto-deploy on Vercel
- **Environment**: Node.js 18+ (Vercel default)

---

## Future Considerations

When expanding beyond Phase 1:

- **Database**: Consider Vercel Postgres or Supabase for storing summaries (Phase 2)
- **Authentication**: NextAuth.js for YouTube OAuth (Phase 2)
- **Transcription**: AssemblyAI for podcast support and speaker diarization (Phase 3)
- **Caching**: Redis for storing processed transcripts to avoid re-processing
