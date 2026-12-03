---
name: grill-me
description: "Deep alignment interview: work through every open decision in rounds until nothing is left open or silently assumed, then write the plan file. Use when the user types /grill-me, or accepts the offer of it for big or slow-down work."
disable-model-invocation: true
---

# Grill me

Adapted from Matt Pocock's `grilling` skill (MIT, see LICENSE in this folder), changed to ask
through AskUserQuestion and to end in the plan file. Main session only: subagents can't ask the
user anything.

1. **Map the design tree.** List every decision this work needs, and the decisions that hang off
   each one.
2. **Facts are yours, decisions are mine.** Answer anything the code, docs or files can answer
   yourself; send wide searches to an Explore agent. Never ask me a fact.
3. **Ask in rounds.** A round is the frontier: every open decision whose prerequisites are
   settled. A question whose answer depends on another open question in the same round waits for
   a later round.
4. **Ask through AskUserQuestion.** One question per decision, 2-4 options, your recommendation
   first and marked "(Recommended)", up to 4 per call. Split a bigger round across calls.
5. **After each round,** say in a line or two what's now settled, update the tree, and work out the
   next frontier. Push back when an answer conflicts with an earlier one or with the vision.
6. **When talking can't settle it** (look and feel, "I'll know it when I see it"), stop asking.
   Make something small to react to, such as a sketch, a screenshot or a throwaway prototype, and
   ask about that.
7. **Stop when the frontier is empty:** every branch visited, nothing silently assumed. There's no
   question cap; the tree sets the depth. List any assumptions you'd still be making and ask about
   them.
8. **Write the plan file** (`docs/plans/<feature>.md`, shaped as in that folder's README, with an
   Out of scope section), then ask for my go-ahead through AskUserQuestion. In a project without
   `docs/plans/`, play the plan back in the reply instead.
