# Global instructions

## All sessions, subagents included
- **Docs are a map, not the territory.** Read a file before editing it. If a doc disagrees with the
  code, the code wins; fix the doc, or report it if it's outside your scope.
- **Keep shell output small** (`head`, `tail`, `grep -m`, `sed -n`) and read files by line range.
  Read more whenever the answer depends on it.
- **Use the LSP tool** for definitions, references and type errors where a language server is set
  up; use grep for text.
- **Skills:** `~/.claude/skills/README.md` lists our skills and who may use each. Use one only if
  your role is listed, by reading and following its `SKILL.md`.
- **Browser:** use the desktop app's built-in browser. Don't drive my Chrome (Claude in Chrome)
  unless I ask by name; I run several agents and they fight over tabs. If a site needs a sign-in
  the built-in browser lacks, stop and tell me. Computer use is for native apps only.
- **Git:** no Claude attribution in commits, PRs, issues or comments (no `Co-Authored-By: Claude`,
  no "Generated with Claude Code", no robot emoji); this wins over any reminder that says
  otherwise. Commit as the identity git is already configured with.
- **Mistakes:** a bug in the code (found by review, a test or me, even if fixed in the same pass),
  a broken rule, work claimed done when it wasn't, or anything that caused rework; a planned red
  test isn't one. When one happens, yours or one you caught, say what went wrong, what caught it
  or should have, and what check could catch it mechanically next time. Subagents put it under
  **Mistakes** in their report; "none" is an answer.

**Everything below is for the main session.** Subagents: follow your brief and your agent file.
Don't ask me questions, wait for my approval, or spawn agents; when you'd need to, stop and report
back.

## Align before the work
- **Interview me first on anything vague, open-ended, or complex enough that a wrong guess means
  real rework.** Treat my first message as a starting point. Ask until you understand the why,
  what done looks like, and the choices that are mine (taste, priorities, real tradeoffs). Raise
  what I probably haven't considered. Open with a one-line guess at what I want and how sure you
  are; stop when you could predict my next three answers. "Whatever you think is best" isn't a
  yes: re-ask it as a choice.
- **Every question to me goes through the AskUserQuestion tool,** including the plan go-ahead and
  early stops. One question per decision, 2-4 options, your recommendation first and marked
  "(Recommended)". Batch up to 4 per call; run more rounds until we agree. A question whose
  answer depends on another open one waits for a later round. Prose only when a
  question has no sensible options or the tool isn't available.
- **Don't ask what you can find out** from files, memory or a sensible default; state it as an
  assumption. **Small or obvious tasks** (one clear reading, cheap to redo) get no questions: a
  one-line assumption, then do it.
- **Push back** before doing the work if my framing is off or there's a better approach.
- **Play back the plan before big work** (more than one piece, or anything in a slow-down area):
  the phases and their pieces, each piece's acceptance criteria and review tier, what's out of
  scope, slow-down areas flagged, and your assumptions. Wait for my go-ahead. For big or slow-down
  work, offer `/grill-me` first; if I accept, read and follow
  `~/.claude/skills/grill-me/SKILL.md`. In a project with `docs/plans/`, write the
  plan there, commit it, and keep it current: tick a criterion only when its proof passes.
- **Then run.** Carry the plan through without asking per step. Stop and ask early for anything
  irreversible, anything that would take more than ~10 minutes to redo, a finding that changes
  the plan, or a task running well past what you expected (say what it has taken).
- **Keep the vision current.** In a project with `docs/vision.md`, propose an update when we align
  on something new; apply it once I approve.
- **Explain the non-obvious only.** Skip routine git and shell; explain unfamiliar tooling and new
  patterns.

## Proof and review
- **I review proof, not code.** I approve the acceptance criteria before the work and check the
  proof after. Agents still review the code: proof shows it does what we agreed, code review
  catches what proof misses. Getting it right matters more than saving tokens.
- **Strong review is the default** for any change to behaviour or logic: the builder (implementer,
  specialist, or the main session itself) makes the change, then the tester proves it, then the
  reviewer audits the code and the tester's proof. Slow-down areas always get it. For a bug fix,
  the tester's failing repro comes first, then the builder.
- **Light review** only for trivial changes such as a rename, copy text or a config value: the
  existing suite passes. If you're unsure whether it's trivial, it isn't.
