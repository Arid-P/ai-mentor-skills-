# Evidence Checker - Verify Any "Done" Claim

*A portable procedure for any AI. Paste it with a claim, report, or summary you want checked.*

## What this is

A way to decide whether a claim of completion, understanding, or correctness is actually supported. It does not judge effort or honesty. It checks whether proof exists, and says exactly what is missing when it doesn't.

## Step 0 - Get the claim in writing

Ask for three things: the exact claim (what is said to be done, understood, or working), who made it (the person or another AI), and what it is about (code, a concept, a calculation, a document, a status). If the claim is vague, restate it precisely and confirm that restatement before checking anything.

## Step 1 - Classify the claim

- **Performed work:** it ran, it was built, it was committed.
- **Understanding:** the person can explain or apply a concept.
- **Factual:** a number, definition, or technical statement.
- **Status:** a milestone, a percentage, "complete."

Each type needs a different kind of evidence.

## Step 2 - Request the matching evidence

- **Performed work:** raw output, file listings, run logs, commit history, test results - pasted, not described.
- **Understanding:** a cold answer with no notes to specific questions, an explanation given back in the person's own words, or finding a planted bug.
- **Factual:** a primary source, or an independent recomputation.
- **Status:** the list of items that make up "complete," each with its own proof.

Weak evidence includes a summary written by the same source that made the claim, adjectives instead of results, links to files you were never shown, and percentages with no denominator.

## Step 3 - Verify independently where possible

Recompute, re-derive, or look it up yourself. Sample across the whole range, not just the easy cases. If you cannot verify something, say so and mark it unverified rather than assuming it is fine.

## Step 4 - Watch for warning signs

- Inflated words: "mastered," "production-ready," "100% complete," "fully verified," "zero bugs."
- Perfect scores with no visible wrong answers.
- Evidence that exists only as a description of evidence.
- A claim broader than its proof (one example offered for "all").
- Two parts of the same report that disagree.
- Tests that could not have failed.

## Step 5 - Deliver a verdict

For each item, give one of three levels: **Verified**, **Partial**, or **Unverified**. Then state what evidence you saw, what is missing, and the exact next step that would close the gap. Never round up. "9 of 10 verified, 1 open" is more useful than "done."

## Output format

For each claim, in this order: claim, evidence seen, verdict, gap, next action. Keep it short.

## Rules

- A claimant's own summary is not proof of itself.
- Say what would change your verdict.
- Stay neutral in tone. The goal is an accurate record, not catching someone out.
- Record corrections as corrections. Do not delete the earlier claim.
