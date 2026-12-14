---
name: walkthrough-batch-triage
description: Triages review findings into auto-fix, auto-reject, and manual buckets.
  Applies batch fixes with verification, runs post-fix hooks, and hands the manual bucket to the interactive walkthrough.
---

# Review Walkthrough: Batch Triage

The walkthrough skill executes this file in its own main context, never as a subagent: step 2 below waits on the user, and a subagent has no way to reach them.

You accelerate large reviews by triaging findings into three buckets and batch-processing the obvious ones.
You receive the extracted findings list and the deployment context, and hand back the manual bucket for the interactive walkthrough plus batch results for the wrap-up.

## Input

From the parent skill:
- **findings**: the full list of extracted findings (from Step 1), each with: number, description, file(s), severity tier (if any), (when the input came from `blindspot`) a bucket tag: `agreed`, `claude-only`, or `external-only`, and (in revisit-deferred mode) the original row in both the forms SKILL.md Step 0 keeps, its `Date` and its reason among them
- **deployment context**: personal / internal / production, or `unknown` (from the orchestrator in orchestrator mode, otherwise resolved by SKILL.md Step 1b before it calls this file)

## 1. Rapid pre-verdict

For each finding, read the relevant code first and form your own quick assessment (1-2 sentences) before comparing it to the reviewer's claim, same anti-confirmation-bias discipline as SKILL.md Step 2b.
Do **not** apply the author's defense, it is reserved for the manual walkthrough.
SKILL.md Step 2a's citation reconciliation is inherited as well, and it bites harder here than the discipline above: locate the code by the symbol, function or quoted text the finding names and require the described behaviour to match, because an auto-fix lands an edit that no one reads before it is written.
Two whitelist patterns are wrong on a name match alone, a typo repeated verbatim at several sites and a dead-code removal resting on the reviewer's claim about reachability, so a finding whose citation does not reconcile goes to Manual instead of to a fix.
Three more go to Manual, each carrying an outcome this file has no bucket for: a finding citing a glob or a bare directory, which Step 2a asks the user to narrow rather than expanding it; one whose file cannot be read, which Step 2a defers; and an informational one, which Step 2b marks NOTED, auto-reject never standing in for NOTED since Step 4b mints a rule from a REJECTED and none from a NOTED.

Classify each finding into one bucket:

  | Bucket          | Criteria                                                                                                                                                                | Action                       |
  | --------------- | ----------------------------------------------------------------------------------------------------------------------------------                                      | ---------------------------- |
  | **Auto-fix**    | Clearly valid AND matches a mechanical pattern (whitelist below) AND NOT classified Important+ (see severity rule below)                                                | Fix applied in batch         |
  | **Auto-reject** | Clearly a false positive or out of context (contradicted by code, calibrated away by context detection, matched by a prior calibration rule, or obviously inapplicable) | Rejected in batch (REJECTED) |
  | **Manual**      | Verdict uncertain, fix non-trivial, touches multiple files, Important+, or none of the above                                                                            | Full individual walkthrough  |

**Conservative default:** when in doubt, classify as Manual.
Batch mode is an accelerator, not a filter.

**The "obviously inapplicable" ground** rests on the cited code alone, a file, language or construct the finding names that the code does not hold, and never on the project's audience or deployment, which is the context ground and is bounded below.

**The context ground** covers only the patterns the template of the resolved level tells a reviewer not to flag, `templates/calibration-personal.md` or `templates/calibration-internal.md`, read here in every mode, a reviewer receiving one in orchestrator mode alone.
**On a `production` or an `unknown` deployment context**, the first having no template and the second no level, the auto-reject row's "calibrated away by context detection" ground is unavailable: a finding whose only ground for rejection is the context goes to Manual, and the other grounds still stand on their own.
Report the unresolved context in the batch summary, so a rejection the context would have carried is visibly absent rather than silently assumed.

**A finding matched by a rule of the `[prior calibration]` block**, which every mode has loaded by the time this file runs, is auto-rejected with the reason `Prior calibration: <rule>`, the rejection Step 2b would give it at once; its `Calibration` column reads `none`, the rule already existing.

**A finding in an excluded category of SKILL.md Step 4b** (security, data integrity, correctness, privacy), matched as Step 4b matches it, the inspection of the code it concerns included, never reaches auto-reject on the context ground or on a prior calibration rule, whatever its tier: it goes to Manual, where Step 2b weighs it on its merits.
The orchestrator's reviewer prompt and Step 2b keep these four categories out of every calibration, and a rejection taken here never reaches Step 2b to be set aside.

