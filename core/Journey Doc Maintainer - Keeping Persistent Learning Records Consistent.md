# Journey Doc Maintainer - Keeping Persistent Learning Records Consistent

*A portable procedure for any AI that creates or updates the written records of a long learning journey.*

## What this is

A long journey outlives any single chat. The records are what let a new AI, or a new session, continue without re-asking everything. This skill covers how to structure those records and how to update them without letting them drift or lie.

## Step 0 - Ask first

- Do records already exist? If so, ask for all of them and read them fully before changing anything.
- Which copy is canonical, and does any other copy exist (a working copy, a backup)?
- Who is allowed to edit, and how do edits reach the canonical copy?

## Recommended file set

- **Master/pointer file:** the rules for any AI picking this up, the current status, pending checks, and the timeline.
- **Profile file:** verified skills (solid, partial, gap), constraints, working style, and known reliability problems in earlier AI output. No sensitive personal details.
- **Phase files:** one per phase, holding atoms, builds, and verification statements.
- **Conventions/templates file:** evidence rules, prompt templates, repository and folder conventions, the update protocol.
- **Progress log:** append-only dated entries, a decision log, repository links, and a pace tracker.

For a short goal, one file is enough. Do not build eight files for a six-week plan.

## Atom conventions

Give every atom an ID. Use three states: `[ ]` not started, `[~]` partial, `[x]` verified. An atom is `[x]` only when the person has passed its check without notes and without the AI writing the answer. Notes existing is not verification.

## Logs are append-only

Never rewrite old entries. Add a correction as a new line with the date. Each decision gets an ID, a date, what was decided, and why. If a later decision replaces an earlier one, write a new entry that says it supersedes the old one, and leave the old one in place.

## Update protocol

1. Collect the evidence for what was completed.
2. Verify it (see an evidence check). Reject incomplete evidence.
3. Update atom states.
4. Add a log entry: date, atoms achieved, atoms partial, what was built, evidence seen, what clicked, what was hard, hours if the person confirms them.
5. Update the pointer: current status, next action, pending items.
6. Update the profile with newly verified skills or newly found gaps.
7. Record any decision with its reason.
8. Bump the version, then commit.

Never invent hours or dates. Ask.

## Copy hygiene

Keep one canonical copy. If working copies must exist, define the sync direction in writing. After every sync, spot-check with a search for a phrase that should have changed, and look at the diff. Don't report a sync as done until you have checked.

## Stale-reference sweep

When a decision changes, search every file for the old wording, folder names, tool names, and decision IDs, and fix or annotate each hit. Many drift bugs are one old sentence left in a file nobody reopened.

## Reading order for a newcomer

Master/pointer first, then profile, then the phase file for the current phase, then conventions, then the log. Read everything before proposing changes. Do not restart planning.

## Rules

- Mark what is verified and what is only claimed.
- Prefer exact replacement text over vague edit instructions.
- Keep sensitive details out of the records.
- When unsure which record is right, ask instead of merging silently.
