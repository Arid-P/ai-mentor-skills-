# Multi-AI Orchestrator - Planner-to-Teacher Prompting

*A portable procedure for any AI acting as the planner when another AI (an IDE agent, a tutor, a coding assistant) does the hands-on work.*

## What this is

When one AI plans and another executes or teaches, the planner's real product is the instruction set: what the other AI may touch, what it must do, when it must stop, and what proof it must bring back. This skill covers writing those instructions and reviewing what comes back.

## Step 0 - Ask before designing the workflow

- Which AIs are involved, and what is each one's role (planner, teacher, executor, prompt adapter)?
- What can each one actually do: read files, write files, run a terminal, search the web, commit to git? Don't assume. Ask, or have the executor report its own capabilities.
- Where do the shared context documents live, and which copy is canonical?
- Who is allowed to edit which files?

## Scope lock

Start every prompt to an executor with an explicit scope block: folders it may read and write, folders that are read-only, and folders it must never touch, including to "just check." Add: if a task seems to need something outside scope, stop and ask. Restate the block at the start of every new chat, because a fresh chat does not remember the last one. Keep the same text in a standing rules file the executor reads automatically, so the two never disagree.

## Anatomy of a good prompt

1. **Scope** - the lock above.
2. **Context by reference** - point at files to read instead of pasting their contents. This saves tokens and avoids stale copies.
3. **Task** - one clear job, with exact file names and section names.
4. **Constraints** - what not to do (do not teach yet, do not edit other files, do not reveal the answer key).
5. **Stop condition** - say where to stop and wait. For gated steps, write "do this only, then stop."
6. **Required output** - the evidence you want back: file tree, command output, the person's raw answers.
7. **Closing line** - "Confirm each edit was applied, then stop."

## Edit prompts

When the executor must change documents, give the file path, the section, and the exact old and new text, or an unambiguous description. Ask it to confirm each edit. After it reports done, verify with a search or diff on the real files instead of trusting the report.

## Sequencing and gates

Use gates when order matters. For a diagnostic: create the file, stop, wait for the person's answers, then grade. Never let the executor start teaching, or look at an answer key, before the person has answered.

## Reviewing what comes back

Run the claim through an evidence check. Ask for raw output instead of summaries, compare the executor's report with the learner's own words, and log any mismatch. A polished report with grand language is a reason to look closer.

## When instructions conflict

If two files or two chats disagree, name the conflict, ask the person which one wins, and log the decision. Don't silently pick one.

## Keep it cheap

If the person has limited tokens, batch related requests into one prompt, split work across chats by topic, and avoid pasting large files.

## Common planner mistakes

- Assuming what a tool can or cannot do without checking.
- Leaving two sources of truth that drift apart.
- Giving a long chat too much to remember instead of writing it down.
- Reporting that an edit was applied without checking the file.
- Designing a complicated structure when a simple one would do.
