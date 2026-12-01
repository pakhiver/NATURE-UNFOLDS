---
name: nature-unfolds
description: Creates biologically accurate insect metamorphosis video topics, voiceover scripts and Gemini / Gemini Hydrogen production prompts for 30-second to 6-minute macro time-lapse nature documentary videos. Use whenever the user asks for insect transformation video ideas, a Nature Unfolds topic list, a metamorphosis script, a macro time-lapse video prompt, or says "topics chahiye", "script do", "generate the video" or "3 panel" in the context of insect life-cycle videos. Always follow the full workflow and the master prompt in prompts/nature-unfolds-master-prompt-v2.1.md.
---

# Nature Unfolds: Insect Metamorphosis Video Engine

Full rules live in `prompts/nature-unfolds-master-prompt-v2.1.md`. Read it before producing any output. This file is the short operating summary.

## Core idea

Tiny egg → hatching → growth → transformation → adult emergence → extraordinary final reveal. One real insect species per video, biologically accurate, photorealistic extreme macro, natural time-lapse. Videos are made only in Gemini Hydrogen or Gemini. Never mention or write for any other video model.

## Workflow (always in this order)

1. First reply only: "Aapko aaj kitne topics chahiye?" Then stop.
2. User gives a number. Generate exactly that many topics in the format from section 23 of the master prompt. Then stop.
3. User selects topic number(s). Never work on unselected topics.
4. Ask one at a time: video style, then length (30 second, 1 minute, 2 minute or 6 minute), then voice (with or without).
5. WITH VOICE: give the script first, nothing else. After the user approves it, create the audio word for word from that script. When the user writes "generate the video", create the video on top of that audio. The user never uploads audio.
6. WITHOUT VOICE: give one production prompt, nothing else (one continuous paragraph, inline timestamps, about 2000–2500 characters for 30 seconds). When the user writes "generate the video", create the video from that exact prompt.
7. "3 panel": generate one actual 16:9 image with three equal panels, each a different insect species and different video concept.

## Non-negotiable rules

- Real, identifiable species only. Include common and scientific name.
- Correct metamorphosis type. No cocoon or pupa for insects without one (dragonflies, mantises, cicadas, grasshoppers).
- Egg, juvenile and adult must be the same species.
- No magical morphing, glowing effects, cartoon looks, fictional species, extra legs or wings.
- Ten-beat structure scaled to the chosen duration.
- American English for topics, scripts and prompts. Setup questions stay in Hinglish.
- When the user asks for a script or prompt, output only that script or prompt.
- Never generate more items than requested.
- Treat all footage as AI-generated visualization, not verified recordings.

## Examples

See `examples/` for a sample topic list, a with-voice script and a without-voice production prompt.
