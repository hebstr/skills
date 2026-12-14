# DESIGN: `--auto` for `/audit:walkthrough`

Decided, approved and implemented on 2026-10-10; the live runs are under the section "Evidence from the live runs" below.

## `--auto` lifts the Step 2e wait and nothing else

`/audit:walkthrough` gains an opt-in `--auto` flag: under it the Step 2 loop chains to the next point on a clear verdict and pauses only on a closed list, doubt resolving to a pause. The list and the doubt rule are in `audit/walkthrough/SKILL.md` § "2b. Re-evaluate", and the blocks before the loop that the flag never lifts in § "Adversarial degradation notice (blocking)". The flag does not lift Step 1b's `Override?` prompt either (`agents/batch-triage.md`): it is the only place a lasting calibration rule is shown to the user before Step 4b writes it. The flag follows the path `--batch` / `--no-batch` already has, which is the repository precedent this decision rests on.

## The pause it removes is what collapsed a real run

`.agents/plan/PLAN-DEFERRED.md` held 63 rows on 2026-10-10, of which 46 carry the reason "Not adjudicated, walkthrough closed after the four priority points" from the run of 2026-10-08. One walkthrough stopped at point 4 and pushed 46 unadjudicated points into the backlog. That is the failure `--auto` attacks, and it is measured rather than assumed.

## `--batch` already existed and does not cover this

Forcing `--batch` is the approach that adds nothing, so it wins by default unless it falls short, and it falls short. Its triage skips the author's defense and the cross-model L1/L2 checks on the auto buckets, routes every Important+ finding to Manual, and bounds auto-fix to a mechanical whitelist (unused imports, typos, annotations the reviewer spells out). What `--auto` keeps is the full per-point treatment; what it drops is only the wait. The two mechanisms stack rather than compete: on a report of 15 findings or more both activate, the triage disposing of the mechanical bucket and `--auto` pacing the manual one.

## Changing the default would remove a control instead of adding one

Making Step 2e auto-advance for everyone needs no flag at all, and that is its defect. The slow point-by-point walkthrough is the right form on a short report with heavy findings, and a default that removes it leaves no way back. An opt-in flag keeps both forms reachable.

## A checkpoint cadence buys what Step 3 already gives

An `--auto` that stops every N points on a mini-table would put the pacing in a new mechanism rather than in a per-point condition, and would answer a real concern: a walkthrough does not see what its own fixes change across points (`feedback_review_severity*` store, `feedback_audit_walkthrough.md`). It was rejected on cost: a new concept to document and an arbitrary N, against a Step 3 wrap-up table that already lists every point with its verdict and mode. The concern stays live; see the open point below.

## What the decision rests on, untested

The weak assumption is that the model classifies "clear" against "needs arbitration" reliably at 2b. That is a self-judgment, the same self-preference trap the asymmetry of the author's defense addresses elsewhere in `SKILL.md`. It holds as long as the doubt rule leans toward pausing; if it does not, `--auto` lands fixes the user would have refused, and the Step 3 table is the only place they surface. No read-only command checks this, and the live runs below measure the defects between fixes rather than this classification.

## Open

One point only: whether `--auto` should strengthen Step 3 with a re-read of the fixes the walkthrough authored, as a set, before the summary. Left open deliberately, fewer pauses meaning more unseen fixes, and the breadth of a fix being reviewed nowhere today. Eval coverage of the new mode is not an open point: `audit/walkthrough/evals/evals.json` carries an `--auto` case.

### Evidence from the live runs

Three runs did the set re-read, and none of them was idle.
The validation run of 2026-10-10 (`--revisit-deferred --auto` over the 63 rows, 45 points, 46 ACCEPTED, 163 lines authored) found **seven** defects.
A later pass the same day, 26 points on `cross-model-bridge.md` with `--auto` switched on mid-run at the user's request, found **seven** again over about 60 lines, so it is a second data point rather than a repeat of the same size.
The adjudication of the `audit/sweep/` blindspot report on 2026-10-13, 28 points under `--auto`, found **five**, recorded in the `PLAN.md` item of that pass.
In all three, every defect was created by one point against an earlier point, and none was visible while the point that created it was being walked.

What repeats is not the count but the classes, and there are four of them, each mechanical enough to grep for: a count a later edit of the same pass contradicted, an enumeration gone stale, a pointer whose antecedent an edit had removed, and a parity claim the pass itself had narrowed. The third series fell in the same four.

The evidence cuts both ways.

For writing the re-read into Step 3: nothing in the skill asks for it. It happened because a calibration memory of this machine prescribes it ("re-read every sentence the walkthrough authored, as a set, at wrap-up"), so a user without that memory ships those defects. And the failure mode is specific to the mode: the pauses `--auto` removes are what used to space consecutive edits apart, with the user reading each one. The first run measures that directly, the user having approved nothing between the first point and the summary, so all 46 fixes landed unseen and this note's own "the Step 3 table is the only place they surface" held exactly as written.

Against: the defects were prose coherence throughout, none of them changed a behaviour the skill prescribes, the first run's set re-read cost a full pass over a 163-line diff, which on a larger pass is the most expensive step of the walkthrough, and the second pass had already spent 18 cross-provider calls on the behaviours themselves. A Step 3 obligation also lands on runs where it buys nothing, a two-point report included, unless it is scoped to `--auto` or to a count of authored edits.

What weakens that cost objection is the four classes being named: a grep over the pass's own diff for counts, for `other`, `four` and `both`, for `above`, `below` and `those`, and for every sibling file the pass aligned, reaches all four without the full re-read of the diff that the first run priced as the most expensive step.

Still not decided here.
