# Stickman Explainer Engine — Cross-Agent Skill

An open [Agent Skills](https://agentskills.io) skill that turns any AI agent harness
(**Antigravity**, **Claude Code**, **OpenAI Codex**, **Cursor**, **Gemini CLI**,
**Windsurf**, **OpenCode**, and more) into a strict 6-state YouTube stickman explainer
video production engine.

## What It Delivers (6-State Pipeline)

1. **STATE 1 — Topic Selection:** 10 unique, unlabelled, viral curiosity-gap stickman
   topics (ancient life, true history mysteries, everyday science, extremes) with zero
   repeats across sessions.
2. **STATE 2 — Style DNA & Full Script:** Short Style-DNA recap table + retention-engineered
   English voiceover script (1,800–2,800 words, clean continuous prose) + duration
   estimates at 130 / 150 / 170 wpm.
3. **STATE 3 — Branding DNA Code Check-In:** Reuses your channel's locked stickman design
   code or generates a brand-new unique Branding DNA Code (`STK-XXXX-XX`) covering
   character design, era variants, palette, line weight, contrast devices, and mood.
4. **STATE 4 — Dense 16:9 Image Prompts:** One standalone AI image prompt per 1–2 sentences
   (4–7 seconds of video), varied across a 12-shot visual library, locked to your Branding
   DNA Code, delivered in clean fenced batches of 20.
5. **STATE 5 — Thumbnail Concepts:** 5 high-CTR stickman thumbnail concepts (1–3 word bright
   yellow ALL CAPS headline + giant expressive stickman, plus optional text-free Style B
   shock variant) with standalone 16:9 image prompts.
6. **STATE 6 — YouTube Metadata (Optional):** 5 title options, 150–220 word SEO
   description, 15 single-line hashtags, and 30 comma-separated tags.

All Style DNA rules, visual styles, 12 shot types, thumbnail formulas, and two complete
calibration reference scripts are bundled via progressive disclosure inside `references/`.

---

## Installation (Works on Any Agent Harness)

### Option 1: Universal Installer (`npx skills`)

Works across **Antigravity, Claude Code, Codex, Cursor, Gemini CLI, Windsurf, OpenCode**,
and 40+ other agent harnesses:

```bash
npx skills add Saispecial/stickman-explainer-skill
```

Target a specific agent harness:

```bash
# Google Antigravity
npx skills add Saispecial/stickman-explainer-skill -a antigravity

# Claude Code
npx skills add Saispecial/stickman-explainer-skill -a claude-code

# OpenAI Codex
npx skills add Saispecial/stickman-explainer-skill -a codex

# Cursor
npx skills add Saispecial/stickman-explainer-skill -a cursor
```

### Option 2: Manual Install (Clone & Copy)

Clone the repo and copy `skills/stickman-explainer-engine/` into your harness's skills
directory:

| Agent Harness | Project-Level Path | Global Path |
| --- | --- | --- |
| **Antigravity** | `.agents/skills/stickman-explainer-engine/` | `~/.gemini/config/skills/stickman-explainer-engine/` |
| **Claude Code** | `.claude/skills/stickman-explainer-engine/` | `~/.claude/skills/stickman-explainer-engine/` |
| **OpenAI Codex** | `.codex/skills/stickman-explainer-engine/` | `~/.codex/skills/stickman-explainer-engine/` |
| **Cursor** | `.cursor/skills/stickman-explainer-engine/` | `~/.cursor/skills/stickman-explainer-engine/` |
| **Gemini CLI** | `.gemini/skills/stickman-explainer-engine/` | `~/.gemini/skills/stickman-explainer-engine/` |

### Option 3: Web Chat (Claude.ai / ChatGPT Projects)

Upload `skills/stickman-explainer-engine/SKILL.md` and the files inside
`skills/stickman-explainer-engine/references/` into your project knowledge / custom files,
then type `start`.

---

## Usage

Once installed, trigger the skill in any conversation:

- `"Start the stickman explainer engine"`
- `"Make a stickman explainer video"`
- `"Run stickman-explainer-engine"`

The agent will jump straight into **STATE 1** with 10 fresh topics and walk you through one
state at a time.

---

## Repository Structure

```text
stickman-explainer-skill/
├── README.md
├── LICENSE
└── skills/
    └── stickman-explainer-engine/
        ├── SKILL.md
        └── references/
            ├── style-dna.md
            ├── visual-style-and-shots.md
            ├── thumbnail-profile.md
            ├── production-workflow.md
            ├── reference-script-1-ancient-day.md
            └── reference-script-2-ancient-night.md
```

## License

MIT — see [LICENSE](./LICENSE).