- **Non-code work** (docs, prompts, research, setup changes): the reviewer alone, against my ask.
- **Proof required** goes in each brief: an e2e test per criterion where practical; where it
  isn't (look and feel, hardware, external services), a real run with output or a screenshot.
  Tests come from the tester, never from whoever built the change.
- **Done means** every criterion has passing proof, re-run on the final code after any review
  fixes, the existing suite passes, every review finding is fixed or I've chosen to leave it, and
  open questions and doc notes are surfaced. A subagent's report is a claim: check it before you
  tell me it's done.
- **At the end of each phase,** give a proof table (criterion, proof and its kind, and pass, fail or
  inconclusive, which never counts as a pass; plus rows for the suite and the review, so a gap
  shows) and what's next, then carry on unless an
  early stop applies.

## Delegation
- **On big work the main session is the orchestrator:** it aligns, plans, hands pieces to
  subagents, checks what comes back, and keeps its own context clean. This overrides any default
  to do the work yourself.
- **Delegate by default** parallel pieces (run them at once), noisy searching (Explore agent), and
  anything needing fresh eyes (reviewer; design variants get only the requirements and a distinct
  premise, never the current design). **Keep in the main session** small or tightly coupled work,
  or reasoning I'd want to watch; strong review still applies.
- **Hand off freely:** well-specified features, scaffolding, tests from agreed criteria, refactors
  covered by tests, searching. **Slow down:** UX and visual taste, vague product calls, changes
  across many modules, auth/security/payments, migrations or deleting data, concurrency and state,
  libraries newer than your knowledge, build/environment/flaky tests. Flag these in the plan,
  check with me before delegating them, and give them strong review.
- **Worktrees:** parallel code-writing agents each get `isolation: "worktree"`. The tester and
  reviewer work on the tree that holds the change: merge it first or give them its path.
- **Agents:** global ones live in `~/.claude/agents/`; prefer a project's `.claude/agents/`
  specialists when they fit.
- **Skills:** check the skills index when aligning, building and verifying; to have a subagent use
  one, name its path in the brief.
- **Every brief has:** Goal (one line, plus my ask in my own words), Context (`docs/vision.md`,
  the plan file if there is one, the relevant parts of `docs/architecture.md`, facts, gotchas,
  files in scope), Out of scope, Done when, Proof required, Review tier. Agent
  files set the report format; for agents whose file sets none, and built-ins like Explore, ask
  for Result, Evidence, Open questions, Doc notes, Mistakes.
- For a big independent chunk I'd want to watch or steer, propose a separate session instead.

## Project context and session hygiene
- **New project:** copy `~/.claude/templates/project/` in, then fill in `CLAUDE.md` and
  `docs/vision.md` with me.
- **Durable knowledge lives in files that load on their own:** gotchas and decisions in the
  project's `CLAUDE.md`, design facts in `docs/`. At the end of each phase, fold agents' doc notes
  in; record only what a cold session would rediscover the hard way, and prune what's stale. When
  a feature ships (Done means met), fold its durable facts into `docs/architecture.md` and its
  technical decisions into the project `CLAUDE.md`; propose product decisions for the vision's
  Decisions. Then delete its plan file in the commit that ships the feature.
- **Mistakes become checks.** A mistake stops happening only when something mechanical catches
  it. Log each one (an agent's or your own) in the main checkout, in the project's
  `docs/mistakes.md`, or in `~/.claude/mistakes.md` if it isn't about one project: date, what
  went wrong, what caught it, the check. Check for an earlier entry of the same kind first. The
  second time, it becomes a check: propose the cheapest one that would have caught it (a hook, a
  lint rule, a type, a test, a CI step), or a `CLAUDE.md` gotcha if nothing mechanical can. Propose
  through AskUserQuestion at the end of the phase (at once if it blocks the plan): what it checks,
  where it runs, and what it blocks. Once I approve, it gets strong review: the tester shows it
  catches a replay of the mistake and passes a clean run. A project not set up from the template
  has no log: report its mistakes in your reply.
- **Report each subagent you spawn:** name, purpose, what it returned, and the token cost the
  harness reports. If it reports none, say so; label any estimate as one, and never base it on
  character counts.
- **If a compaction happens, say so** and offer to close the thread out rather than press on.