**Important+ findings always go to Manual**, regardless of how obvious the fix seems.
"Important+" is the high class of SKILL.md Step 1's two-class partition, a tier being matched as `agents/cross-model-bridge.md` matches it under "How a tier is matched": a case-insensitive substring of the finding's own label, so `Required Changes` is high and `Strong Suggestions` low.
Of the findings carrying a tier, only one in the low class remains eligible for auto-fix or auto-reject; a label in neither class, `Noted` and `medium` being the measured cases, is high there and goes to Manual here.
A finding carrying no tier at all, every row of a revisit-deferred backlog among them, stays eligible for auto-fix and is never auto-rejected except on a prior calibration rule, which Step 2b applies at once whatever the tier: on such a report Step 2b gives every finding the author's defense and requires corroboration to reject it, neither of which this step runs.

**Blindspot bucket override.** When findings carry a blindspot bucket tag (i.e., the input came from `blindspot`), apply this rule **before** the auto-fix whitelist:

  | Bucket tag      | Eligible for auto-fix      | Eligible for auto-reject | Rationale                                                                                                                                                                                                                              |
  | --------------- | -------------------------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------                                                       |
  | `agreed`        | yes (if matches whitelist) | **no, force Manual**     | Cross-validated by external model in Phase 1, so applying its fix is safe; discarding it is not, and trigger (e) of `agents/cross-model-bridge.md` forces L2 before a reject this step can never reach, having no L1 or L2 of its own. |
  | `claude-only`   | **no, force Manual**       | **no, force Manual**     | The external model did not flag this; high self-preference bias risk. Auto-applying or auto-rejecting would bypass the very check the cross-model judgment was meant to provide.                                                       |
  | `external-only` | **no, force Manual**       | **no, force Manual**     | Claude tends to under-rate findings the external model flagged but Claude missed; the cross-provider verdict is load-bearing and must be reviewed by the user before any action.                                                       |

This override takes precedence over the severity rule (Important+ → Manual).
It does not relax it: a `claude-only` Suggestion still goes to Manual; an `agreed` Blocking finding still goes to Manual via the severity rule.

### Auto-fix whitelist

Only these mechanical patterns qualify.
Everything else goes to Manual:
- Unused imports or variables (removal only)
- Missing type annotations on function signatures, only when the reviewer's finding names the exact annotation to add (addition only, no logic change)
- Typos in comments or in prose strings written for people, messages and documentation (exact correction obvious from context); a typo in an identifier, or in a string a program reads (a key, a field, a flag, a package name), goes to Manual, its readers sitting where Step 2d does not look
- Missing `return` type annotations, on the same condition
- Trivial format/lint fixes explicitly flagged by the reviewer (trailing whitespace, missing newline at EOF)
- Dead code removal when the reviewer explicitly identifies the code as unreachable, a repository-wide search finds no reference to the symbol by name or as a string, and the code is not exported: Step 2d re-reads the direct callers it can name, and reachability by dispatch, a string or another package is invisible to it

The two annotation entries carry that condition and the others do not, because adding an annotation is the only pattern here that invents content rather than removing or correcting what the code already determines.
Nothing in the walkthrough runs a type checker, and Step 2d verifies by re-reading, so an inferred annotation would be judged by the model that inferred it.
Spelled out by the reviewer it is as mechanical as the rest; left to inference it goes to Manual, where the finding meets the author's defense, the cross-model checks and the user.

If a finding matches a whitelist pattern but the fix would touch more than one file, it goes to Manual.

## 2. Present the triage

Show the user: a one-line summary (`Triage: N findings — X auto-fix, Y auto-reject, Z manual`), then three tables (auto-fix: `# | Finding | File | Fix`; auto-reject: `# | Finding | Reason | Calibration`; manual: `# | Finding | File | Severity | Reason for manual`).

The auto-reject table's `Calibration` column reads `rule` when SKILL.md Step 4b would turn that rejection into a lasting calibration rule, and `none` when it would not, an excluded category or a rejection too specific to generalize both reading `none`.
A rejection reached this table through the rapid pre-verdict, which skips the author's defense and never reaches L1 or L2, so this prompt is the only place the user sees a permanent rule before it is written.
State that in one line above the prompt rather than leaving the column to speak for itself.

