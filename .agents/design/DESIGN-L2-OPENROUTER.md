# Walkthrough L2: a direct OpenRouter call, traced and verified

Decided and implemented on 2026-09-15 (`42c8157`); the traceability half on 2026-09-19 (`742b9dd`), the blindspot judge keeping its `curl` (section "Points closed after the implementation"); the output cap of both callers on 2026-12-07, after an HTTP 402 refused the judge (section "Each OpenRouter caller declares its output cap and says why a 402 refused it").

## L2 goes through a stdlib script that calls OpenRouter, no longer through the Ouroboros consensus

The cross-provider L2 validation of `/audit:walkthrough` calls a stdlib Python script, `audit/walkthrough/scripts/openrouter-verdict.py`, from the section "Cross-model validation (Step 2b)" of `audit/walkthrough/agents/cross-model-bridge.md`.
The bridge calls it with `timeout: 600000` and `--timeout 580` so that the script's own timeout fires first: at the Bash tool's default of 120 s both expired at the same instant, making the script's exit-1 branch unreachable (2026-09-16).

## The Ouroboros consensus consulted no other provider

Until 2026-09-15 L2 went through the Ouroboros consensus, whose `claude_code` backend falls back to the default Claude model for every non-Anthropic provider: observed on 2026-09-15, a voting round of three `claude-opus-5` sessions that the result labelled `gpt-4o`, `claude-opus-5` and `gemini-2.5-pro`, the label repeating the requested model rather than the served one.

## A single external model, chosen from blindspot's phase 1

- By default: the OpenAI entry of the curated table of `audit/blindspot/agents/cross-model-judge.md`, named by family and never by ID, as `cross-model-bridge.md` states, so that an ID bump in that table does not have to be chased here. The L2 vote was replayed on 2026-09-15 against the then-current OpenAI entry, `openai/gpt-5.6-sol`: clean JSON with no fence, 4 to 5 s, no truncation at 1024 tokens. That table's OpenAI entry is `openai/gpt-6.1-sol` since 2026-10-14: the script returned a verdict on it on 2026-12-07, and the timing and 1024-token measures of the replay have not been redone.
- When the input comes from blindspot and its phase 1 used an `openai/…` model: the table's Google entry marked `menu default`. A `claude-only` finding is a finding the phase 1 model did not report; putting it back to that model biases the answer.
- The phase 1 model is the one `walkthrough/SKILL.md` Step 1 extracts from the `### Cross-Model Findings (<model>)` header of the blindspot report, whose template carries the OpenRouter ID.

Two models would impose an arbitration rule in case of disagreement, for an undemonstrated gain, and blindspot made the same choice of a single judge.

## The model list stays blindspot's

The dated table of `audit/blindspot/agents/cross-model-judge.md` ("Curated options") is canonical for both skills.
L2 names its two IDs there, with no extra list file: one catalogue check covers both, and an ID change is found by grep.

## An external verdict is proved by its generation ID, checked against OpenRouter

For every OpenRouter call, the report displays the generation ID (`gen-…`) returned in the response's `id` field, and the main context verifies it with `GET /api/v1/generation?id=<id>` before relying on the verdict.
The report displays what OpenRouter declares for that generation (served model, provider, tokens, cost), never the requested model.
A 404, a missing ID, or a served model different from the requested one (never compared with the one the source announces, which would only test it against itself) turns it `unverified`, visible in the report and in the transparency block; no silent fallback.
The user can also find the ID on their account's Activity page.

Grounds: on 2026-09-19 the user asked whether the external reviews were really taking place.
The account's Activity page showed real spend, but `cross-model-judge` returns its verdict from a subagent whose calls the user does not see, and nothing distinguished a real call from an invented verdict.
The precedent is the false L2 from before 2026-09-15, described in the section "The Ouroboros consensus consulted no other provider" above.

### Points settled when the traceability check was implemented

