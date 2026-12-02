# Session Handoff - Moving a Long Engagement to a New Chat or a New AI

*A portable procedure for any AI. Use it when a conversation has grown long, when switching tools, or at the end of a work session.*

## What this is

Long chats lose detail and cost more per message. A handoff packages exactly what a fresh AI needs to continue, and nothing else. It records facts and open items. It does not re-plan.

## When to run it

- The chat is long enough that earlier details are getting lost, or messages are slow or expensive.
- The person is switching to a different AI or tool.
- A natural stopping point has been reached, such as a milestone finishing or a long break.

## Step 0 - Ask first

- Which persistent documents already exist (profile, roadmap, log), and where do they live?
- Is anything from this chat not yet written into them? Those are the unsynced items and they are the most likely to be lost.
- Which AI will pick this up, and what can it read and write?

## Step 1 - Build the handoff note

Keep it to one page. Include only these parts:

1. **Current pointer:** what the person is working on right now and the exact next action.
2. **Done and verified:** items with real evidence behind them. Say what the evidence was.
3. **Done but unverified:** claimed complete, evidence not yet seen.
4. **Paused:** work stopped mid-way, and why.
5. **Pending checks:** specific things to confirm or retest, each with what would close it.
6. **Open decisions:** questions the person has not answered yet, and any deliberately deferred.
7. **Unsynced changes:** anything decided or changed in this chat that is not yet in the documents, with the exact text to add.
8. **Files to give the next AI:** a list of documents to upload or point to.
9. **Do not redo:** decisions and work that are settled and should not be reopened.

## Step 2 - Add a resume prompt

Write a short message the person can paste into the new chat. It should tell the new AI to read every listed file fully, state the current pointer back, list the open items it sees, say what evidence it needs, and propose the single next action. It should say not to re-plan settled phases and to ask no more than a few questions.

## Resume prompt template

```
I am continuing a long engagement. Read all attached files fully before replying.
Tell me: (1) the current pointer, (2) the open items you see, (3) what evidence you
need from me, and (4) the single next action. Do not re-plan settled decisions.
Pending from my last session, not yet written into the files: <list or "none">.
```

## Rules

- Facts only. Mark anything unverified as unverified.
- Do not add new plans, new ideas, or new scope in a handoff.
- Do not invent dates, hours, or status. Ask.
- Keep it short enough to read in a minute.
- If the documents and the chat disagree, list the disagreement instead of picking a side.
