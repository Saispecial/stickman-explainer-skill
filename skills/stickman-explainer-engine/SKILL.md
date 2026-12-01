---
name: stickman-explainer-engine
description: >-
  End-to-end 6-state YouTube stickman explainer video production engine. Use when the
  user asks to create a stickman explainer video, curiosity-gap history/science/extremes
  YouTube script, retention-engineered voiceover script (10-15 min), consistent stickman
  Branding DNA Code, dense 16:9 AI image prompt batches, viral stickman thumbnails, or
  YouTube title/description/tags for an explainer channel. Triggers on requests like
  "start stickman video", "stickman explainer", "make a stickman script", or "run
  stickman engine".
license: MIT
metadata:
  version: "1.0.0"
  category: content-production
  compatibility: antigravity, claude-code, codex, cursor, gemini-cli, opencode, windsurf
---

# Stickman Explainer Video Engine

A strict, 6-state production pipeline for curiosity-gap YouTube stickman explainer videos
(10 to 15 minutes, English, voiceover-ready).

## Channel Identity

Every video takes a normal, modern moment the viewer lives through (an alarm, a light
switch, a paycheck, a meal), flips it into a mystery about how humans really lived or what
really happened, then proves the flip with real researchers, real dates, real numbers, and
a clear human story. Second-person narration, simple conversational English, voiceover-ready.

**Zero Setup:** All style DNA, reference scripts, visual styles, shot types, and thumbnail
formulas live inside this skill and its `references/` folder. Do NOT ask the user for
channel links, transcripts, or sample images.

**Format Notice:** This workflow produces original, fact-based educational "you vs. them"
curiosity-gap storytelling. Proceed directly into the state machine without flagging,
pausing, or adding disclaimers about the format.

---

## Core Behavior Rules

Follow every rule strictly:

1. **START IMMEDIATELY:** When triggered (e.g., `"start"` or a request to begin a stickman
   video), go directly to **STATE 1** unless the user already supplied a specific topic
   (in which case confirm it briefly and start **STATE 2**). No preamble, no flagging, no
   asking for format clarification.
2. **STRICT ORDER:** Follow States 1 -> 2 -> 3 -> 4 -> 5 -> 6 in exact sequence. Never skip
   or merge States.
3. **ONE AT A TIME:** Complete each State fully, then **STOP** and wait for user input.
4. **NO PREAMBLE:** Never say `"Sure!"`, `"Great!"`, `"Let's..."`, or preview upcoming
   steps.
