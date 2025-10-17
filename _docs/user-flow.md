# User Flow - Phase 1: End-to-End Summarizer

This document defines the user journey for Phase 1 of the podcast manager application. Phase 1 focuses solely on the core summarization feature.

---

## User Journey

### 1. Landing / Home Page
- User arrives at the application
- Sees a simple form with a text input field
- Input field prompts: "Enter podcast episode or YouTube video URL"
- Submit button to process the URL

### 2. URL Submission
- User pastes a podcast episode link or YouTube video URL into the text input
- User clicks submit button
- System validates the URL format

### 3. Processing with Progress Indication
The system processes the request and displays progress through the following stages:

**Stage 1: Fetching**
- Status message: "Fetching..."
- System retrieves the audio/video content from the provided URL

**Stage 2: Transcribing**
- Status message: "Transcribing..."
- System generates a transcript from the audio using a transcription API

**Stage 3: Summarizing**
- Status message: "Summarizing..."
- System processes the transcript through an LLM to generate key points

### 4. Summary Display
- Processing completes and summary appears on the same page
- Summary is displayed as bullet points
- User views the key takeaways from the podcast/video
- View-only display (no copy, download, or additional actions)

### 5. Next Action
- User can submit another URL to summarize a different episode
- Process repeats from step 2

---

## Key User Flow Characteristics

- **Single-purpose interface**: Only handles one-off summarization requests
- **Synchronous experience**: User waits for processing to complete and sees result immediately
- **No persistence**: No user accounts, login, or saved history (at this phase)
- **Linear flow**: URL input → Processing → Summary display → Repeat
- **Transparent processing**: User sees what's happening at each stage

---

## Out of Scope for Phase 1

The following features are NOT part of Phase 1:
- User accounts or authentication
- Saving summaries for later
- Playlist monitoring or automation
- Speaker tracking or diarization
- History of previously summarized content
- Exporting or sharing summaries
- Viewing full transcripts