- **The verification lives in a shared stdlib script**, `audit/walkthrough/scripts/openrouter-generation.py`, called by the bridge and by blindspot. A `curl` written in prose would not hold a retry loop of several minutes without a test.
- **The record's publication delay is erratic**: about two minutes on 2026-09-19, 5 to more than 35 minutes on 2026-10-08, with no link to the generation's duration or to the provider. The script's 300 s of retries bound the wait and never the delay, the Bash tool's 600 s ceiling forbidding to wait it out in band, so a `not_found` is provisional and the ID stays verifiable by a later pass.
- **On the walkthrough side the verification is deferred and grouped** at Step 3 (section "Generation check (Step 3)" of the bridge): verifying right after each call would impose that delay on every finding. An unproven verdict becomes `unverified` with a `warn` anomaly per finding, after the fact, since it has already steered the decision.
- **Replayed IDs are rejected** (`--since`, the launch time): without it, a real ID taken from an earlier audit would pass the verification.
- **The expected model is the requested model**, never the served model the source reports: observed by the `/workflow:sync` pass of 2026-09-19, a real recent call served by another model, Claude included, otherwise passed as `verified`.
- **On the blindspot side an unproven source counts as being in error** for convergence and has its own template ("If the external call is unverified"), with no `### Convergence Analysis` section, which stops walkthrough from routing L2 onto buckets built on it.

## The four Ouroboros mechanisms are removed with no native replacement (decided 2026-10-08)

This section replaces an earlier decision of this note, which kept `qa`, `lateral_think`, the final `evaluate` and `measure_drift` on Ouroboros while L2 moved out on 2026-09-15.
Nothing in the plugin may describe, detect or call Ouroboros any more, the one exception left deliberately being the two blindspot eval fixtures and `audit/blindspot/DESIGN.md`, which name the ouroboros MCP server as the example subject of an audit.
L2 keeps the property that section stated: it runs as soon as `OPENROUTER_API_KEY` is set, which is what the "Adversarial degradation" notice of `audit/walkthrough/SKILL.md` Step 1 keys on.

User's grounds: the output of `evaluate` and `measure_drift` is jargon-heavy and opaque to a reader, an unfavourable verdict is reliably argued away as a false positive, and an MCP server is the wrong shape for this now that skills carry the same weight.
Decisive fact: `ouroboros@ouroboros` has been `false` in the synchronised `settings.json` since 2026-10-03 (`e03cbbf`), so every walkthrough since then ran the bridge's `available: false` path and this removal deletes dead branches rather than a live discipline.
The uninstall outside this repository is already done (2026-10-08, `f27d592` in dotfiles and `77c5ae3` in its `.claude` repository), which left the `audit` plugin as the last place on the machine still describing Ouroboros, and describing it as installable.

### Nothing replaces `evaluate`, because what replaces it already shipped

