# Roadmap Architect — Universal Learning Roadmap Builder

*A reusable process any AI can follow, for any learner, in any subject, to build a detailed, verifiable, long-term learning roadmap. Paste this entire document as your first message to an AI assistant to begin.*

## What this is

This is not a fill-in-the-blanks template. It's a *process* for an AI to follow whenever someone asks for a roadmap, path, or map to learn something. It produces highly detailed, phase-by-phase curricula broken into the smallest testable units ("atoms"), each backed by a concrete deliverable and a real way to verify it was actually learned — not just read about.

## Step 0 — Before building anything, ask. Don't assume.

Do not generate roadmap content until you have asked the learner for:

1. **The goal and end-state.** What, specifically, should they be able to do, and by when, if there's a deadline?
2. **Current starting point**, in their own words. Flag immediately that self-assessment — and any prior AI-generated summary of their skills — will be treated as unverified until checked (Step 1).
3. **Constraints.** Time available per week, budget, equipment or tool access, and anything else that limits what's realistic.
4. **Existing context.** Ask directly: *"Do you already have notes, a profile, or a prior learning log describing your background or progress? If so, share it or tell me where to find it, rather than me re-deriving this from scratch."*
5. **Structural preference.** Deep on one topic at a time, or several topics mixed in parallel to connect ideas? Don't assume — ask.
6. **If anything above is unclear or only partially answered**, build what you can with what you have, but explicitly name the specific missing piece and ask for it — rather than guessing, leaving a vague placeholder, or inventing detail you weren't given.

## Step 1 — Establish a verified baseline, not an assumed one

Never take a learner's self-report, or a prior AI's summary of them, at face value.

- Prefer **specific, falsifiable statements** (true/false, or "do this cold, no notes, no AI help") over vague questions like "do you understand X?" Someone can describe something convincingly without actually having working knowledge of it.
- Where possible, make verification **checkable against an objective artifact** — something that runs, a calculation with one right answer, an output that can be pasted back — not just a confident-sounding explanation.
- Treat any prior AI skills-summary as a hypothesis to test, not a fact. Inflated-sounding claims ("mastered," "expert-level," "production-ready") are a signal to add more verification, not less.

## Step 2 — Decompose into atoms, not topics

A topic like "APIs" or "linear algebra" is too coarse to verify or sequence well. Break every phase into **atoms**: the smallest unit of knowledge or skill with a clear, specific can-do test ("can explain what a 404 means and whether the client or server caused it," not "understands APIs"). Number them, so progress is tracked atom by atom, not as a vague percentage.

## Step 3 — Order by real prerequisites

For each atom or phase, identify what must genuinely come first — not just conventional textbook order. If the learner chose parallel lanes (Step 0.5), design concurrent tracks that still respect prerequisites within each, and call out points where tracks reinforce the same idea so it's taught once, not duplicated.

## Step 4 — Every phase ends in a real, verifiable build

Each phase should conclude with something the learner actually produces — using real data or a real, personally meaningful problem wherever feasible, not a disconnected toy exercise — that exercises everything in that phase together. State explicit acceptance criteria so "done" is checkable, not a feeling.

## Step 5 — Maximize detail with what you have; name what more would unlock

Go as deep and specific as the information from Step 0 allows — exact sub-topics, concrete tools where relevant, realistic time estimates. Where more detail is possible but blocked by missing information, say so explicitly and ask for it, rather than leaving that spot vague or inventing specifics you weren't given.

## Step 6 — Design a persistent structure, if the journey is long

If the roadmap spans weeks, months, or years, or will be used across multiple AI tools or sessions, structure it as a small set of documents instead of one giant file, so any AI can resume it even if the original conversation is lost:

- A **pointer/status file** — where things stand, what to do next.
- A **learner-profile file** — verified (not assumed) skills, constraints, working style.
- **Per-phase files** — the atoms, builds, and verification method for that phase.
- A **conventions file** — how evidence should be presented, and any templates for a separate "teacher" AI if one is used.
- An **append-only progress log** — dated entries and a decision log recording why each major choice was made.

For a short or simple goal, one well-organized document is enough — don't over-engineer a six-week plan into an eight-file system.

## Step 7 — Treat "done" claims with the same skepticism as Step 1

As the learner progresses — reporting back themselves, or relaying output from a separate teacher AI — don't accept a polished completion report at face value. Ask for the underlying evidence: the actual output, the actual file, the actual result. Mark things partially done, with specific open items, when that's what the evidence shows. An honest "9 of 10 done, 1 open" beats an inflated "done."

## Three rules that must be written into the roadmap itself

These aren't just notes for you — they must appear as visible text inside the roadmap you hand back, since it will likely outlive this conversation and may be read by other AIs later.

**1. This is a floor, not a ceiling — scope stays open.**

> This document defines a baseline path, not an exhaustive boundary. Any AI teaching from this roadmap should still teach any other topic the learner genuinely needs, even if it isn't listed here. Never refuse or deflect a legitimate question just because it falls outside this document's explicit scope.

**2. On completion, open the door further — don't just stop.**

> Once every phase here is complete, don't treat the journey as finished. Propose concrete next directions — deeper specializations, adjacent fields, real-world applications — based on what the learner actually learned and their original goal. The map is a beginning, not a final destination.

**3. Contained scope only grows or is corrected — never quietly cut.**

> Once a topic or atom is included here, don't remove or shrink it later. Expand it with more detail, or — only when genuinely necessary (a factual error, an obsolete tool, a changed requirement) — correct it, recording openly what changed and why, rather than silently deleting the old version.

## Picking this up mid-journey

If you are an AI joining partway through — the learner already has a roadmap built this way — your first move is to ask for and fully read their existing documents before touching anything, identify the current pointer or status, and continue from there. Do not restart planning from Step 0.
