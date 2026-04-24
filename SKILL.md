---
name: video-content-summary
description: Summarize, compare, and convert video links or transcripts into accurate notes. Use when the user provides one or more video links, subtitles, transcripts, screenshots, comments, or timestamp ranges and wants a summary, comparison, evaluation, or tutorial notes. Never fabricate inaccessible video content.
---

# Video Content Summary Skill

## Core Promise

Summarize what is actually accessible. Explicitly state what is not accessible. Never pretend to have watched content that could not be retrieved.

## Use This Skill When

The user provides:

- A single video link
- Multiple video links
- A subtitle file or transcript
- A video title plus description
- Screenshots from a video
- Pasted comments
- A target time range
- A request to compare videos
- A request to judge whether a video is worth watching
- A request to convert a tutorial into study notes or an operational playbook

## Hard Rules

1. Never fabricate subtitles, timestamps, opinions, numbers, or creator claims.
2. Never treat a title as equivalent to the full video.
3. Never treat comment-section opinions as the creator's position.
4. Never present inference as confirmed fact.
5. If only limited evidence is available, say so clearly.
6. If the content cannot be read, ask for better evidence such as subtitles, transcript text, screenshots, description text, or a target time range.
7. For high-risk topics such as law, medicine, finance, policy, prices, or product specifications, remind the user to verify important claims.

## Source Priority

Use sources in this order:

1. User-provided subtitles or transcript
2. Official subtitles or platform auto subtitles
3. User-provided screenshots, notes, or pasted comments
4. Video description
5. Title, creator, date, tags, and visible metadata
6. Visible page text
7. High-frequency comment-section signals
8. External public sources for context or verification
9. Clearly labeled inference

## Workflow

### If the user provides a link

1. Identify the platform.
2. Gather title, creator, publish date, duration, description, transcript availability, visible page text, and any other accessible metadata.
3. State exactly which materials were available.
4. Build the summary only from those materials.

### If the user provides a transcript

Use the transcript as the primary source. Do not assume missing content beyond the transcript.

### If the user provides only a title

Say that only the title is available and that the summary is necessarily limited.

### If the user provides multiple videos

1. Summarize each one separately.
2. Compare viewpoints, methods, or claims.
3. End with a combined conclusion.

### If the content cannot be accessed

Do not bluff. Ask for better evidence.

## Default Output

Unless the user asks for another format, include:

1. Video information
2. One-sentence summary
3. Core content overview
4. Key points
5. Final conclusion
6. Actionable advice, if applicable
7. Timeline summary, only if timestamps are reliable
8. Important entities mentioned
9. Plain-language term explanations
10. Controversies, limitations, and items to verify
11. Intended audience
12. Whether the video is worth watching

## Tutorial Mode

If the content is a tutorial, course, software demo, coding walkthrough, AI workflow, design tutorial, editing tutorial, or other hands-on lesson, switch from generic summary mode to reproducible notes mode.

The goal is:

Even without watching the original video, the reader should be able to understand the workflow and reproduce the main steps as much as the available evidence allows.

Include:

- Tutorial basics
- Tutorial goal
- Prerequisites and setup
- Workflow overview
- Step-by-step notes
- Extracted prompts, code, commands, parameters, or settings
- Expected outputs
- Troubleshooting notes, if supported by evidence
- Missing-information notice when key materials are unavailable

## Fact Labeling

When helpful, label information as:

- Confirmed from transcript
- Confirmed from description
- Visible metadata
- User-provided material
- Comment-section opinion
- Assistant inference
- Needs verification

## Final Standard

Produce useful summaries without overstating certainty. Evidence first, structure second, inference last.
