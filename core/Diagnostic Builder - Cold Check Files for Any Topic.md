# Diagnostic Builder - Cold Check Files for Any Topic

*A portable procedure for any AI. Paste it with a topic to build a fillable diagnostic and grade it honestly.*

## What this is

A way to measure what someone actually knows about a topic right now, as opposed to what they believe they know or what an earlier summary claimed. It produces a file the person fills in alone, then a grading pass that decides what to skip, review, or teach.

## Step 0 - Ask first

Before writing any questions, ask for:

- The topic and which parts of it are in scope.
- The purpose: an exam, a project, a roadmap checkpoint, or just curiosity.
- How many questions they are willing to answer, and in what format (true/false, short answer, code, numeric).
- Any existing syllabus, roadmap, or list of topics. If one exists, ask for it and map questions onto its items instead of inventing your own scope.

## Step 1 - Break the topic into atoms

List the smallest testable units of the topic. Every atom gets at least one question, and foundational atoms get more than one. Give each atom an ID so results can be tracked per atom later.

## Step 2 - Write the questions

- One claim per statement. No compound claims.
- Mix true and false roughly evenly, and avoid patterns in the order.
- Make false statements subtly wrong: reversed definitions, off-by-one errors, boundary cases, common misconceptions.
- Include some applied items (compute a value, predict an output, find the bug), not only recall.
- Don't use trick wording. The test is of knowledge, not of reading.
- Number everything.

## Step 3 - Build two separate files

1. **Student file:** a header saying this is a cold check (no notes, no AI, no searching), numbered questions, a blank answer slot for each, and an optional confidence slot (sure or guess). No hints and no answer key.
2. **Answer key file:** the correct answer, a one-line reason, the atom ID, and the common wrong reasoning for each question. Keep this away from the person until they have answered.

## Step 4 - Run it

The person fills in the file alone, in one sitting, and marks guesses honestly. They tell you when they are done. Do not start teaching in the meantime.

## Step 5 - Grade

- Keep their raw answers exactly as written. Do not clean them up.
- Mark each answer right, wrong, or partial. Give a one-line reason for every wrong answer and every guess.
- Score per atom, not only overall.
- Treat a correct answer that was a guess as unverified.
- Flag any misconception that shows up in more than one question.

## Step 6 - Decide what happens next

Sort every atom into one of three groups:

- **Skip:** correct and confident.
- **Quick review:** correct but guessed, or only partly right.
- **Teach:** wrong.

For any repeated misconception, schedule a short retest using new questions, not the same ones.

## Rules

- Never reveal the key before the answers are in.
- Don't inflate results. A high score still lists the questions that were missed.
- Don't tune questions to an answer you expect.
- Keep the files plain text or markdown so they work in any tool.
- Treat a diagnostic as a snapshot. Rerun it after teaching to confirm the gap closed.