`evaluate` has the only positive record of the four, twice, both times on the same failure: the wording of an accepted fix not propagated to every place that restates it.
The remedy for that failure is already in the repository, and it is newer than the record: `git log -S` places both the "cite the one section that owns the rule instead of summarising it" convention (`agents/orchestrator.md` "stated in one place only, the 'Level 2: Cross-provider' triggers", `agents/batch-triage.md` "named rather than repeated here", the bridge's "No model ID is written here", `SKILL.md` "this file does not restate it") and Step 2d's reference-adjacency rule ("Adjacency is by reference in both branches", naming "a SKILL.md body that now contradicts an agent file") in `870bf47` of 2026-09-20, after the 0.72 and 0.74 rejections of 2026-09-15.
`evaluate` has also run vacuous ("Stage 1 vacuous", 5 checks skipped, no manifest at the repository root), which is why its Stage 1 never amounted to a gate.

The lint, format and test gate stays unbuilt on the same criterion that closed `workflow/continue` on 2026-09-30: the only measured consumer is the repository owner, for whom the "After writing or modifying code, run the lint, format and test gate" rule of the global `CLAUDE.md` fires in the very session the walkthrough runs in, alongside the `format-on-edit` hook.
This holds as long as the plugin has no other consumer (0 star, 0 fork, 0 watcher measured 2026-09-30, `.internal` marker at the root).
A third-party consumer reopens it, and the gap to close then is that the walkthrough can modify Python and finish with no linter, formatter or type checker having run.

### `drift`, `qa` and `lateral_think` have no successor

`measure_drift` fired above its 0.3 threshold four times (0.56, 0.65, 0.46, 0.41) and was dismissed as a vocabulary artefact four times; the cause is the `goal` component staying high even on an aligned seed, so the signal is not recoverable by another carrier.
`qa` never fired inside the bridge's contract, and its slot (a verdict genuinely uncertain) is already held by L1 on Important+ and by the `SKILL.md` rule "If unsure whether a point is valid, say so and let the user decide".
`lateral_think` has no record of ever firing, and its slot (stuck after two exchanges) is held by Step 2d's three-option menu with the user in the loop.
Removing them also removes `MIN_OUROBOROS`, `MAX_TESTED`, `QA_PASS_THRESHOLD`, `DRIFT_WARN_THRESHOLD` and the obligation to recalibrate the two score thresholds on every version bump.

### Rejected approaches for the removal

- **A deterministic propagation check at Step 3** (`rg -F` of each accepted fix's old wording across the repository): the failures it would target are unpropagated summaries, and a summary paraphrases rather than quotes, so the check could not have caught either of the two cases that justify it. It would also install the idea that a reformulation is verified by literal string, which discourages the citation convention that removes the problem at its source.
- **A native lint, format and test gate at Step 3**: command discovery is not mechanically decidable across stacks, which is exactly what made the evaluate's Stage 1 run vacuous; the alternatives are a hardcoded allowlist or one more interaction. Nothing is foreclosed, it stays addable.
- **Dissolving the bridge into `SKILL.md`**: `SKILL.md` is already 745 lines, and five external citations (`agents/orchestrator.md`, `agents/batch-triage.md`, `audit/blindspot/agents/cross-model-judge.md`, the docstrings of both scripts) would then point into sections of the one file everyone else summarises, weakening the only measured defence against reformulation drift.

## Rejected approaches for the L2 call

- **Reusing blindspot's `cross-model-judge`**: it produces an open audit, not a verdict on a claim; it would take one more mode, one `Agent` awaited per finding, and a coupling of walkthrough to an internal file of blindspot.
- **A `curl` block written in prose in the bridge**: the defects observed in the replay of 2026-09-15 (a ```` ```json ```` fence, `finish=length`, a `json_schema` with no `name` refused by OpenAI, the served model left to extract) would be handled by a model reading them, with no test; the no-silent-fallback contract would hold only by proofreading.

## Rejected approaches for the traceability check

- **A trace displayed without verification**: the trace would still come from the subagent; only a manual check on the Activity page would validate it, which does not settle the question that was asked.
- **The judge's OpenRouter call moved into the main context through a script**: it reverses the decision of 2026-09-15 although that path has not broken, it brings up to 80,000 characters of artefact into the main context that the subagent keeps them out of, and it adds nothing that the ID verification does not already add.
- **Doing nothing**: no mechanism in place distinguishes a real call from an invented one.

## Most fragile assumption of the L2 call

The decision holds as long as OpenRouter returns the served model in `.model` and both retained models accept the script's request.
If one of them falls, L2 fails with a visible error and the finding turns `unverified`; no silent fallback.

## Most fragile assumption of the traceability check

The decision holds as long as `GET /api/v1/generation` stays reachable with an ordinary key.
The second half of the assumption, publication within the 300 s of retries (about two minutes measured on 2026-09-19), is refuted as of 2026-10-08: see the erratic-delay bullet above, which recasts those 300 s as a bound on the wait.
Observed on 2026-09-19: an ordinary key gets `404 Generation … not found` on an invented ID, whereas `/api/v1/activity` requires a management key (403).
If the endpoint closes or lags, every audit comes out `unverified` instead of being wrongly validated; the fallback would be the trace displayed alone, checked by hand on the Activity page.

## Open point of the traceability check

- **A model alias fails the verification.** A custom ID from blindspot's `Other` entry that OpenRouter redirects to another model (`openrouter/auto` for instance) comes out `model_mismatch` although the call is real, `model_matches` accepting only equality, `<model>-` followed by an eight-digit date and the expansion of a date the slug already carries. The failure stays visible, never a false validation. Not addressed on 2026-09-19 for lack of a real case; to reopen if an alias is ever used.

## Points closed after the implementation

- **`cross-model-judge.md` does not migrate to the script** (decided 2026-09-15): the judge returns an open audit, the script a verdict on a claim, and a migration would impose on the script a second mode with no consumer, whereas the judge's `curl` answered on all six curated models the same day. To reopen only if that path breaks. Reopened and confirmed on 2026-12-07: the 402 of that day came from a missing output cap and a low balance, which a migration does not touch.

## Each OpenRouter caller declares its output cap and says why a 402 refused it (decided 2026-12-07)

The judge caps its answer at 32000 tokens, the L2 side keeps `--max-tokens 8192`, and both callers send `max_completion_tokens`, the OpenRouter chat-completion reference marking `max_tokens` deprecated (read 2026-12-07); on a refusal both name `reason` and `limit_source`.
One `/audit:blindspot` run of 2026-12-07 exercised the judge's success path under the cap; as of that day no skill run had exercised the refusal branch or the L2 side, and the in-flight exemption of the circuit breaker had never met a real `openrouter_in_flight_budget` refusal.

A high cap is preferred because the two failures differ in cost: a 402 is free, whereas a response cut at the cap is billed and unusable, reasoning tokens included.
The precedent is the `--max-tokens 8192` of the bridge, set wide after a billed truncation on 2026-09-20.

## A 402 holds the price of the requested output against a fraction of the balance

Measured on 2026-12-07 at a low prepaid balance, on a trivial prompt, with `max_completion_tokens`:

```
| Model                    | USD per million input / output tokens | No cap | 32000 | 16000 |
| ------------------------ | ------------------------------------- | ------ | ----- | ----- |
| google/gemini-4-argon    | 4 / 20                                | 402    | 402   | 402   |
| openai/gpt-6.1-sol       | 2 / 10                                | 402    | 402   | 200   |
| qwen/qwen3.8-max-prime   | 4 / 12                                | 402    | 402   | 200   |
| x-ai/grok-4.7            | 2 / 6                                 | 402    | 200   | 200   |
```

`google/gemini-4-argon` also accepted a cap of 8000 and refused 12000 the same day, at a similar balance.

- Every refusal above carried `reason: weight_exceeds_budget` and `limit_source: openrouter_credits`, with a `remedy_hint` field beside them.
- An explicit cap lowers the hold: `x-ai/grok-4.7` was refused without a cap and accepted at 32000.
- All the capped results fit "listed output price times cap" held against a budget of 17 to 21 % of the balance. OpenRouter publishes neither the fraction nor the formula; its limits page names input tokens plus the output cap, and "a fraction of your current credit balance, up to a fixed ceiling".
- The three judge generations found in the local transcripts on 2026-12-07, which are not every judge call ever made, returned 2615 completion tokens (`google/gemini-4-argon`, 2026-10-14, no reasoning reported), 10093 (`google/gemini-3.1-pro-preview`, 2026-10-13, 8375 of them reasoning) and 15210 (`x-ai/grok-4.6`, 2026-10-10, 13196 of them reasoning). The L2-sized records found by the same search peak at 376.

So 32000 is about twice the largest of those three answers, and 16000 would leave it 5 % of margin, counting reasoning inside the cap, which `x-ai/grok` models may not do (see the open points).
At the balance of that measurement the default judge stays refused under the decided cap: only a higher balance unblocks it.
A prompt at the 80,000-character ceiling, about 25,000 tokens, brings the hold on `google/gemini-4-argon` to about 0.74 USD at a cap of 32000, hence a computed balance floor of about 4.5 USD.

## Rejected approaches for the output cap

- **Balance alone, no code change**: the next low balance returns the same message with no cause in it, and the judge keeps asking for the implicit cap, which on `x-ai/grok-4.7` was refused where 32000 passed.
- **A cap low enough to pass at a low balance** (8000): two of the three judge answers measured above exceed it, and would have been cut, billed and lost wherever reasoning counts inside the cap.
- **Adapting to the balance**, by a preflight or by a retry with a lower cap: the budget fraction is unpublished, a retry buys a truncated answer, and the "Rules" of `cross-model-judge.md` say not to retry or fall back.
- **Migrating the judge to the script**: the script would be refused on the same hold at the same cap.
- **Reporting `usage.completion_tokens` from both callers**: `openrouter-generation.py` already returns `tokens_completion` for any generation ID.

## Most fragile assumption of the output cap

The 4.5 USD floor holds as long as the budget stays proportional to the balance.
The fraction was measured at a single balance and on trivial prompts: the proportionality, the weight of the input and the "fixed ceiling" of the documentation are untested.
At a balance above that floor on 2026-12-07, `google/gemini-4-argon` accepted a trivial prompt capped at 32000, which says nothing about a prompt at the character ceiling.
OpenRouter's limits page also says a balance at or above an unpublished threshold is not subject to the budget at all (read 2026-12-07).
So if that ceiling sits under 0.74 USD, `google/gemini-4-argon` is refused on large targets until the balance reaches the threshold, and the cap of 32000 comes down only if the threshold is out of reach.

## Open points of the output cap

- The cap behaviour of the three rows that entered the curated set on 2026-12-30 is unmeasured, and the next two points concern rows that left it.
  - `moonshotai/kimi-k3.1-pro`, 2026-12-30, first live `/audit:blindspot` call (target `audit/blindspot/SKILL.md`, no provider pinned): `ERROR: request pipeline exit=28`, curl timed out at 580 s with 2134 bytes received.
    No generation ID, so `SERVED_MODEL`, `PROVIDER`, `FINISH_REASON` and the completion and reasoning token counts were never obtained, and the output cap was not reached: its behaviour on this row stays unmeasured.
    The call is non-streamed, so the 2134 bytes carried no content; whether they were keep-alive was not checked.
    The prompt was about 80,000 characters, not the 60,000 of the target alone: the judge added `agents/cross-model-judge.md` (19,614) beside `SKILL.md` (59,844) and dropped `evals/` and `DESIGN.md` to fit the ceiling.
    One sample: it does not separate prompt size from the model, and `latency_last_30m` and `throughput_last_30m` carry no value on any of the 47 endpoints (read 2026-12-30).
  - `openai/gpt-6.3-astra`, 2026-12-30, second live `/audit:blindspot` call on the same two files (target `audit/blindspot`, 79,635 characters sent after the judge dropped `evals/` then `DESIGN.md`, no provider pinned): `FINISH_REASON` `stop`, `PROVIDER` `OpenAI`, `SERVED_MODEL` `openai/gpt-6.3-astra`, the generation record naming `openai/gpt-6.3-astra-20261211` (check `verified`), generation `gen-1798670297-lx6m1cIxZU5UDczGMErU`.
    `tokens_completion` 5473 (`tokens_prompt` 18605), far under the cap of 32000, so the cap was not reached; reasoning token count not obtained.
    About 133 s wall clock around the Bash call, tool overhead included, against the 580 s bound; 0.404964 USD.
    So the 580 s timeout of the Kimi call does not follow from the prompt size or the bound: on the same two files another row answers in a quarter of it.
    One sample per row: it does not say whether the Kimi timeout comes from the model or from the endpoint OpenRouter routed to.
- `qwen/qwen3.8-max-prime` reasons at `xhigh` by default and may spend most of the cap before it answers: untested on a real judge call.
- Whether reasoning counts against the cap on every curated model is not established: in one probe of 2026-12-07 `x-ai/grok-4.7` returned reasoning tokens outside it, and `google/gemini-4-argon` reported none.
- The judge's bash block has no test: only real calls establish its error branch and its success path, so an edit to it is rechecked live.
- Raising the judge's 80,000-character truncation ceiling, an open item of `PLAN.md`, raises the balance floor with it.