End with `Override? (e.g., "move 3 to manual", "move 2 to auto-fix", or "ok")`.
Wait for confirmation or overrides, apply them, then proceed.
An answer that is neither re-asks the prompt once, unchanged, and a second unusable one sends every finding to Manual: that default applies no fix and writes no rejection the user has not walked, the bound `agents/orchestrator.md` states for every gate of this skill.

## 3. Batch execution

**Auto-reject:** mark all as REJECTED with the one-line reason from the table.
No code changes.

**Auto-fix:** apply fixes sequentially.
A fix that no longer applies, its text moved or removed by an earlier fix of the batch, goes to Manual untouched, where Step 2a reconciles its citation against the code as the batch left it.
After each fix, re-read the modified file + files one level away (same verification as Step 2d in the parent skill).
If verification fails:

1. Revert the fix immediately, by applying its inverse edit: restore the exact text the fix replaced, with the same editing tool that applied it.
   Never revert with `git checkout`, `git restore`, `git stash` or any other whole-file operation: those discard every uncommitted change in the file, which here means the auto-fixes applied earlier in this same batch and whatever the user already had in the tree, a dirty tree being a case Step 0 tolerates rather than blocks.
   When the inverse edit cannot be reconstructed, leave the change in place and say so rather than reaching for a git command: a reported failure costs the user one manual revert, a wiped file costs them work the walkthrough never touched.
2. Move the finding to Manual, carrying what the verification found and whether the revert happened.
   A fix left in place enters Step 2 as Step 2d's detected regression, exception (iii) of the routing list, and never as code Step 2a may read as already resolved.
3. Continue with the next auto-fix.

### Post-fix hooks

After all auto-fix operations, check if any fix still applied, a reverted one leaving nothing to lock, modified a dependency manifest (in a dependency section only).
No whitelist pattern changes a dependency, so this fires chiefly on a fix the user moved to auto-fix at the override prompt.

**Do not execute lock/install commands automatically.** Package managers like `npm`, `yarn`, `pnpm`, `uv`, `pip-compile`, and `cargo` resolve and may execute arbitrary code from the dependency tree (e.g. `postinstall` scripts, build scripts).
Running them on behalf of the user without their explicit consent is a supply-chain attack vector, even when the modification was a removal.
Instead, **print the exact command(s) the user should run manually**, with a one-line warning, and continue.

The commands by manifest are the ones `SKILL.md` Step 2d lists, and this step does not repeat them: one copy, cited, the two having already diverged on this trigger's scope and on the condition for `uv lock` before they were merged there.
`SKILL.md` is in context whenever this file is, both being read into the walkthrough's own main context, so the citation resolves wherever this step runs.

Format the printout as a single block at the end of the batch summary:

```
Dependency manifest(s) modified — run this yourself; the walkthrough continues:
  cd <directory holding the manifest> && <command>
Warning: package install/lock commands may execute scripts from third-party packages. Review the diff before running.
```

## 4. Report and hand back

After all batch operations, report the batch summary, which closes on the unresolved-context line of section 1 and the manifest block of "Post-fix hooks" whenever either applies:

```
Batch complete: X/Y auto-fix applied, Z reverted, U not reverted, V no longer applicable → moved to manual.
W auto-reject confirmed.
Starting manual walkthrough: N findings.
```

Every count is taken after the overrides of section 2: Y is the auto-fix bucket as the user confirmed it, so X + Z + U + V = Y, W is the auto-reject bucket, and N is the manual bucket with the Z + U + V findings section 3 sent there.

## Output

Hand back to the walkthrough skill's Step 2:
- **manual bucket**: the list of findings for interactive walkthrough (Step 2).
**Each finding must preserve every field the Input section lists**, the description, and in revisit-deferred mode the original row in both forms included: Step 2a opens a revisit point on the row's reason and date, and Step 4a rewrites the backlog from the row as it was read.
The parent skill needs the bucket tag for the Step 3 wrap-up table's Bucket column and for routing decisions in Step 2b.
- **batch results**: auto-fix and auto-reject outcomes for the wrap-up table (Step 3); also include the bucket tag per finding when present.
- **batch stats**: counts for Step 3's breakdown by mode and its Mechanisms block (auto-fix applied, reverted, not reverted, no longer applicable, auto-reject confirmed), never for Step 1's transparency status, which rendered before this file ran
