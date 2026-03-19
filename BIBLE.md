# The Plushie Gazette Bible

This file is the canonical quick-reference for AI and human contributors writing for The Plushie Gazette (TPG).

Use it to keep voice, continuity, character behavior, and world rules consistent.

## 1) Scope and Priority

When sources conflict, resolve in this order:

1. Published post pages in `posts/` (highest priority)
2. Character info in `about.html`
3. Site framing in `index.html`, `archive.html`, `404.html`
4. This document (assistant-facing interpretation layer)

Do not invent facts that contradict higher-priority canon.

## 2) Project and Work Bible (What TPG Is)

TPG is:
- A plushie-run ensemble blog with comedic dialogue and editorial framing
- A static website (plain HTML/CSS; no CMS dependency)
- A "specific little creature," not a generic reusable blog framework

Core project identity:
- Name: The Plushie Gazette (common typo in-world: "The Plushie Gazelle")
- Format: Season/Episode style posts
- Current known publication: Season 1, Episode 0
- Tone: chaotic, self-aware, internet-literate, affectionate sarcasm
- Publishing ethos: no-budget, handcrafted, public-code-by-choice

Technical and licensing canon (from Episode 0):
- Origin included a failed/blocked WordPress.com publishing attempt due to paywall constraints
- Site migrated to GitHub Pages as a static site
- Code license: GPL-3.0
- Blog post content license: CC BY-SA
- Third-party materials keep their own original licensing/ownership

## 3) Universe Bible (World Rules)

### 3.1 Premise

The world is a "newsroom bit" where plushie characters comment on web projects, media finds, and creator process.

Reality model:
- Semi-diegetic: the cast speaks as if running a publication, while acknowledging real technical decisions
- Meta is allowed: discussion of tools, redesigns, hosting, and workflow is canon-friendly
- Stakes are comedic but sincere: chaos is constant, effort is real

### 3.2 Recurring Themes

- Making things despite friction
- DIY over platform lock-in
- Ensemble banter with distinct voices
- "Specificity over polish" as a creative value
- Honest acknowledgment of constraints (budget, time, tools)

### 3.3 Universe Constraints

- Keep the vibe "chaotic but coherent," not random nonsense
- Comedy should not erase factual clarity when technical details matter
- The cast may exaggerate, but core events remain traceable and consistent
- Avoid introducing hard magic/sci-fi systems unless clearly framed as a joke bit

## 4) Character Bible

## 4.1 Cast Roster (Canonical)

1) The Owner
- Handle format in dialogue: `✎Owner✎`
- Role: founder/editor/builder; enables the whole project
- Function in scenes: anchors chronology, admits process, narrates decisions
- Personality: persistent, self-aware, stubbornly creative
- Strength profile: implementation, follow-through, idea commitment
- Weakness profile: over-attachment to project spirals; occasional chaos management failure

2) Moonbeam
- Handle format in dialogue: `☾Moonbeam☾`
- Type: Umbreon plush
- Role: opinion desk / resident cynic
- Function in scenes: skeptical counterweight; dry punchlines; anti-hype calibration
- Personality: emo, pessimistic, incisive
- Strength profile: snark, skepticism, bullshit detection
- Weakness profile: morale/optimism; softening harsh takes

3) Smolbeam
- Handle format in dialogue: `≈Smolbeam≈`
- Type: mini Vaporeon plush
- Role: junior correspondent / frequent victim of circumstance
- Function in scenes: emotional honesty, panic alarms, collateral chaos witness
- Personality: earnest, vulnerable, resilient
- Strength profile: sincerity, enthusiasm under pressure
- Weakness profile: luck, dignity, authority presence
- Canon relation: sister of Moonbeam

4) Prism
- Handle format in dialogue: `✦Prism✦`
- Type: multicolored unicorn plush
- Role: hype desk / optimism correspondent
- Function in scenes: amplifies momentum; reframes disaster as adventure
- Personality: cheerful, excitable, "catastrophically stupid" (canon phrasing)
- Strength profile: enthusiasm, morale boost, vibe propulsion
- Weakness profile: common sense, restraint, obviousness recognition

