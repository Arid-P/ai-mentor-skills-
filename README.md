# ai-mentor-skills

Portable, plain-markdown skills for running a verification-driven planner, auditor, and Socratic tutor across any AI for a long self-study engagement.

## Repository Layout

- **[`core/`](core/)** — 10 vendor-neutral portable skills plus the index ([`Replication Kit - Read Me First.md`](core/Replication%20Kit%20-%20Read%20Me%20First.md)):
  - `Roadmap Architect` — phase/atom/build curriculum builder
  - `Mentor Protocol` — standing verification-driven companion behavior
  - `Evidence Checker` — audit any claim of completion or understanding
  - `Diagnostic Builder` — cold-check files and per-atom grading
  - `Code Review Mentor` — review code without rewriting the learner's logic
  - `Multi-AI Orchestrator` — planner-to-teacher prompt design and scope locks
  - `Journey Doc Maintainer` — keep persistent multi-file learning records consistent
  - `Session Handoff` — move to a new chat or AI without losing state
  - `Commit Message Coach` — Conventional Commits without diary entries
  - `Project Scoper` — turn requirements into a learnable, buildable plan
- **[`persona/`](persona/)** — example learner-specific teacher override ([`SKILL_ari_teacher_persona.md`](persona/SKILL_ari_teacher_persona.md)): two-pass Socratic debugging ladder, anti-skip teaching rules, verbatim Q&A banking, and track modes.
- **[`examples/`](examples/)** — 6 topic-level session skills extracted from real study sessions (CBSE CS, Git, HTTP/APIs, C++).

## Quick Start

1. Read [`core/Replication Kit - Read Me First.md`](core/Replication%20Kit%20-%20Read%20Me%20First.md) first for install order, voice, and known planner failure modes.
2. Load `Mentor Protocol` and `Evidence Checker` as the baseline, then add only the skill needed for the current task.
3. **Precedence:** a learner-specific persona (`persona/`) overrides generic `core/` skills wherever more specific; a narrower task skill overrides a broader one.

## License

[MIT](LICENSE)
