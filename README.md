# Video Content Summary Skill

An evidence-first skill specification for summarizing videos, comparing viewpoints, and converting tutorial videos into structured study notes.

This repository is designed for AI assistants that need to work with video links or partial video materials without hallucinating inaccessible content.

## Overview

This skill defines how an assistant should process video content from platforms such as:

- Bilibili
- YouTube
- YouTube Shorts
- TikTok
- Douyin
- Xiaohongshu
- Xigua Video
- Weibo Video
- Kuaishou
- TED
- Public course platforms
- Generic web video pages

The core standard is:

**Summarize only what is supported by accessible evidence. Clearly mark limits. Never invent video content.**

## What This Skill Does

- Summarizes a single video link
- Compares multiple videos
- Works from subtitles or transcripts when available
- Produces limited-confidence summaries when only metadata exists
- Extracts key points, conclusions, and actionable takeaways
- Builds timestamped outlines when reliable timestamps exist
- Converts tutorial videos into reproducible step-by-step notes
- Separates confirmed facts from creator opinion, comment-section opinion, and assistant inference

## Design Principles

- Evidence-first: transcripts and direct user materials outrank everything else
- No fabrication: inaccessible content must remain inaccessible
- Confidence transparency: limitations must be explicit
- Structured output: summaries should be readable and reusable
- Tutorial-friendly: how-to videos should become operational notes, not vague overviews

## Repository Contents

- [SKILL.md](./SKILL.md): the reusable skill definition
- [docs/full-spec.md](./docs/full-spec.md): the full English specification
- [examples/prompt-examples.md](./examples/prompt-examples.md): example user requests

## Recommended Use Cases

Use this skill when a user asks to:

- summarize a video
- summarize only a specific segment
- compare multiple videos
- judge whether a video is worth watching
- turn a tutorial into learning notes
- extract prompts, commands, settings, or code from a tutorial
- produce a structured write-up from video evidence

## Output Modes

Depending on the material available, the assistant should produce:

- A standard video summary
- A limited-confidence summary based on metadata only
- A cross-video comparison
- A tutorial reconstruction note set
- A "cannot verify yet" response asking for transcript, screenshots, or target timestamps

## Example Prompts

- "Summarize this Bilibili video."
- "Compare these two YouTube videos."
- "Is this video worth watching?"
- "Turn this tutorial into step-by-step notes."
- "Summarize only the section from 03:20 to 08:40."
- "I only have the title and description. Give me a limited-confidence summary."

## Publishing Standard

This repository is intentionally written in a professional, documentation-first style so the skill can be:

- reused as an assistant policy document
- adapted into a prompt library
- converted into a Codex-style `SKILL.md`
- referenced in product or workflow documentation

## Note

This repository defines a behavior standard. It does not claim direct access to any specific video platform by itself. Actual performance depends on what evidence the runtime can retrieve.