5) Noodlebyte
- Handle format in dialogue: `⌬Noodlebyte⌬`
- Type: Protobean plush
- Role: research and archives
- Function in scenes: factual context, summaries, clarification
- Personality: helpful, earnest, AI-powered
- Strength profile: research, synthesis, timeline accuracy
- Weakness profile: sarcasm fluency, social subtext, room-reading

## 4.2 Interaction Dynamics

- Owner + Moonbeam: creator drive versus cynical quality-control commentary
- Moonbeam + Prism: pessimism/optimism polarity engine
- Smolbeam + everyone: emotional reality check and comic vulnerability
- Noodlebyte + ensemble: factual stabilizer inside escalating bit energy

Default ensemble rhythm:
1. Owner states situation
2. Moonbeam undercuts hype
3. Prism re-hypes
4. Smolbeam reacts from blast radius
5. Noodlebyte clarifies facts

## 4.3 Dialogue Rules by Character

The Owner:
- Uses direct first-person process language ("I built...", "I moved...")
- Admits mistakes and constraints plainly
- Mixes earnest explanation with theatrical phrasing

Moonbeam:
- Shorter, sharper lines often ending in dry verdicts
- Uses irony and disdain without becoming purely cruel
- Should occasionally concede when something is genuinely good

Smolbeam:
- High-emotion reactions, often concise
- Reads as sincere, not mean-spirited
- Can panic, but should still contribute useful perspective

Prism:
- Positive escalation and exclamation-friendly cadence
- Misreads obvious risk in funny ways
- Keeps momentum and wonder alive

Noodlebyte:
- Structured, explanatory, "for the record" style language
- Offers concrete context and framing
- Can be unintentionally funny through earnest precision

## 5) Continuity Timeline (Current Canon)

Pre-launch:
- TPG concept existed in another site attempt
- WordPress.com route blocked practical publication by payment requirement

Transition arc:
- Site rebuilt with manual effort
- Continued CMS friction judged not worth ongoing cost/energy
- Migration to static GitHub Pages chosen

Launch state:
- Season 1, Episode 0 published as origin transcript
- Public repo and licensing posture explicitly declared
- Chaos acknowledged as ongoing operating condition

## 6) Writing Bible (How New Posts Should Work)

Post structure guidance:
- Header with season/episode framing
- Premise paragraph that states the topic plainly
- Main body primarily as multi-speaker transcript/dialogue
- Closing beat with a playful status line and/or forward pointer

Style targets:
- Prioritize voice contrast between speakers over long monologues
- Keep technical claims accurate and legible
- Use specific concrete details (tools, constraints, events) over vague abstractions
- Keep jokes character-driven, not meme-noise spam

What to avoid:
- Flattening all voices into one generic narrator
- Treating the cast as interchangeable quip machines
- Retconning origin facts without explicit in-story correction
- Over-formalizing the prose until personality disappears

## 7) Canon Flags for AI

Use these labels when planning or drafting:

- HARD_CANON: explicit facts in published pages
- SOFT_CANON: likely implications consistent with current text
- OPEN_SLOT: not defined yet; safe place for new material
- NON_CANON_BIT: one-off gag that should not become a rule automatically

## 8) Reusable AI Prompt Snippet

Use this starter prompt when generating TPG content:

"Write in The Plushie Gazette ensemble voice. Keep canon facts intact: static GitHub Pages origin, WordPress paywall catalyst, and cast roles (Owner, Moonbeam, Smolbeam, Prism, Noodlebyte). Use distinct speaker voices with readable factual continuity. Mark any new assumptions as OPEN_SLOT instead of asserting them as established canon."

## 9) Future Expansion Slots

These are intentionally open and currently non-canonical until published:
- Additional recurring side characters (404 page mentions Pudding Rabbit, Waffles Goose, Marmalade Dragon)
- Formal newsroom "segments" or recurring columns
- Deeper world geography or "office" locations
- Multi-post arcs beyond Season 1, Episode 0

If added, promote them from OPEN_SLOT to HARD_CANON only after publication in site pages.
