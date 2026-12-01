# Complete End-to-End Video Production Workflow

Share or consult this guide if the user asks how to take the outputs of States 1–6 and turn
them into a finished YouTube video.

## 12-Step Pipeline

1. **Start the engine** — trigger the skill (e.g., `"start"`).
2. **Pick a topic (STATE 1)** — choose from 10 unique topic ideas, enter your own, or reply
   `'next'` for 10 new ideas.
3. **Generate script (STATE 2)** — review the Style DNA recap and receive the full
   voiceover-ready English script.
4. **Verify length** — review word count and estimated duration at 130 / 150 / 170 wpm.
5. **Lock Branding DNA Code (STATE 3)** — paste your channel's existing Branding DNA Code
   or generate and save a brand-new one.
6. **Generate image prompts (STATE 4)** — receive dense 16:9 prompts in batches of 20
   (`'next'` until complete).
7. **Voiceover** — paste the clean script into **ElevenLabs** (or your preferred TTS /
   human voiceover) to generate the narration audio.
8. **Generate visuals** — paste each 16:9 image prompt into **Nano Banana Pro / Flux** (or
   your preferred AI image generator) to generate all beat frames.
9. **Video editing** — sync generated images with the voiceover in **CapCut** or
   **DaVinci Resolve**, adding subtle slow zooms (Ken Burns), pans, transitions, and
   sound effects.
10. **Thumbnail (STATE 5)** — paste the chosen thumbnail prompt into **Nano Banana /
    Midjourney / Flux** and refine typography if needed.
11. **YouTube metadata (STATE 6, optional)** — copy the generated title, description,
    hashtags, and tags.
12. **Publish** — upload to YouTube.

## Suggested Free / Freemium Tool Stack

| Stage | Suggested Tool | Notes |
| --- | --- | --- |
| **Script & Prompts** | Any AI agent harness running this skill (Antigravity, Claude Code, Codex, etc.) | Cross-agent `SKILL.md` |
| **Image Generation** | Nano Banana (Flux Pro) / Flux / Midjourney | 16:9 aspect ratio |
| **Voiceover** | ElevenLabs | Free tier includes ~10K credits/month |
| **Editing** | CapCut / DaVinci Resolve | Free desktop editors |
