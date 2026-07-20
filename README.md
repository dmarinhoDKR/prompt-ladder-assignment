# The Prompt Ladder

Prompt-engineering experiment completed for the FlyRank AI internship.

The same Node.js backend source was submitted to Claude Sonnet 5 six times: one intentionally weak baseline followed by five versions, each adding exactly one prompt layer. Every run was performed in a new conversation so the outputs could be compared without prior-chat context.

## Read the assignment

Start with the complete comparison and final reusable prompt:

**[Open the Prompt Ladder](prompt-ladder.md)**

## Prompt layers

1. Weak baseline
2. Clear goal
3. Verification requirement
4. Defined audience
5. Output format
6. Stated assumptions

## Evidence

- [`runs/`](runs/) contains the exact prompt, complete model output, execution metadata, and four evaluation notes for each run.
- [`screenshots/`](screenshots/) contains the corresponding full-page Claude.ai captures.
- The same [`index.js`](https://github.com/dmarinhoDKR/node-basic-informational-site/blob/7c3fbd1/index.js) source was preserved verbatim in all six prompts.

## Main finding

Adding one layer at a time made it possible to identify which instructions improved focus, accuracy, accessibility, structure, and assumption handling. The results also show that a more detailed prompt does not guarantee a flawless answer: regressions and remaining technical errors are documented instead of being hidden.
