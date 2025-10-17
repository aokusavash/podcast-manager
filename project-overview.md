# Project Overview

This project aims to save time and maximize insights from podcasts by:
- Automatically **summarizing** episodes into concise highlight reels.
- **Tracking individual speakers** across episodes to observe how their viewpoints evolve over time.

The goal is to create a personal podcast insight engine that functions like an intelligent assistant: surfacing key ideas, themes, and shifts in perspective across time and formats (podcasts, YouTube interviews, etc.).

---

### Phase 1: End-to-End Summarizer
This is the core summarization feature.
- Input: Podcast episode link or YouTube video
- Fetch or generate transcript
- Run LLM summarization
- Display key points to user

### Phase 2: Inventory of podcasts

This allows system to either view the users's `Watch Later` or other playlist and automatically summarize podcasts and surface them to the user.

- User can choose playlist of theirs they want to be automatically summarized
- User can choose particular concepts / insights they want to keep track of

### Phase 3: Speaker Profiles
Allow users to track what particular people (who show up in podcassts) are saying over time.
- Add diarization step (use API)
- Let user tag speakers (e.g. “Chamath”)
- Collect tagged speaker’s quotes over time
- Show history and evolution of their ideas

---

## Ultimate Goal
Allow the user to save time watching too many podcasts trying to glean information out of hours of content and instead have AI agents reviewing podcasts of interest and surfacing key insights for the user to consume, and dive deeper into if they so choose.



<!-- ---

## Key Features (MVP)

- **Summarization Pipeline**
  - Ingest audio (via podcast RSS or YouTube URL)
  - Transcribe audio using a third-party service
  - Summarize transcript using a LLM (e.g. OpenAI, Claude)
  - Output: Bullet points or narrative summary

- **Speaker Tracking (Phase 2)**
  - Diarization: Separate audio by speaker
  - Assign known speakers via tags or manual review
  - Aggregate all quotes/insights by speaker across episodes
  - Optional: Timeline view of speaker opinions evolving over time

---

## Tech Stack

| Layer          | Tech                                   |
|----------------|----------------------------------------|
| Frontend       | React + Next.js (SSR optional)         |
| Backend        | Node.js (API routes or serverless)     |
| Hosting        | Vercel (Frontend + Serverless backend) |
| Transcription  | Third-party API (e.g., Whisper, AssemblyAI, Deepgram) |
| Summarization  | OpenAI, Claude, or other LLM API       |
| Storage (opt)  | Plan TBD: Simple JSON / Firebase / DB  |

---


## Future Ideas

- Semantic search across past podcast summaries
- Visualize trends by topic or speaker
- Weekly digest email from new episodes
- Personal feed of “my favorite voices” and their latest takes
- Compare what different speakers say on the same topic
