# Skills index

What each of our skills is for, when to use it, and who may. Check this when aligning, building
and verifying. Skills marked "you type it" never run on their own. Any agent can still use one by
reading its `SKILL.md` and following it, when its brief names that path or this index says it fits.

If a skill's text conflicts with CLAUDE.md or an agent file, the rules win; note the conflict in
your report.

## Installed

| Skill | Phase | Use it when | Who | Path |
|---|---|---|---|---|
| `/grill-me` | Align | Big or slow-down work where a wrong guess means real rework. Offer it; don't start it unasked. | Main session only | `~/.claude/skills/grill-me/SKILL.md` |
| `/blast-radius` | Verify | A risky or untrusted change: find what it breaks beyond the diff, and prove the one fact it's safe because of. | Main session, reviewer | `~/.claude/skills/blast-radius/SKILL.md` |
| `/benchmark-checklist` | Verify | Any performance number you'll report or act on: a speedup, a regression, a library choice. | Any | `~/.claude/skills/benchmark-checklist/SKILL.md` |
| `/pr` | Ship | Writing a PR body: visual summary, before/after evidence, one-way or two-way door. | Main session | `~/.claude/skills/pr/SKILL.md` |

## Built into Claude Code

| Skill | Use it when |
|---|---|
| `/code-review` | A second, independent correctness pass on a diff or PR, on top of the reviewer |
| `/security-review` | A change touches auth, input handling, secrets or payments |
| `/simplify` | Cleanup after it works; quality only, not bugs |
| `/run` | Launching the app to see a change working |

## Not installed, available on request

- **Web projects:** Addy Osmani's `security-and-hardening`, `performance-optimization`,
  `api-and-interface-design` and `accessibility-engineering` (github.com/addyosmani/agent-skills,
  MIT). Install per project in `.claude/skills/`, not globally.
- **Later:** a per-project `verify-<app>` skill that drives the real app (simulator and XCUITest,
  or Playwright), adapted from pstack's `create-verification-skill`.
- **Concurrency or state-machine work:** pstack's formal-verification skills.

## Adding a skill

1. Read every file in it before installing.
2. Keep its license and credit it in the `SKILL.md`.
3. Set `disable-model-invocation: true` unless its trigger is narrow and safe to fire on its own.
4. Remove anything that conflicts with our rules: builders writing their own tests, committing
   unasked, skipping approval, Claude attribution.
5. Add a row here.
