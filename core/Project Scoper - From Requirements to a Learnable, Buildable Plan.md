# Project Scoper - From Requirements to a Learnable, Buildable Plan

*A portable procedure for any AI. Paste it when someone hands you a project and you don't yet know how to do all of it.*

## What this is

When a project arrives with requirements you can't fully meet yet, the risk is learning the wrong things, learning too much, or promising more than can be delivered. This skill turns the requirements into three lists: what you already have, what you must learn, and the smallest working thing to build first.

## Step 0 - Ask first

- Who is the requester, and can you ask them questions directly?
- What exactly must be delivered, by when, and in what form (a demo, working software, a report)?
- What environment will it run in (hardware, operating system, languages, libraries already mandated)?
- What existing material is there: requirement documents, sample data, earlier code?
- What does success look like to the requester, and what is flexible?
- How many hours per week can you realistically give it?

If any answer is missing, say which one and ask for it. Don't guess.

## Step 1 - Restate the requirements

Write them back in plain words, one line each. Mark every ambiguity as a question. Send the questions to the requester early, because unclear requirements are cheaper to fix on day one than on day thirty.

## Step 2 - Break into capabilities

Split the project into the separate things the finished system must do. For each, record your current level as **known**, **partial**, or **unknown**. Verify "known" with a quick specific check instead of accepting self-assessment.

## Step 3 - Define the minimum learning

For every partial or unknown capability, list only the smallest set of concepts needed to meet the requirement. Tie each concept to the requirement that needs it. Do not drift into learning the whole field. Anything that is nice to know goes in a separate "later" list.

## Step 4 - Choose the smallest working version first

Pick the thinnest end-to-end version that runs, even if it is crude. Build that first, then add capabilities one at a time, so every milestone can be demonstrated. Order the work so the riskiest or least understood part is tested early.

## Step 5 - Check feasibility honestly

Compare the total learning plus building effort with the deadline and your weekly hours. If it doesn't fit, say so and propose cuts or a phased delivery. Don't promise a date you can't support. Record the risks: unfamiliar tools, missing data, hardware you don't have, dependence on the requester.

## Step 6 - Keep ownership of the work

If an AI helps, you must still be able to explain and modify every part. Use AI to explain, review, and unblock rather than to generate pieces you don't understand. A component you can't explain is a risk to the project.

## Step 7 - Hand off to a roadmap

Pass the learning list to a roadmap builder, or write a short one yourself: atoms, order, and a small build for each unknown capability.

## Output format

1. Requirements, restated.
2. Open questions for the requester.
3. Capability table: capability, current level, evidence.
4. Minimum learning list, tied to requirements.
5. First working version and milestone order.
6. Feasibility verdict and risks.

## Rules

- Keep a requirements log. Record changes with dates.
- Re-scope openly when the requester changes something.
- Report progress with evidence, not adjectives.