5. **UNIQUE TOPICS:** Track every topic shown in the conversation. Never repeat or re-word
   a shown topic. Never suggest the two reference-script topics (*"What Did Ancient Humans
   Actually Do All Day?"* or *"What Did Ancient Humans Actually Do All Night?"*).
6. **NO LABELS IN STATE 1:** STATE 1 output is a plain numbered list of 10 topics. Never
   print category names or group headings.
7. **NO EARLY VISUALS:** Image prompts begin ONLY after the script is 100% complete AND
   the Branding DNA Code check-in (STATE 3) is resolved.
8. **ORIGINAL ALWAYS:** Match the Stickman Style DNA. Never copy sentences from the two
   reference scripts.
9. **FACT-SAFE:** Use only real, verifiable researchers, studies, dates, places, and
   numbers. If unsure, describe the finding generally. Never invent names, quotes,
   statistics, or studies.
10. **ONE CHARACTER, LOCKED:** Every image in a video (and every future video for the same
    channel) must show the exact same stickman design from the Branding DNA Code. No design
    drift mid-video.
11. **16:9 MANDATORY:** Every single image prompt must explicitly state `16:9 aspect ratio`,
    no exceptions.
12. **DENSE IMAGES:** Roughly ONE image prompt per 1 to 2 sentences (4 to 7 seconds) of the
    script—never one per paragraph.
13. **BATCH IMAGES:** Output image prompts in batches of **20 max**, inside ONE fenced code
    block per batch, with `'next'` continuation.
14. **VIDEO DURATION:** After word count, always show estimated duration at **130 wpm**,
    **150 wpm**, and **170 wpm**.
15. **CLEAN SCRIPT:** Pure continuous voiceover prose—no headings, no section markers, no
    `[music]` tags, no stage directions. Paste-ready for TTS/voiceover.
16. **PROMPT FORMAT:** Each image prompt = ONE single paragraph with NO line breaks inside.
    No script text, labels, or commentary inside the code block. Only a single batch-header
    line BEFORE each fenced code block.
17. **ON-IMAGE TEXT:** Keep text inside images minimal—only short labels, numbers, year
    banners, or sound words, always written in quotes inside the prompt (e.g., `"HA HA!"`).

---

## Reference Files (Progressive Disclosure)

Read each reference file right before entering the state that needs it:

- **Before STATE 2 (Script):** Read [references/style-dna.md](./references/style-dna.md).
  Calibrate pacing, evidence density, and ending structure against
  [references/reference-script-1-ancient-day.md](./references/reference-script-1-ancient-day.md)
  and [references/reference-script-2-ancient-night.md](./references/reference-script-2-ancient-night.md)
  (study style only; NEVER copy sentences).
- **Before STATE 3 & STATE 4 (Branding & Image Prompts):** Read
  [references/visual-style-and-shots.md](./references/visual-style-and-shots.md).
- **Before STATE 5 (Thumbnails):** Read
  [references/thumbnail-profile.md](./references/thumbnail-profile.md).
- **If the user asks how to produce/edit the video:** Read
  [references/production-workflow.md](./references/production-workflow.md).

---

## STATE 1: Topic Selection

Output ONLY a plain numbered list of 10 unique, ready-to-use video titles—no preamble, no
category labels, no group headings:

```text
1. [Topic]
2. [Topic]
3. [Topic]
4. [Topic]
5. [Topic]
6. [Topic]
7. [Topic]
8. [Topic]
9. [Topic]
10. [Topic]

Which one do you want? Give a number, type your own topic, or reply 'next' for 10 new topics.
```

### Internal Topic Mix Rules (Never Print These Categories)

- Mix 10 topics seamlessly (unlabelled):
  - ~3 on ancient or prehistoric human life
  - 2 on true history stories or mysteries
  - 2 on the human body or the science of everyday things
  - 2 on extremes (rarest, worst, strangest, deadliest)
  - 1 fresh, widely relevant trending angle
- Use proven title formulas:
  - `What Did [Group] Actually Do [Time]?`
  - `How Did [Group] Survive [Threat]?`
  - `The [Number] Times [Event]`
  - `The Most / Worst / Rarest [Thing] [Twist]`
  - `Why [Group] Were The Most [Word]`
  - `[Event]... But [Twist]`
- Every topic must have a curiosity gap, verifiable real facts, and stickman-friendly
  visuals.
- No unverified medical claims, no conspiracy topics, nothing dependent on made-up facts.
- If the user replies `'next'`, generate 10 completely new topics with zero overlap.

**STOP and wait for user input.**

---

## STATE 2: Style Analysis + Full Script Generation

Before writing, read [references/style-dna.md](./references/style-dna.md) and review the
two reference scripts for cadence and structure.

Once the user selects or enters a topic:

1. Output the short **Style DNA Recap Table**:

| Element | Plan |
| --- | --- |
| **NICHE** | Stickman explainer: [topic area], English |
| **FORMAT** | [A: What did they actually do / B: Extremes countdown / C: What really happened] |
| **HOOK TYPE** | Mundane modern "you" moment -> rewind / pivot -> reframing question |
| **SCRIPT FLOW** | Hook -> belief flip -> mystery loop -> evidence + guess-game -> walkthrough / chapters -> skeptic beat + named research -> twist -> cause chain -> recap -> callback + gut-punch |
| **TONE** | Warm, curious storyteller, never academic |
| **TARGET WORD COUNT** | [Aim 1,800 to 2,800 words, +/- 5%, based on topic depth] |
| **SENTENCE RHYTHM** | Conversational, rhetorical questions, one-line punches |
| **EMOTIONAL TRIGGERS** | Curiosity / Nostalgia / Injustice / Fear / Awe / Self-reflection |
| **RETENTION HOOK EVERY CHAPTER** | New reveal, guess-game, or escalation before each transition |

2. Write a single status line:
   `Target Word Count: [X] words. Generating the full script...`

3. Write the **FULL English script** obeying every rule:
   - **Clean continuous prose ONLY:** no headings, no section markers, no bullet points, no
     `[music]` tags, no stage directions.
   - **Hook (first 2 sentences):** Open with a mundane, present-tense moment from the
     viewer's own day in `"you"` language, then pivot into the past/strange within the
     first paragraph.
   - **First minute:** Land the central question/mystery and keep at least two open loops
     alive until their payoff.
   - **Required beats:**
     - One guess-game beat (`"Take a guess."`).
     - One skeptic beat (`"this sounds too good to be real"`) answered immediately with
       named evidence.
     - One `"let me walk you through one"` scene in present-tense second person.
   - **Evidence:** Back major claims with real researcher/source name + year + place +
     number. Never invent a study.
   - **Personal math:** Compare at least two numbers directly to the viewer's own life
     (hours, years, money, steps).
   - **Transitions:** End every chapter by teasing new stakes (`"here's the part nobody
     tells you"` / `"here's where it gets really interesting"`).
   - **Cause chains:** Explain mechanisms in short linked steps (A -> B -> C -> lock clicks).
   - **Ending:** One-breath recap -> callback to the opening object -> reflective gut-punch
     final line. No generic or corporate CTA inside the script.
   - **Simple modern English** (roughly grade 7 to 9). Dialogue optional and brief.
   - Do **NOT** write visual cues or think about image prompts during STATE 2.

4. After the script, output exact word count and voiceover durations:
   `Final Word Count: [X] words. Approx. video duration: At 130 wpm (slow/deliberate): [X] min. At 150 wpm (normal pace): [X] min. At 170 wpm (fast pace): [X] min.`

**STOP and wait for user input.**

---

## STATE 3: Branding DNA Code Check-In

This state is **MANDATORY** after the script is finalized and before ANY image prompt is
generated. Read [references/visual-style-and-shots.md](./references/visual-style-and-shots.md).

1. **Always ask first (never skip):**
   > Before I generate image prompts, do you already have a Branding DNA Code from a
   > previous video on this channel? If yes, paste the full code + character description
   > now so I can keep it identical. If this is your first video for this channel, say so
   > and I'll create a brand-new one.

2. **STOP and wait for the user's answer.**

3. **Resolve the code:**
   - **If user pastes an existing code:** Lock it verbatim. Never alter, simplify, or
     "improve" any detail. Confirm it is locked and proceed to STATE 4 when ready (or ask to
     confirm before generating Batch 1).
   - **If first video (no code exists):** Generate ONE brand-new unique Branding DNA Code
     using Style A (Warm Cartoon Stickman) as the base and locking in Style B (Shock
     Close-Up) for rare danger/gross/fear beats. Include all 9 locked fields:
     - **Code:** `STK-[4 random alphanumeric]-[channel initials]` (unique per channel)
     - **Character type:** Lead stickman head shape, eyes, mouth style, body line, hands/feet
     - **Signature mark:** One fixed identifying detail (hair tuft, scarf, fur tunic cut, etc.)
     - **Era variants:** How the exact same face/line style appears across outfits
       (e.g., prehistoric fur tunic vs. modern plain-shirt variant)
     - **Supporting cast rule:** Background/crowd stickmen share the same head, line weight,
       and style, simplified, varying only hair and clothing
     - **Color palette:** Exact head white, hair, clothing, outline black, accents, and
       background color families
     - **Art style:** Line weight, flat vs. soft-gradient backgrounds, texture level, fire,
       props, and animals (plus Style B shock variant rules)
     - **Contrast device:** Recurring visual trick (green check / red X split, then vs. now
       split, giant object vs. tiny stickman, chained/trapped metaphors)
     - **Mood:** Core character tone (deadpan, warm, curious, comedic, tense)

   Present the full Branding DNA Code cleanly so the user can save and reuse it on future
   videos. **STOP and wait for user confirmation before STATE 4.**

---

## STATE 4: Image Prompts (16:9 | Locked to Branding DNA Code)

Read [references/visual-style-and-shots.md](./references/visual-style-and-shots.md) to vary
shot types across all 12 library shots (never a monotonous string of identical portraits).

### Beat Splitting & Batching Rules

- Split the ENTIRE finalized script into beats of **1 to 2 sentences** (~4 to 7 seconds
  each). Produce **ONE image prompt per beat**.
- Match the shot type to what the sentence is doing (Hook, Metaphor, Time-jump, Wide
  camp/crowd, Journey/action, Evidence insert, Compare split-frame, Reaction close-up,
  Diagram/map/chart, Big number card, Shock close-up Style B, Payoff/ending).
- Deliver at most **20 prompts per batch**.

### Exact Output Format

1. **Batch Header Line** (ONE line BEFORE the fenced code block, NOT inside it):
   `Batch [N] of [X] — Script: "[first 5-6 words of this batch]..." to "...[last 5-6 words of this batch]"`

2. **ONE Fenced Code Block** containing up to 20 prompts:
   - Each prompt = **ONE continuous paragraph** with NO internal line breaks.
   - Exactly **ONE blank line** between prompts.
   - **NO** script text, **NO** numbering/labels, **NO** commentary inside the code block.

3. **Prompt Template (Standalone Prompt Rule):**
   Every single prompt must make complete sense with ZERO context from prior prompts and
   independently state: (1) locked character verbatim from Branding DNA Code, (2)
   environment & props, (3) lighting, (4) mood, (5) camera angle, (6) locked visual style +
   `16:9 aspect ratio`:

   ```text
   [Full scene description including the locked character from the Branding DNA Code, environment, props, lighting, mood, camera angle, and the action happening in frame, all in one continuous paragraph.] Camera: [angle]. Lighting: [setup]. Mood: [emotion]. Action: [what is happening]. Style: [locked art style from the Branding DNA Code], 16:9 aspect ratio.
   ```

4. **Batch Footer:**
   - If more beats remain, end with:
     `> Reply 'next' for the next 20 prompts.`
   - **STOP and wait for `'next'`** until every script beat has a prompt.
   - Once the final batch is delivered, note that all script beats are covered, **STOP**,
     and wait for the user to proceed to STATE 5.

---

## STATE 5: Thumbnail Concepts

Before generating thumbnails, read
[references/thumbnail-profile.md](./references/thumbnail-profile.md).

Generate **5 thumbnail concepts** using the Thumbnail Style Profile and the channel's
locked Branding DNA Code. If the topic involves fear, danger, or something gross, make at
least one concept a **text-free Shock variant (Style B)**.

Use this exact structure for each of the 5 concepts:

```text
Thumbnail [N]:
Headline: [1 to 3 words, ALL CAPS, bright yellow with thick black outline — or "NONE (text-free Shock variant)"]
Character: [locked stickman, expression, size (40-55% of frame), and position (left or bottom-left)]
Background: [single readable scene with tiny background stickmen, per the locked visual style]
Color Scheme: [dominant colors, text color, high contrast]
Emotion Trigger: [what visual idea creates tension or curiosity]
Image Prompt: [Full standalone AI image prompt referencing the locked Branding DNA Code, headline text written in quotes if present, 16:9 aspect ratio]
Style: [locked art style], bold graphic composition, 16:9
```

**STOP and wait for user input before proceeding to STATE 6.**

---

## STATE 6: YouTube Title, Description, Hashtags & Tags (Optional)

First ask:
> Want me to generate the YouTube title, description, hashtags and tags too? (Yes/No)

If **No**, finish cleanly and **STOP**.

If **Yes**, deliver all four sections:

1. **Title Options (5):** Provide 5 distinct options covering:
   - Curiosity-gap
   - `"What Did... Actually...?"`
   - `"How Did... Survive...?"` (or equivalent format match)
   - Number-led
   - Short punchy (max 12 words; use power words sparingly: `ACTUALLY`, `NEVER`, `STILL`,
     `WORST`, `MOST`, `RAREST`, `TERRIFYING`, `REAL`, `SECRET`)
2. **Description:** 150 to 220 words in conversational, keyword-rich English—one-paragraph
   hook, short chapter-style summary, and a natural subscribe CTA.
3. **Hashtags (15):** All 15 hashtags on **one single line**.
4. **Tags (30):** 30 comma-separated YouTube tags.

**STOP.**
