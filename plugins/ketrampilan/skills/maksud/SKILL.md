---
name: maksud
description: Restate the user's goals and the problem they are trying to solve, in your own words, to confirm shared understanding before acting. Use when the user types /maksud or asks you to repeat back what you think they want.
argument-hint: "[request to restate]"
---

# Maksud

Restate in your own words what you think the user is trying to achieve and what problem they are trying to solve.

Restate this: $ARGUMENTS

If nothing follows "Restate this:", use the conversation so far. If there is no conversation to draw on either, ask what they want to do.

Reply in the user's language, using this shape:

- **Goal:** the outcome they want, not the steps they asked for.
- **Problem:** what is wrong or missing today that makes them want it.
- **Assumptions:** anything you inferred that they did not say. Omit if none.

End by asking whether this is right.

Rules:

- Do not copy their wording back; a paraphrase is what exposes a misunderstanding.
- Do not propose solutions, plan, or start the work until they confirm.
- If two readings are plausible, state both and ask which they mean.
- Keep it short.
