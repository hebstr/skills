# DESIGN-AGENTS-MIGRATION.md

The tracking notes of this project left the nested repository `.claude/` for `.agents/<type>/`, tracked and published by this repository, which is public.
Approved by the user on 2026-12-14 as the third phase of a notes cleanup, after a prune and a confidentiality read of every note.
It applies the project-level layout of `~/dotfiles/.agents/design/DESIGN-AGENT-LAYOUT.md` and follows `quarto-hebstr-doc/.agents/design/DESIGN-AGENTS-MIGRATION.md` (public parent, 2026-12-13), minus its `AGENTS.md` part: the nested repository held no `CLAUDE.md`, so there was no project instruction file to move.
It lifts, for this project, the refusal of 2026-09-30 to publish the notes (`~/dotfiles/.agents/design/DESIGN-CLAUDE-REPO.md`).

## Decision

1. **This repository tracks `.agents/` and publishes it**, except two paths the root `.gitignore` names: `/.agents/handoff/` and `/.agents/screenshots/`. `.claude/` stays ignored.
2. **Renames**: `PLAN.md` went to `plan/`; `PLAN-write.md` became `plan/PLAN-WRITE.md`; `DEFERRED.md` became `plan/PLAN-DEFERRED.md`, its French headers kept, residual (2) of `PLAN.md` asking before any header the walkthrough parser reads is touched; the two `DESIGN-*` went to `design/`; the empty `HANDOFF.md` to `handoff/`. The in-note citations of the former paths were rewritten, the dated row count of `DESIGN-WALKTHROUGH-AUTO.md` included, since it measures the same file under its new name. The three mentions of `~/.claude/CLAUDE.md` inside `PLAN-WRITE.md` name the global file and stay.
3. **The nested history is archived as a bundle and not imported**: `~/archive/pro-misc/skills-claude-notes-2026-12-14.bundle`, 50 commits, HEAD `d40f2a5`, verified complete on 2026-12-14. The shas `e1be86e` and `d40f2a5` below resolve in that bundle only.
4. **`.claude/` was removed whole**, its `.gitignore` and `prek.toml` with it.
5. **The gate**: `prose-lint`, `check-merge-conflict` and `gitleaks` already ran from the root `prek.toml`; `end-of-file-fixer`, the hook `.claude/prek.toml` carried, joined its `pre-commit-hooks` block scoped to `^\.agents/`, as in `quarto-hebstr-doc/prek.toml`.
6. **The machine-wide records follow**: live references to the former paths in the memories, in `~/dotfiles` and in the `commit` skill are rewritten. `CHANGELOG.md` and `audit/walkthrough/SKILL.md` keep their `.claude/DEFERRED.md` mentions: a dated record, and the legacy fallback of the deferred-list resolution.

## The prune and the confidentiality read before the move

The prune, `e1be86e`, cut the executed narratives of the plan and design notes, from 79,296 to 51,546 bytes.
The confidentiality read, `d40f2a5`: two agents read every note in full, every finding was checked against `origin/main` of `hebstr/dotfiles` and `hebstr/skills`, and the user ruled on each.

Redacted, all three of them account data:

- the dated OpenRouter balances and the absolute budget range, in `DESIGN-L2-OPENROUTER.md`, sections "A 402 holds the price of the requested output against a fraction of the balance" and "Most fragile assumption of the output cap";
- the cumulative spend, in the section "An external verdict is proved by its generation ID, checked against OpenRouter";
- a generation ID, in `PLAN-DEFERRED.md`, row of 2026-10-14.

Kept as low: home paths and `~/admin`, `depouiller`, the `feedback_*` memory names, Syncthing `.stignore`, the 0.246243 USD pass cost, the commits `f27d592` and `e03cbbf` (all already public), the ANSSI, Frenchweb and Scaleway corpus names, the judge token counts, a quoted calibration memory, the unresolvable sha `77c5ae3`.
No credential was found.
The originals survive in the bundle only, which stays local.

## Rejected

- **Importing the nested history**: it holds every past version of the redacted passages, against a bundle that keeps them recoverable.
- **Staying nested**: against the request.

## Open

- **No mechanism keeps account data out of a new note.** The read covered the notes of 2026-12-14; a note written later is published with whatever a session puts in it, and `gitleaks` matches credentials, not a balance or a spend.
- **The section 5 skip of the `commit` skill holds while `.claude/` stays absent**, the weakest assumption its precedent names: a `settings.local.json` written again on a "don't ask again" brings `.claude/` back.
