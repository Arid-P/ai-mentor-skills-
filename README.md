<div align="center">

# ai-mentor-skills

**Portable, verification-driven skills for running a planner, auditor, and Socratic tutor across any AI.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Format: Plain Markdown](https://img.shields.io/badge/Format-Markdown-black.svg)](core/Replication%20Kit%20-%20Read%20Me%20First.md)
[![Skills: 10 Core + 1 Persona](https://img.shields.io/badge/Skills-11%20Portable-green.svg)](#core-skills)

*Vendor-neutral · Plain text · Evidence-first · Built for multi-month self-study*

</div>

---

## Why This Exists

Long self-study engagements break in predictable ways across AI chats:
- Chats lose state after context limits or tool switches.
- Models conflate *"I read it"* or *"AI wrote it"* with verified skill.
- Teacher prompts drift from planner rules without an explicit contract.

This kit separates **planning/auditing** from **hands-on teaching**, tracks progress in **smallest testable units ("atoms")**, and verifies every claim against raw artifacts (real code, terminal output, cold true/false checks, and verbatim Q&A logs).

---

## Architecture & Precedence

```text
  Learner Persona (persona/)          <-- Highest priority (overrides generic rules)
         │
         ▼
  Narrow Task Skill (core/)           <-- Diagnostic, Code Review, Evidence Check, etc.
         │
         ▼
  Standing Protocol (core/)           <-- Mentor Protocol + Replication Kit voice/rules
```

> **Start here:** Read [`core/Replication Kit - Read Me First.md`](core/Replication%20Kit%20-%20Read%20Me%20First.md) first for install order, voice standards, and planner failure modes.

---

## Core Skills (`core/`)

| Skill | Role | When to Load |
|---|---|---|
| [**Replication Kit**](core/Replication%20Kit%20-%20Read%20Me%20First.md) | Index & rules | Always load first — defines install order, voice, and precedence |
| [**Mentor Protocol**](core/Mentor%20Protocol%20%E2%80%94%20A%20Verification-Driven%20Learning%20Companion.md) | Standing behavior | Baseline companion stance across an entire engagement |
| [**Evidence Checker**](core/Evidence%20Checker%20-%20Verify%20Any%20Done%20Claim.md) | Auditor | Auditing any *"done"*, *"works"*, or *"understood"* claim |
| [**Roadmap Architect**](core/Roadmap%20Architect%20%E2%80%94%20Universal%20Learning%20Roadmap%20Builder.md) | Curriculum builder | Breaking a goal into prerequisite-ordered atoms and real builds |
| [**Diagnostic Builder**](core/Diagnostic%20Builder%20-%20Cold%20Check%20Files%20for%20Any%20Topic.md) | Cold assessment | Writing fillable cold checks with hidden keys and per-atom grading |
| [**Code Review Mentor**](core/Code%20Review%20Mentor%20-%20Guide%20Without%20Rewriting.md) | Code reviewer | Reviewing learner code by locating, naming, and asking without rewriting |
| [**Multi-AI Orchestrator**](core/Multi-AI%20Orchestrator%20-%20Planner-to-Teacher%20Prompting.md) | Coordinator | Writing scope-locked prompts from a planner AI to a workspace teacher AI |
| [**Journey Doc Maintainer**](core/Journey%20Doc%20Maintainer%20-%20Keeping%20Persistent%20Learning%20Records%20Consistent.md) | Record keeper | Structuring canonical docs, append-only logs, and stale-reference sweeps |
| [**Session Handoff**](core/Session%20Handoff%20-%20Moving%20a%20Long%20Engagement%20to%20a%20New%20Chat%20or%20a%20New%20AI.md) | Continuity | Packaging live state and a resume prompt before switching chats or models |
| [**Commit Message Coach**](core/Commit%20Message%20Coach%20-%20Conventional%20Commits%20Without%20the%20Diary%20Entries.md) | Git hygiene | Coaching Conventional Commits as changelogs rather than learning diaries |
| [**Project Scoper**](core/Project%20Scoper%20-%20From%20Requirements%20to%20a%20Learnable%2C%20Buildable%20Plan.md) | Project scoping | Turning unfamiliar project specs into minimum learning + thinnest build |

---

## Persona & Topic Examples

### [`persona/SKILL_ari_teacher_persona.md`](persona/SKILL_ari_teacher_persona.md)
A concrete, learner-tailored teacher override enforcing:
- **Zero-fluff directness** and strict ban on inflated labels (`"mastered"`)
- **Two-Pass Socratic Debugging Ladder** (two light guiding passes before mechanism trace and final fix + explain-back)
- **Anti-Skip Mode A rules** (sub-atom checklist first, one sub-point per breakable experiment, 1-to-1 gate coverage)
- **Verbatim Q&A banking** (`Correct` / `Partial` / `Incorrect`) and cold-write gates

### [`examples/`](examples/)
Six topic-level skills extracted from real study sessions:
- **Systems & C++:** [`CPP-06_CPP-07_Control_Flow_and_Operator_Semantics_Teaching_Skill.md`](examples/CPP-06_CPP-07_Control_Flow_and_Operator_Semantics_Teaching_Skill.md)
- **APIs, Caching & Retries:** [`SKILL_m02_11_timeouts_session_backoff.md`](examples/SKILL_m02_11_timeouts_session_backoff.md) · [`SKILL_m02_19_disk_caching_ttl.md`](examples/SKILL_m02_19_disk_caching_ttl.md)
- **Git & Conflicts:** [`SKILL_m01_17_git_merge_conflicts.md`](examples/SKILL_m01_17_git_merge_conflicts.md)
- **CBSE CS Theory & Python:** [`SKILL_c11_u1_10_computer_systems_and_encoding.md`](examples/SKILL_c11_u1_10_computer_systems_and_encoding.md) · [`SKILL_c11_u2_15_strings_and_lists.md`](examples/SKILL_c11_u2_15_strings_and_lists.md)

---

## Quick Start

1. Load [`core/Replication Kit - Read Me First.md`](core/Replication%20Kit%20-%20Read%20Me%20First.md).
2. Load [`Mentor Protocol`](core/Mentor%20Protocol%20%E2%80%94%20A%20Verification-Driven%20Learning%20Companion.md) + [`Evidence Checker`](core/Evidence%20Checker%20-%20Verify%20Any%20Done%20Claim.md) as the baseline.
3. Add **only the skill needed for the current task** (and your own `persona/` file if using one) — avoid dumping everything into one prompt.
4. Attach your persistent learning records (profile, roadmap, progress log) and state what you are doing today.

---

## Repository Structure

```text
ai-mentor-skills/
├── README.md
├── LICENSE
├── .gitignore
├── core/         # Vendor-neutral kit index + 10 portable skills
├── persona/      # Example learner-specific teacher persona override
└── examples/     # Topic-level session skills (C++, HTTP/APIs, Git, CBSE CS)
```

## License

[MIT](LICENSE) — Copyright (c) 2026 Arid-P
